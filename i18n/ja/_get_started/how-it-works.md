---
layout: default
title: "仕組み"
nav_order: 2
translated_from: a6e5f98f580df3cff4f16e468d38a62cdee2af6a
---

# 仕組み
{: .no_toc }

インストールの構成要素、起動時に起きること、データの保存場所
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## アーキテクチャ

コントローラーは、MySQL データベースを使って Web アプリケーションと REST API を提供する Node.js サーバーです。フォームは YAML ファイルから読み取り、自分では何も実行しません。各ジョブを [ランナー](runners.html) に渡します。プレイブックは [AnsibleForms ランナー](rte/runner/) に渡され、ランナーはジョブごとに [実行環境](runtime-environments.html) のイメージから専用のコンテナーで `ansible-playbook` を実行します。テンプレートやジョブは AWX、AAP、Ascender、Semaphore、Rundeck、Jenkins に渡されます。

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">AnsibleForms のアーキテクチャ</title>
<desc id="afd-desc">ブラウザーと任意の MCP クライアントがコントローラーと通信します。コントローラーはデータを MySQL と永続フォルダーに保存し、データソース、シークレットストア、Git リポジトリ、ログインプロバイダー、通知チャネル、Syslog サーバー、トレースコレクター、任意のモデルプロバイダーに接続します。各ジョブはランナーに渡します。プレイブックは 1 つ以上ある AnsibleForms ランナーのいずれかにそれぞれ 1 本の WebSocket で渡し、ランナーはジョブごとのコンテナーで ansible-playbook を実行して出力を返します。コンテナーは実行環境のイメージから作られます。テンプレートやジョブは AWX、AAP、Ascender、Semaphore、Rundeck、Jenkins に渡します。任意の AnsibleForms ビルダーは、コントローラーからビルドを受け取り、実行環境のイメージをビルドします。</desc>
<style>
.afd-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afd-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afd-solid{fill:var(--body-background-color)}
.afd-back{stroke-opacity:.45}
.afd-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afd-opt{stroke-dasharray:5 4}
.afd-t{fill:currentColor;font-size:12px;font-weight:600}
.afd-s{fill:var(--af-muted);font-size:10.5px}
.afd-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afd-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afd-go{stroke:var(--link-color);stroke-opacity:.85;stroke-width:1.5;fill:none}
</style>
<defs>
<marker id="afd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afd-box" x="20" y="70" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="99" text-anchor="middle">ブラウザー</text>
<text class="afd-s" x="105" y="118" text-anchor="middle">フォーム、ジョブ、チャット</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">MCP クライアント</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">任意</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">コントローラー</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Web アプリと REST API</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">フォームエンジン、式</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">ワークフロー、スケジュール</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">MCP サーバー（任意）</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">データソース</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">DB、REST API、ファイル</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">シークレットストア</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Git リポジトリ</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">フォーム、プレイブック、設定</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">ログインプロバイダー</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">通知チャネル</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">メール、Slack、Teams など</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Syslog、トレース収集</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">ログ、監査証跡、トレース</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">モデルプロバイダー</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">任意、チャットアシスタント</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">永続フォルダー</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">フォーム、プレイブック、ロール</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="445" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="463" text-anchor="middle">ジョブ、設定、監査ログ</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">ランナー</text>
<rect class="afd-inner afd-back afd-opt" x="398" y="416" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="392" y="422" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="386" y="428" width="158" height="60" rx="8"/>
<text class="afd-t" x="465" y="453" text-anchor="middle" style="font-size:11.5px">AnsibleForms ランナー</text>
<text class="afd-s" x="465" y="471" text-anchor="middle">1 つ以上</text>
<rect class="afd-inner afd-opt" x="568" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="437" text-anchor="middle">AWX</text>
<rect class="afd-inner afd-opt" x="656" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="437" text-anchor="middle">AAP</text>
<rect class="afd-inner afd-opt" x="568" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="471" text-anchor="middle">Ascender</text>
<rect class="afd-inner afd-opt" x="656" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="471" text-anchor="middle">Semaphore</text>
<rect class="afd-inner afd-opt" x="568" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="505" text-anchor="middle">Rundeck</text>
<rect class="afd-inner afd-opt" x="656" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="505" text-anchor="middle">Jenkins</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="553" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="559" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-opt" x="395" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="470" y="590" text-anchor="middle">ジョブのコンテナー</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">EE イメージから</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">ジョブごとのコンテナー</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">ジョブ、出力</text>
<text class="afd-s" x="448" y="364">WebSocket でプレイブック</text>
<rect class="afd-box afd-opt" x="210" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="590" text-anchor="middle">AnsibleForms ビルダー</text>
<text class="afd-s" x="285" y="608" text-anchor="middle">任意、EE イメージをビルド</text>
<polyline class="afd-line afd-opt" points="370,332 370,530 285,530 285,563" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="360" y1="595" x2="393" y2="595" marker-end="url(#afd-arrow)"/>
</svg>
</div>

図の各コンポーネントには、それぞれ次の役割があります。

| コンポーネント | 役割 |
|---|---|
| **ブラウザー** | Vue の Web アプリケーション。フォーム、 [デザイナー](gui/designer-and-git.html) 、ジョブ履歴、設定 |
| **コントローラー** | フォームを評価し、ジョブを記録し、ワークフローとスケジュールを実行し、各ジョブをそのランナーに渡して追跡し、 [REST API](api/) を提供します |
| **ランナー** | ジョブの実行場所で、 **接続 > ランナー** で追加します。フォームは `runner: <name>` で 1 つを指定するか、その種類の既定のランナーを使います（ [ランナー](runners.html) を参照） |
| **AnsibleForms ランナー** | 1 つ以上の [AnsibleForms ランナー](rte/runner/) です。それぞれが [ansible フォーム](forms/ansible.html) を、 [実行環境](runtime-environments.html) のイメージから、その python ライブラリとコレクションとともにジョブごとのコンテナーで実行し、出力と最終的なステータスを 1 本の WebSocket でコントローラーに返します。データベースの認証情報は持ちません（ [ジョブの実行の流れ](run/) を参照） |
| **AnsibleForms ビルダー** | 任意。1 つ以上の [ビルダー](rte/builder.html) です。それぞれがデザイナーで定義した [実行環境](runtime-environments.html) をビルドし、そのイメージを [レジストリ](registries.html) にプッシュします。ランナーはそこからイメージをプルします |
| **AWX** | 任意のランナー。 [AWX フォーム](forms/awx.html) がジョブテンプレートまたはワークフローテンプレートを起動し、コントローラーがその出力を追跡します |
| **AAP** | 任意のランナー。AWX と同じで、Red Hat Ansible Automation Platform 用です |
| **Ascender** | 任意のランナー。AWX と同じで、Ascender 用です |
| **Semaphore** | 任意のランナー。 [Semaphore フォーム](forms/semaphore.html) がテンプレートを起動し、コントローラーがその出力を追跡します |
| **Rundeck** | 任意のランナー。 [Rundeck フォーム](forms/rundeck.html) がジョブを起動し、コントローラーがその出力を追跡します |
| **Jenkins** | 任意のランナー。 [Jenkins フォーム](forms/jenkins.html) がジョブをビルドし、コントローラーがその出力を追跡します |
| **MySQL / MariaDB** | ジョブとその出力、監査ログ、そしてコントローラーの動作に使うユーザー、認証情報、設定を保持します。読み書きするのはコントローラーだけです |
| **永続フォルダー** | フォーム、プレイブック、ロールなど、どのリポジトリにもないファイルと、リポジトリのクローン、ログ、バックアップを保持します |
| **データソース** | フィールドを埋めます。 [データベースのクエリ](formfields/enum.html) 、 [REST API](expressions/rest-apis.html) 、ファイル、 [その他の関数](expressions/remote.html) です |
| **シークレットストア** | 使用時に認証情報のユーザーとパスワードを提供します。 [シークレットストア](secret-stores/) を参照してください |
| **Git リポジトリ** | フォーム、プレイブック、ワークフローと、7.8.0 からはユーザー、認証情報、ランナー、設定も、YAML ファイルとしてバージョン管理下に置きます（ [git での設定](repositories/config-as-code.html) を参照） |
| **ログインプロバイダー** | ローカルユーザーに加えて、 [LDAP、Entra ID、OIDC](authentication/) でユーザーをサインインさせます |
| **通知チャネル** | [通知](notifications/jobs.html) と承認依頼を運びます。 [メール、Slack、Microsoft Teams、Telegram、Webhook](notification-channels.html) です |
| **Syslog サーバー** | ログと監査証跡を書き込まれるそばから受け取ります。 [Syslog](production/logs.html#syslog) を参照してください |
| **トレースコレクター** | 任意で、7.13.0 から。各ジョブの OpenTelemetry トレースを受け取ります。 [トレース](production/tracing.html) を参照してください |
| **MCP クライアント、チャット** | 任意で、どちらも既定ではオフです。 [MCP サーバー](mcp/) と [チャットアシスタント](chat/) で、チャットアシスタントにはモデルプロバイダーが必要です |

既定では、1 つのコンテナーがコントローラーを Web アプリとバックグラウンド処理とともに実行し、その隣で 1 つの AnsibleForms ランナーが動きます。ロードバランサーの背後に複数のアプリノードを置く構成とバックグラウンド処理を実行するワーカーについては [スケーリング](production/scaling.html) を、ランナーの追加については [複数のランナー](rte/several.html) を参照してください。

### 使用している技術

各部分は、次のコンポーネントで構築されています。

| 部分 | 技術 |
|---|---|
| **コントローラー** | Node.js と Express |
| **データベース** | MySQL または MariaDB |
| **Web インターフェース** | Vue 3、Bootstrap 5、Font Awesome |
| **AnsibleForms ランナー** | Go。各ジョブを Docker、Podman、Kubernetes で実行します |
| **AnsibleForms ビルダー** | Go。イメージは BuildKit でビルドします |

---

## フォームを起動すると何が起きるか

起動は、ブラウザーからでも [REST API](api/jobs.html) からでも、同じステップを通ります。

1. **読み込み** : コントローラーはフォームをファイルから読み取り、ユーザーの [ロール](repositories/roles.html) が許可するものだけを送り、サーバー側の式を評価します
2. **送信** : ブラウザーはフィールドの値を extravars に変換し、 `POST /api/v2/job` に送ります
3. **チェック** : コントローラーはユーザーのロールでフォームを読み込み直し、 [起動時の検証](launch-validation/) が有効なら値をチェックします
4. **記録** : ジョブがステータス `running` で保存され、AnsibleForms がジョブについてプレイブックに伝える内容 (ID、フォーム、ユーザー、バージョン) が `__ansibleforms__` として extravars に追加されます
5. **承認** : [`approval`](forms/approval.html) ポイントを持つフォームは、承認者がジョブを受け入れるまで待ちます
6. **認証情報** : プレイブックの場合、コントローラー（ランナーではありません）がフォームの認証情報をデータベースまたは [シークレットストア](secret-stores/) から読み取ります
7. **実行** : ジョブはそのランナー、つまりフォームが `runner:` で指定したもの、またはその種類の既定のランナーに渡されます。プレイブックの場合、コントローラーはその AnsibleForms ランナー用に封をした認証情報とともに、ランナーの WebSocket 経由でジョブを送り、ランナーが新しいコンテナーで `ansible-playbook` を実行します（ [ジョブの実行の流れ](run/) を参照）。テンプレートやジョブは AWX、AAP、Ascender、Semaphore、Rundeck、Jenkins が実行します。 [ワークフロー](workflows/) はそのノードを、それぞれ専用のランナー上の個別のジョブとして実行します
8. **追跡** : コントローラーは届いた出力をデータベースに保存します。プレイブックの場合はランナーがソケット経由で送り、それ以外はほかのランナーから読み取ります。7.12.0 からは、 [`AWX_WEBSOCKET`](customization/features.html#env_AWX_WEBSOCKET) がオン（既定ではオフ）の場合、AWX、AAP、Ascender はポーリングされる代わりに、変更のたびに自分の WebSocket でプッシュします。フォームのページは 2 秒ごとにジョブを読み直し、「ジョブ」ページはコントローラーが変更を通知するたびにライブで追従します
9. **終了** : ジョブは最終的なステータスになり、フォームが求めていれば、その [`notifications`](notifications/jobs.html) がメールと [通知チャネル](notification-channels.html) に送られます

---

## 保存場所

ファイルにだけ保存されるものもあれば、MySQL データベースにだけ保存されるものもあります。ユーザー、接続、スケジュール、ほとんどの設定はデータベースにあり、git に保持することもできます。

| 対象 | ファイル | MySQL データベース |
|---|---|---|
| フォーム、プレイブック、ワークフロー、インベントリ、変数ファイル、ロール、カテゴリ、定数 | 常に： [git リポジトリ](repositories/) または永続フォルダー | いいえ |
| デザイナーで定義した [実行環境](rte/designer.html) | 常に：git リポジトリ | いいえ |
| ユーザー、グループ、認証情報、シークレットストア、データベース、ランナー、スケジュール、通知チャネル、サインイン、外観 | git リポジトリを [それらに使用する](repositories/config-as-code.html) 場合（7.8.0 から） | 常に：コントローラーが動作に使うコピー |
| **全般** 、 **ジョブ** 、 **セキュリティ** 、 **MCP** の設定、SSH キー、既知のホスト | 常に：サーバーの `.env` と SSH フォルダー、およびそれらに使用する git リポジトリ | **公開ルート URL** のみ |
| ジョブ、出力、承認、保存済みジョブ、API トークン、監査ログ | いいえ | 常に |

### git
{: .no_toc }

リポジトリは、各種類のオブジェクトを YAML ファイルに保持し、双方向に読み書きします。プルするとファイルの変更がデータベースに取り込まれ、アプリで保存するとファイルに書き戻されます。書き戻された変更は、 **プッシュ** で git に送るまでそこで待ちます。このとき、オブジェクトの内容を決めるのはファイルで、データベースには実際に使われるコピーと、git には決して送られないものが保持されます。たとえばスケジュールでは、フォームと実行タイミングはファイルにあり、最終実行とステータスはデータベースにだけあります。それらに使用するリポジトリがない場合、これらのオブジェクトはデータベースにだけあります。

git がシークレットを保持することは決してありません。ファイルは `${LDAP_BIND_PASSWORD}` のような変数を指定し、その値はサーバー自身がデータベースに暗号化して保持します（ [環境からのシークレット](secrets-from-the-environment.html) を参照）。これらのオブジェクトをファイルで宣言するもう一つの方法が [構成シード](seed/) で、起動のたびに適用されます。

### データベース
{: .no_toc }

MySQL データベース `AnsibleForms` です。 `ALLOW_SCHEMA_CREATION` が `0` でない限り、最初の起動時に作成されます。最後の列は、git リポジトリにも保持できるものを示します。

| 対象 | 内容 | git にも |
|---|---|---|
| **ジョブ** | すべての [ジョブ](jobs/) と、そのステータス、extravars、出力 | いいえ |
| **承認** | ジョブを [承認または却下](forms/approval.html) した人と、 [委任](profile/approvals/delegating.html) | はい（委任） |
| **保存済みジョブ** | 再び読み込むためにユーザーが [保存した](jobs/stored-jobs.html) フォームの値 | いいえ |
| **スケジュール** | [スケジュール](jobs/schedules.html) と、その最終実行とステータス | はい。最終実行とステータスは除きます |
| **ユーザーとグループ** | ローカルの [ユーザーとグループ](users-and-groups.html) （パスワードはハッシュ化）と、最後に確認された時点の LDAP と SSO のユーザー | はい。パスワードは除きます。LDAP または SSO のユーザーについては、説明とサインインのブロックだけです |
| **認証情報** | [認証情報](credentials.html) 。シークレットは [`ENCRYPTION_SECRET`](customization/security.html#env_ENCRYPTION_SECRET) で暗号化されます | はい。シークレットは除きます |
| **接続** | ランナー、シークレットストア、データベース、レジストリ、リポジトリ、通知チャネル、Syslog サーバー、トレースコレクター | はい。シークレットは除きます |
| **サインイン** | [LDAP と SSO](authentication/) の設定 | はい。シークレットは除きます |
| **外観** | [外観](appearance.html) の設定、ラベル、お知らせ | はい |
| **免責事項** | [免責事項](disclaimer.html) の版と、それらに同意した人 | はい（版） |
| **API トークン** | ユーザーが作成した [API トークン](profile/api-token.html) の一覧（トークン自体は含みません）と、早期に終了したセッション | いいえ |
| **監査ログ** | 誰が、いつ、何を変更したか（ [監査ログ](observability/audit-log.html) を参照） | いいえ |

### 永続フォルダー
{: .no_toc }

どのリポジトリにもないものと、サーバーが自身のために書き込むものを保持します。イメージでは `/app/dist/persistent` 、ソースからの場合は `server/persistent` です。各パスには専用の [変数](customization/paths.html) があります。

| 既定のパス | 変数 | 内容 |
|---|---|---|
| `roles/` | [`ROLES_PATH`](customization/paths.html#env_ROLES_PATH) | どのリポジトリも保持しないロール（ [ロール](repositories/roles.html) を参照） |
| `categories/` | [`CATEGORIES_PATH`](customization/paths.html#env_CATEGORIES_PATH) | どのリポジトリも保持しないカテゴリ（ [カテゴリ](repositories/categories.html) を参照） |
| `constants/` | [`CONSTANTS_PATH`](customization/paths.html#env_CONSTANTS_PATH) | どのリポジトリも保持しない定数（ [定数](repositories/constants.html) を参照） |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | フォームファイル（ `.yaml` または `.yml` ）。必要ならサブフォルダーに分けられます |
| `vars/` | [`VARS_FILES_PATH`](customization/paths.html#env_VARS_FILES_PATH) | フォームが読み込む変数ファイル |
| `workflows/` | [`WORKFLOWS_PATH`](customization/paths.html#env_WORKFLOWS_PATH) | [ワークフロー](workflows/) ファイル |
| `inventories/` | [`INVENTORY_PATH`](customization/paths.html#env_INVENTORY_PATH) | インベントリ |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | `ansible` フォームのプレイブックと、その作業ディレクトリ |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | git リポジトリのクローンと、それらが保持するファイル |
| `forms_staging/` | [`FORMS_STAGING_PATH`](customization/paths.html#env_FORMS_STAGING_PATH) | デザイナーで保存し、まだリポジトリにプッシュしていないフォーム |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | デザイナーが保存の前に作成するコピー |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | データベースのバックアップ |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | `file` フィールドでアップロードされたファイル |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | 1 日ごとのログとエラーログ。 `ansibleforms.<date>.log` と `ansibleforms.errors.<date>.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | `HTTPS` が `1` の場合の証明書と鍵 |
| `.env` | | 設定ページから保存された環境変数（ `ALLOW_ENV_EDIT` が `0` の場合を除く） |

生成された SSH キーは [`HOME_PATH`](customization/paths.html#env_HOME_PATH) にあり、既定では永続フォルダーの外です。これらすべてをバックアップする方法は、 [バックアップ](production/backups.html) を参照してください。
