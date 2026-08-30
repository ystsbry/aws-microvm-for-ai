# Design Document: AWS MicroVM による AI エージェント向け隔離実行環境

## 全体像

![AWS MicroVM による AI エージェント隔離実行環境の全体アーキテクチャ](images/architecture-overview.svg)

ローカルからは性質の異なる2本の経路（制御プレーン: IAM 認可 / データプレーン: JWE トークン認可）が伸び、MicroVM からの egress は VPC egress connector 経由で NAT・Network Firewall に統一される。詳細は Background と Proposal を参照。

## Scope

AI エージェント（Claude Code）を VPC 内リソース（RDS 等）にアクセスできる隔離環境で実行するための基盤を、AWS MicroVM を用いて構築する。

- 対象: エージェント実行環境の払い出し・接続・破棄の一連のライフサイクル
  - MicroVM イメージ（Claude Code + 必要 CLI を含む）の作成
  - VPC egress connector によるネットワーク経路の統制
  - `SHELL_INGRESS` を用いたシェルアクセスと認可トークンの運用
- 範囲: イメージ定義（Dockerfile）、ネットワークコネクタ構成、起動・接続・終了のオペレーション手順、egress 統制の設計
- 対象外:
  - 個人の常用開発機としての利用（EC2 + SSM 案の領域。「前回の案との位置づけ」参照）
  - ブラウザ IDE（OpenVSCode Server 等）や Zed などエディタ連携の本格対応（ローカルプロキシが必要になるため別検討）
  - 起動オペレーションの Terraform 化（MicroVM は Terraform 未対応。IaC はイメージとコネクタまで）

## Background

### 前提となる課題設定

AI エージェントに VPC 内の RDS 等へアクセスさせたいが、以下を避けたい：

- ローカルマシンに長期 AWS クレデンシャルを保存すること
- ポートフォワードで DB の中身がローカルを経由すること
- エージェント実行環境の egress が無統制であること

前回の検討では EC2 + SSM 案（B案）を比較対象として整理済み。

### 訂正事項

前回「ttyd のような Web ターミナルを公開する必要がある」と記載したが、これは誤り。**MicroVM はシェルアクセスを標準機能として持つ**。`SHELL_INGRESS` という Lambda 提供のネットワークコネクタを付けて起動し、`create-microvm-shell-auth-token` でトークンを取得すれば、リバースシェル等の細工なしに pty へ直接接続できる。ttyd の自前導入は不要。

### MicroVM の通信経路（2本）

**制御プレーン（IAM 認可）**
- `run-microvm`、`create-microvm-auth-token`、`terminate-microvm` などの Lambda API 呼び出し
- Identity Center の一時クレデンシャルで認可され、CloudTrail に記録される

**データプレーン（JWE トークン認可）**
- MicroVM ごとに払い出される専用 HTTPS エンドポイントへの接続
- 全リクエストに `X-aws-proxy-auth` ヘッダでトークンが必要
- トークンは特定の MicroVM ID・許可ポート・有効期限にスコープされた暗号化 JWE
- 認証なしのオプションは存在しない
- WebSocket の場合はサブプロトコルにトークンとポートを載せる

### MicroVM の基本特性

- 起動から RUNNING まで約2秒、サスペンド・レジュームは各1秒程度
- カーネル共有なし。同一イメージから複数人分を起動しても互いに隔離される
- 既定ではインターネットに直接出られる（VPC egress connector で統制可能）
- ARM64（Graviton）のみ
- 状態はセッション限り（最大8時間で消える）
- Terraform 未対応（起動は SDK から行う）

## ProblemStatement

### 問題点

1. **クレデンシャル管理**: ローカルにエージェント用の長期 AWS クレデンシャルを置くと、漏洩リスクとローテーション運用コストが発生する
2. **データ経路**: ポートフォワード方式では DB の中身がローカルマシンを経由し、データの持ち出し面・監査面で望ましくない
3. **egress 統制**: エージェントが任意の外部通信を行える環境では、プロンプトインジェクション等によるデータ流出経路を絞れない
4. **払い出しの俊敏性**: チームメンバー各自に隔離環境を用意する場合、EC2 常駐方式ではコストと管理負荷（パッチ、鍵管理）がかさむ

### 影響

- エージェントを使う開発者全員のクレデンシャル・データ取り扱いに影響
- セキュリティチームの egress 統制・監査要件に影響
- 環境払い出しを担うインフラ／ネットワークチームの運用負荷に影響

## Proposal

### 提案する変更

MicroVM を「エージェント用の隔離環境を必要なときだけ払い出す」基盤として採用する。

#### 手順の流れ

1. **イメージ作成**: Dockerfile に Claude Code、必要な CLI（psql など）、`/run` フックで実行ロールの一時クレデンシャルを受け取る仕組みを記述し、zip → S3 → `create-microvm-image`。ビルドは2〜3分だが一度きり
2. **ネットワークコネクタ作成**: VPC egress connector を1つ作成し、プライベートサブネットと SG を指定。コネクタは多数の MicroVM で使い回す設計のため、「ネットワークチームが作成し、開発者は既存のものを使うだけ」という権限分離が可能
3. **起動**: `run-microvm` で ingress に `SHELL_INGRESS`、egress に自作コネクタを指定。`idle-policy`（例: 15分アイドルでサスペンド）、`maximum-duration`（例: 上限8時間）を設定
4. **接続**: `create-microvm-shell-auth-token --expiration-in-minutes 30` でシェルトークンを取得して接続。中で `claude` を起動すれば、RDS にはプライベート IP で直接届く
5. **終了**: `terminate-microvm`。放置しても最大時間で自動終了

#### セキュリティ設計

- **長期クレデンシャル不要**: MicroVM 内のエージェントは実行ロールで動作。ローカルにあるのは30分で失効するシェルトークンのみ
- **データはローカルに流れない**: DB の中身は MicroVM と Anthropic API の間だけを往復する
- **egress を VPC 側で統制**: VPC egress connector を付けると出口が VPC の NAT に統一されるため、Network Firewall や egress プロキシで Anthropic API とパッケージレジストリのみ許可できる
- **VM レベル隔離**: カーネル共有がなく、ユーザー間の隔離が強い
- **監査**: 制御プレーン操作は CloudTrail に記録される

### 設計判断

- **ttyd 等の Web ターミナルを自前で入れない**: `SHELL_INGRESS` が標準で pty アクセスを提供するため。自前実装は攻撃面と運用負荷を増やすだけ
- **EC2 + SSM（B案）ではなく MicroVM を選ぶ条件**: チームで「エージェント用の隔離環境を必要なときだけ払い出す」ユースケースでは、常駐させない・人数分すぐ払い出せる・鍵管理ゼロという MicroVM の利点が勝る
- **棄却しない代替案**: 個人の常用開発機としては EC2 + SSM が引き続き適切（エディタ連携・状態永続性で優位）。用途で使い分ける
- **作業成果の永続化**: 状態がセッション限りのため、作業ディレクトリは EFS（VPC egress 経由で NFS マウント）か git push で外に出す設計とする

### IaC とスクリプトの責務分担

境界は「MicroVM の API に触るかどうか」。MicroVM サービス自体（イメージ・コネクタ・起動・トークン）は Terraform プロバイダ未対応のため、そこから先は AWS CLI / SDK をスクリプトで実行する。

| 層 | 手段 | 実行者・頻度 |
|---|---|---|
| VPC / Firewall / IAM / S3 / EFS | Terraform | インフラチーム、変更時のみ |
| イメージ作成・更新 | スクリプト（CI 推奨） | Dockerfile 変更時 |
| egress connector 作成 | スクリプト | ネットワークチーム、ほぼ一度 |
| 起動・接続・終了 | CLI ラッパー | 開発者、毎日 |

**① Terraform で管理する層（長寿命・宣言的）**

- ネットワーク: VPC、プライベートサブネット、ルートテーブル、NAT Gateway
- egress 統制: Network Firewall（または egress プロキシ）と、Anthropic API・パッケージレジストリのみ許可するルール
- セキュリティグループ: コネクタ用 SG と、RDS 側にその SG からの接続を許可するルール
- S3 バケット: イメージ zip の置き場（イメージと同一リージョン必須）
- IAM: MicroVM の実行ロール、開発者に `run-microvm` / `create-microvm-shell-auth-token` / `terminate-microvm` のみ許可する Identity Center の Permission Set
- EFS: 永続化用のファイルシステムとマウントターゲット（採用する場合）

**② スクリプトで一度だけ実行する層（セットアップ）**

長寿命なので本来は IaC に置きたいが、Terraform リソースが存在しないため CLI をスクリプト化する。

- イメージ作成: Dockerfile + `/run` フック一式を zip → S3 アップロード → `create-microvm-image`。イメージ更新に備え、CI パイプラインで「Dockerfile 変更 → 再ビルド」を自動化するのが現実的
- VPC egress connector 作成: Terraform の output（サブネット ID・SG ID）を入力にコネクタを作成。ネットワークチームがこのスクリプトのみ実行し、開発者にはコネクタ ID を配る権限分離が可能

`null_resource` + `local-exec` で Terraform に包む手もあるが、state がドリフトを検知できず削除・再作成の追従も手動になるため、「Terraform の output を読むセットアップスクリプト」として分離するほうが運用は楽。

**③ スクリプトで日常的に実行する層（払い出し・接続）**

仮に Terraform 対応があっても state 管理すべきでない領域。MicroVM は最大8時間で消えるエフェメラルな存在のため。

- `run-microvm`（ingress に `SHELL_INGRESS`、egress にコネクタ ID、idle-policy / maximum-duration 指定）
- `create-microvm-shell-auth-token --expiration-in-minutes 30` → 接続
- `terminate-microvm`

開発者体験としては、この3操作を `agent-vm up` / `agent-vm shell` / `agent-vm down` のような CLI ラッパー（Makefile やシェルスクリプトで十分）にまとめて配布する。コネクタ ID・イメージ ID はラッパーの設定ファイルに焼き込み、開発者が MicroVM API を意識せずに使えるようにする。

### リスク・注意点

- **エンドポイント制約**: MicroVM の専用エンドポイント前に ALB や CloudFront を置けず、カスタムドメインも不可。ブラウザ IDE を中で動かす場合は、トークン更新と WebSocket サブプロトコルを処理するローカルプロキシを挟むのが推奨パターン。Remote SSH 前提の Zed 連携と相性が悪いのもこのため
- **状態揮発**: 最大8時間で環境ごと消える。永続化設計（EFS / git push）を運用ルールとして徹底する必要がある
- **サスペンド復帰時の外部接続**: DB コネクションや期限付きトークンはサスペンド中に切れている可能性があるため、再接続前提で使う
- **スナップショット共通化の罠**: イメージビルド時に生成したシークレットや接続は全 MicroVM で共有される。個別の値は `/run` フックで起動後に生成すること
- **プラットフォーム制約**: ARM64（Graviton）のみ。S3 バケットとコネクタはイメージと同一リージョン必須
- **IaC の限界**: MicroVM の API（イメージ・コネクタ・起動・トークン）は Terraform 未対応。責務分担は「IaC とスクリプトの責務分担」の通りで、セットアップスクリプトと開発者向け CLI ラッパーの整備が前提となる
- **新しいサービス**: 情報が少なく、仕様変更やベストプラクティスの変化に追従するコストを見込む

## 前回の案との位置づけ

| 観点 | EC2 + SSM（B案） | MicroVM 案 |
|---|---|---|
| 常駐コスト | 常駐前提 | 常駐させない（最大8時間で自動終了） |
| 払い出し速度 | インスタンス起動・セットアップが必要 | RUNNING まで約2秒 |
| 鍵・クレデンシャル管理 | SSM で軽減されるが管理は残る | ローカルは30分で失効するトークンのみ |
| エディタ連携 | Remote SSH 等が使える | 弱い（ローカルプロキシが必要） |
| 状態の永続性 | ある | セッション限り |
| 情報の充実度 | 豊富 | 新しく情報が少ない |

**切り分け**: 個人の常用開発機なら EC2 + SSM、チームで「エージェント用の隔離環境を必要なときだけ払い出す」なら MicroVM。
