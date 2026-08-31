# Design Document: AWS MicroVM による AI エージェント向け隔離実行環境

## 全体像

![AWS MicroVM による AI エージェント隔離実行環境の全体アーキテクチャ](images/architecture-overview.svg)

ローカルからは性質の異なる2本の経路（制御プレーン: IAM 認可 / データプレーン: JWE トークン認可）が伸び、MicroVM からの egress は VPC egress connector 経由で NAT・Network Firewall に統一される。詳細は Background と Proposal を参照。

※ 図は**概念図**であり、サブネット分割（connector / firewall / NAT の各サブネット）、AZ ごとの firewall endpoint、往路・復路のルートテーブルは省略している。実ルーティング設計は「egress 許可リストとルーティングの設計」を参照。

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
  - 起動・トークン発行オペレーションの IaC 化（エフェメラルな操作のため CLI ラッパーで扱う。イメージ・コネクタの IaC 化は対象内 — 「IaC とスクリプトの責務分担」参照）

## Background

### 前提となる課題設定

AI エージェントに VPC 内の RDS 等へアクセスさせたいが、以下を避けたい：

- ローカルマシンに長期 AWS クレデンシャル（アクセスキー）を保存すること
- ポートフォワードで DB 接続そのものがローカルを経由すること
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

### VPC egress connector とは

MicroVM はユーザーの VPC 内で動くのではなく、AWS 管理のネットワーク上で動き、既定ではそのままインターネットに出られる。この状態には (1) VPC 内のプライベートリソース（RDS・EFS）に届かない、(2) egress を統制できない、という2つの問題がある。

VPC egress connector は、**MicroVM の外向き通信を自分の VPC 経由に切り替えるための部品**。作成時にプライベートサブネットとセキュリティグループを指定すると、そのサブネットに接続点（ENI）が作られ、コネクタを付けて起動した MicroVM の外向き通信はすべてその ENI から VPC 内に入ってくる。Lambda に VPC 設定を付けると関数が VPC 内の ENI 経由で通信するようになるのと同じ発想。

付けると変わること：

- **VPC 内リソースに直接届く**: RDS へのプライベート IP 接続、EFS の NFS マウントが可能になる
- **egress の出口が VPC に統一される**: インターネット向け通信も VPC のルートテーブルに従うため、NAT の先に Network Firewall や egress プロキシを置いて許可先を絞れる
- **SG・NACL が効く**: RDS 側の SG で「コネクタの SG からのみ 5432 を許可」といった通常の制御ができる

運用上の性質：

- **1つ作って多数の MicroVM で使い回す**設計（VM ごとに作るものではない）
- そのため「ネットワークチームがコネクタを作り、開発者はコネクタ ID を指定して起動するだけ」という権限分離ができる
- イメージ・S3 バケットと同一リージョンにある必要がある

### MicroVM の基本特性

- 起動から RUNNING まで約2秒、サスペンド・レジュームは各1秒程度
- カーネル共有なし。同一イメージから複数人分を起動しても互いに隔離される
- 既定ではインターネットに直接出られる（VPC egress connector で統制可能）
- ARM64（Graviton）のみ
- 東京リージョン対応済み（国内利用の前提を満たす）
- 状態はセッション限り（最大8時間で消える）
- Terraform AWS プロバイダは未対応。CloudFormation は `AWS::Lambda::MicrovmImage` / `AWS::Lambda::NetworkConnector` に対応しており、イメージとコネクタは IaC 管理可能（起動はエフェメラルな操作のため SDK / CLI から行う）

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

- **長期クレデンシャル不要**: MicroVM 内のエージェントは実行ロールで動作。ローカルには長期アクセスキーを置かず、あるのは Identity Center（SSO）由来の一時 AWS 認証情報（`run-microvm` 等の制御 API 呼び出し用）と、30分で失効するシェルトークンのみ
- **DB 接続をローカルへフォワードしない**: ポートフォワード方式と異なり、DB 接続とクエリ処理は MicroVM 内で完結する。ただし pty をローカル端末から操作する以上、シェルに出力した内容（クエリ結果や Claude Code の出力）はローカルに表示・転送され得る。「データが一切ローカルに流れない」ではなく「ローカルへ渡るのはシェルに出力した範囲に限られる」が正確
- **egress を VPC 側で統制**: VPC egress connector を付けると出口が VPC に統一されるため、Network Firewall や egress プロキシで許可先を絞れる（許可リストは次項）。VPC 経由の通信には SG・NACL も適用される
- **DB 接続クレデンシャル**: RDS は IAM データベース認証を第一候補とし、実行ロールから接続トークンを生成する。これにより「長期クレデンシャルゼロ」の主張が DB 接続まで一貫する。エンジン非対応や接続数制約がある場合は Secrets Manager + `/run` フックでの起動時取得にフォールバック
- **VM レベル隔離**: カーネル共有がなく、ユーザー間の隔離が強い
- **監査**: 制御プレーン操作（起動・終了・トークン発行）は CloudTrail に記録される。一方、**データプレーン（シェルセッション内の操作）のマネージドなログ記録が SHELL_INGRESS にあるかは未確認**（Open Questions 参照）。無い場合は VPC Flow Logs・egress プロキシのアクセスログ・MicroVM 内での操作記録（`script` やシェル履歴の外部転送）で補完する

#### egress 許可リストとルーティングの設計

「Anthropic API とパッケージレジストリのみ許可」では実際には不足し、そのままでは起動後の操作が失敗し得る。少なくとも以下の通信を洗い出し、**NAT + Network Firewall 経由**と **VPC endpoint 経由**に区分して設計する。

| 宛先カテゴリ | 例 | 推奨経路 |
|---|---|---|
| LLM 呼び出し | api.anthropic.com（Anthropic API 直の場合） | NAT + Firewall。**Bedrock 採用時は VPC endpoint で閉域化でき、この行ごと不要** |
| パッケージレジストリ + CDN | registry.npmjs.org、pypi.org と、それらが利用する CDN | NAT + Firewall |
| Git ホスティング | github.com、codeload.github.com 等 | NAT + Firewall |
| AWS API | STS、CloudWatch Logs、S3 等 | 可能な限り VPC endpoint（Firewall を経由させない） |
| DNS | Route 53 Resolver（VPC リゾルバ） | VPC 内で完結。外部リゾルバへの直接クエリは遮断 |
| 証明書失効確認 | OCSP / CRL 配布点 | NAT + Firewall（遮断した場合の TLS への影響を確認） |

設計上の注意：

- **FQDN 制御の限界**: Network Firewall の FQDN 許可は TLS の SNI / HTTP Host ヘッダに依存する。SNI を持たない通信・非 TLS 通信・生 IP 宛て通信の扱い（既定拒否を推奨）を明示的に決める
- **対称ルーティング**: Network Firewall のステートフル検査は、往路・復路が同じ firewall endpoint を通る対称ルーティングが必須。connector サブネット／firewall サブネット／NAT サブネットを分離し、AZ ごとの firewall endpoint と各ルートテーブルを設計する（本ドキュメントの全体図は概念図であり、これらを省略している）
- **SG・NACL との責務分担**: Firewall（egress 統制）と SG（宛先リソース保護。例: RDS はコネクタ SG からのみ 5432 許可）で役割を分けて管理する

**付録: 許可ドメインリスト（叩き台・要実測）**

```
# LLM（Anthropic API 直を選んだ場合のみ。Bedrock 採用時は VPC endpoint 化して不要）
api.anthropic.com

# npm
registry.npmjs.org

# PyPI（本体 + 配布ファイルの CDN）
pypi.org
files.pythonhosted.org

# Git ホスティング（GitHub の場合）
github.com
api.github.com
codeload.github.com
objects.githubusercontent.com
raw.githubusercontent.com
```

npm / PyPI などのレジストリは CDN 配下で実ドメインが分散しやすく、ドメインルールの許可範囲は想定より広がりがち。**Network Firewall をまずアラート（検知のみ）モードで運用して実トラフィックのドメインを収集し、リストを確定してから遮断モードへ切り替える**手順を推奨する。

#### Claude Code の認証方式（Anthropic API 直 vs Bedrock）

`/run` フックで注入する AWS 実行ロールとは別に、**Claude Code 自身が LLM を呼び出すための認証情報**の注入方式を決める必要がある。ここに長期 API キーが登場すると「長期クレデンシャル排除」の主張が崩れるため、本設計の要となる選択。

| 観点 | Anthropic API 直 + Secrets Manager | Bedrock 経由（`CLAUDE_CODE_USE_BEDROCK=1`） |
|---|---|---|
| クレデンシャル | API キーの保管・ローテーションが残る | 実行ロールの IAM のみで完結 |
| egress | Anthropic API ドメインの許可が必要 | Bedrock の VPC endpoint で閉域化でき、外向き許可をさらに絞れる |
| 監査 | Anthropic 側コンソール依存 | CloudTrail / Bedrock の呼び出しログに乗る |
| モデル追従 | 最速 | リージョン・モデル対応にラグの可能性 |

**推奨は Bedrock 経由**。長期クレデンシャル排除・egress 統制・CloudTrail 監査という本設計の3本柱すべてと整合し、`/run` フックで受け取る実行ロールがそのまま LLM 呼び出しの認可を兼ねる。最新モデルへの即時追従を優先する場合のみ Anthropic API 直を選び、その場合も API キーはイメージに焼き込まず（「スナップショット共通化の罠」参照）、`/run` フックで Secrets Manager から起動時に取得する。

なお全体図は Anthropic API 直の構成を描いている。Bedrock 採用時は「NAT + Firewall → Anthropic API」の経路が「Bedrock VPC endpoint」に置き換わる。最終決定は対象モデルの Bedrock 対応状況の確認後に行う（Open Questions 参照）。

### 設計判断

- **ttyd 等の Web ターミナルを自前で入れない**: `SHELL_INGRESS` が標準で pty アクセスを提供するため。自前実装は攻撃面と運用負荷を増やすだけ
- **EC2 + SSM（B案）ではなく MicroVM を選ぶ条件**: チームで「エージェント用の隔離環境を必要なときだけ払い出す」ユースケースでは、常駐させない・人数分すぐ払い出せる・鍵管理ゼロという MicroVM の利点が勝る
- **棄却しない代替案**: 個人の常用開発機としては EC2 + SSM が引き続き適切（エディタ連携・状態永続性で優位）。用途で使い分ける
- **作業成果の永続化**: 状態がセッション限りのため、作業ディレクトリは EFS（VPC egress 経由で NFS マウント）か git push で外に出す設計とする

### IaC とスクリプトの責務分担

Terraform AWS プロバイダは MicroVM 未対応だが、**CloudFormation には `AWS::Lambda::MicrovmImage` と `AWS::Lambda::NetworkConnector` が存在する**ため、長寿命リソース（イメージ・コネクタ）は IaC で管理できる。IaC 化しない（すべきでない）のは、起動・トークン発行などのエフェメラルな操作のみ。

| 層 | 手段 | 実行者・頻度 |
|---|---|---|
| VPC / Firewall / IAM / S3 / EFS | Terraform | インフラチーム、変更時のみ |
| MicroVM イメージ | CloudFormation / CDK（CI から更新） | Dockerfile 変更時 |
| egress connector | CloudFormation / CDK | ネットワークチーム、ほぼ一度 |
| 起動・接続・終了 | CLI ラッパー | 開発者、毎日 |

**① Terraform で管理する層（既存の AWS リソース）**

- ネットワーク: VPC、各サブネット（connector / firewall / NAT）、ルートテーブル、NAT Gateway
- egress 統制: Network Firewall（または egress プロキシ）と egress 許可ルール（「egress 許可リストとルーティングの設計」参照）、必要な VPC endpoint
- セキュリティグループ: コネクタ用 SG と、RDS 側にその SG からの接続を許可するルール
- S3 バケット: イメージ zip の置き場（イメージと同一リージョン必須）
- IAM: MicroVM の実行ロール、開発者に `run-microvm` / `create-microvm-shell-auth-token` / `terminate-microvm` のみ許可する Identity Center の Permission Set
- EFS: 永続化用のファイルシステムとマウントターゲット（採用する場合）

**② CloudFormation / CDK で管理する層（MicroVM の長寿命リソース）**

- イメージ: `AWS::Lambda::MicrovmImage`。Dockerfile + `/run` フック一式を zip → S3 アップロード → スタック更新。CI パイプラインで「Dockerfile 変更 → スタック更新」を自動化する
- egress connector: `AWS::Lambda::NetworkConnector`。Terraform 管理のサブネット ID・SG ID をパラメータとして渡す。ネットワークチームがスタックを所有し、開発者にはコネクタ ID を配る権限分離が可能
- Terraform に統一したい場合は、`aws_cloudformation_stack` でスタックを包むか、Cloud Control API 経由（awscc プロバイダ）で同リソースを扱えるかを検証する（要確認）。生 CLI スクリプトによる作成はドリフト検知・削除追従がなく、CloudFormation 対応がある現状では採用理由が弱い

**③ CLI ラッパーで日常的に実行する層（払い出し・接続）**

仮に IaC 対応があっても state 管理すべきでない領域。MicroVM は最大8時間で消えるエフェメラルな存在のため。

- `run-microvm`（ingress に `SHELL_INGRESS`、egress にコネクタ ID、idle-policy / maximum-duration 指定）
- `create-microvm-shell-auth-token --expiration-in-minutes 30` → 接続
- `terminate-microvm`

開発者体験としては、この3操作を `agent-vm up` / `agent-vm shell` / `agent-vm down` のような CLI ラッパー（Makefile やシェルスクリプトで十分）にまとめて配布する。コネクタ ID・イメージ ID はラッパーの設定ファイルに焼き込み、開発者が MicroVM API を意識せずに使えるようにする。

シェルトークンは30分で失効するため、長時間のエージェントセッションではトークン失効による切断が前提になる。設計方針は次の2段構え：

- **MicroVM 側**: エージェントは tmux 上で起動し、pty が切断されてもセッションとプロセスが継続するようにする（切断時のプロセス継続挙動は実機検証が必要 — Open Questions 参照）
- **ローカル側**: `agent-vm shell` が「トークン再取得 → 再接続 → tmux アタッチ」までを透過的に行い、開発者は失効を意識しない

### リスク・注意点

- **エンドポイント制約**: MicroVM の専用エンドポイント前に ALB や CloudFront を置けず、カスタムドメインも不可。ブラウザ IDE を中で動かす場合は、トークン更新と WebSocket サブプロトコルを処理するローカルプロキシを挟むのが推奨パターン。Remote SSH 前提の Zed 連携と相性が悪いのもこのため
- **状態揮発**: 最大8時間で環境ごと消える。永続化設計（EFS / git push）を運用ルールとして徹底する必要がある
- **サスペンド復帰時の外部接続**: DB コネクションや期限付きトークンはサスペンド中に切れている可能性があるため、再接続前提で使う
- **スナップショット共通化の罠**: イメージビルド時に生成したシークレットや接続は全 MicroVM で共有される。個別の値は `/run` フックで起動後に生成すること
- **プラットフォーム制約**: ARM64（Graviton）のみ。S3 バケットとコネクタはイメージと同一リージョン必須
- **IaC の分断**: Terraform AWS プロバイダは MicroVM 未対応のため、イメージ・コネクタは CloudFormation / CDK 管理となり、Terraform との2系統運用になる（統一手段は「IaC とスクリプトの責務分担」②参照）。起動・トークン発行は引き続き CLI ラッパーの整備が前提
- **データプレーンの監査空白**: シェルセッション内操作のマネージドなログ記録（SSM Session Manager のセッションログ相当）が SHELL_INGRESS にあるかは未確認。無い場合は VPC Flow Logs・egress プロキシログ・MicroVM 内での操作記録で補完する（セキュリティ設計の監査の項参照）
- **同時起動数クォータ**: チーム全員への払い出しが前提のため、リージョンごとの同時起動数・リソースクォータを事前に確認し、必要なら引き上げ申請する
- **新しいサービス**: 情報が少なく、仕様変更やベストプラクティスの変化に追従するコストを見込む

## 前回の案との位置づけ

| 観点 | EC2 + SSM（B案） | MicroVM 案 |
|---|---|---|
| 常駐コスト | 常駐前提 | 常駐させない（最大8時間で自動終了） |
| 払い出し速度 | インスタンス起動・セットアップが必要 | RUNNING まで約2秒 |
| 鍵・クレデンシャル管理 | SSM で軽減されるが管理は残る | 長期鍵なし（SSO 一時認証情報＋短命シェルトークン） |
| エディタ連携 | Remote SSH 等が使える | 弱い（ローカルプロキシが必要） |
| 状態の永続性 | ある | セッション限り |
| 情報の充実度 | 豊富 | 新しく情報が少ない |

**切り分け**: 個人の常用開発機なら EC2 + SSM、チームで「エージェント用の隔離環境を必要なときだけ払い出す」なら MicroVM。

## Open Questions（未決事項）

本設計の採否には影響しないが、実装前に決着させる事項。意図的に先送りしているものであり、考慮漏れではない。

1. **LLM 認証方式の最終決定**: 推奨は Bedrock 経由だが、利用したいモデルの Bedrock 対応状況（リージョン・バージョン・クォータ）を確認してから確定する
2. **SHELL_INGRESS のセッションログ有無**: 一次情報での確認が必要。無い場合の補完策（VPC Flow Logs / egress プロキシログ / `script` による操作記録の外部転送）のどれを採るか
3. **コスト試算**: vCPU・メモリの課金モデルに基づく「1人1日あたり」の概算（idle-policy によるサスペンド時間を織り込む）と、EC2 常駐案との損益分岐点
4. **同時起動数・リソースクォータの実値**: チーム人数分の同時起動が既定クォータに収まるかの確認と、引き上げ申請の要否
5. **シェル切断時のプロセス継続挙動**: pty 切断で tmux セッションとエージェントプロセスが維持されるかの実機検証と、`agent-vm shell` の自動再接続実装
6. **RDS の IAM DB 認証対応**: 対象エンジン・バージョンでの対応可否と、IAM 認証特有の接続数制約が運用に影響しないかの確認
7. **egress 許可ドメインの実測**: Network Firewall のアラートモードで収集した実トラフィックに基づき、付録の叩き台リストを確定する
