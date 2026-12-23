---
layout: default
title: "概念"
nav_order: 3
translated_from: 47a680671c91cc1711e72bcf90416e2d6573f5e9
---

# 概念
{: .no_toc }

このドキュメント全体で使う用語と、それぞれの説明ページへのリンク
{: .fs-6 .fw-300 }

---

## 用語集

用語（英語のアルファベット順）：

| 用語 | 意味 |
|---|---|
| **[AnsibleForms ランナー](rte/runner/)** | プレイブックとワークフローを実行するランナー。アプリでの種類は **AnsibleForms** です。各ジョブを専用のコンテナーまたは Pod で実行します |
| **[承認ポイント](forms/approval.html)** | ジョブの一時停止。十分な数の承認者が承認するか、そのうちの 1 人が却下するまで続きます |
| **[ビルダー](rte/builder.html)** | デザイナーで定義した実行環境をビルドし、そのイメージをレジストリにプッシュするサービス。ジョブは実行しません |
| **[カテゴリ](repositories/categories.html)** | 「フォーム」ページに表示されるフォームのツリーのグループ。 `controller_categories:` の下に置きます |
| **[構成シード](seed/)** | ランナーや認証情報などの管理オブジェクトを宣言する YAML ファイル（ `CONFIG_SEED_PATH` ） |
| **[git での設定](repositories/config-as-code.html)** | コードとしての設定。git リポジトリに置かれ、双方向に読み書きされる設定、アクセス、接続 |
| **[定数](repositories/constants.html)** | すべてのフォームがプレースホルダー `$(NAME)` で参照できる値。 `controller_constants:` の下に置きます |
| **[コントローラー](how-it-works.html#architecture)** | AnsibleForms サーバー。Web インターフェース、API、その背後のデータベースからなります。各ジョブをランナーに渡し、自身ではプレイブックを実行しません |
| **[認証情報](credentials.html)** | `ENCRYPTION_SECRET` で暗号化して保存されたログイン情報。ユーザーとパスワード（およびホスト、ポート、データベース）、または 7.3.0 以降は LDAP ディレクトリ、SSO プロバイダー、ランナー、HashiCorp Vault などのサービスのアドレスとシークレット |
| **[デザイナー](designer/)** | カテゴリ、定数、フォーム、プレイブック、インベントリ、変数ファイル、ワークフロー、実行環境を編集するブラウザー上のエディター。一度に 1 人が使います |
| **[実行環境](runtime-environments.html)** | 略して EE。ジョブが実行されるイメージで、python、ansible-core、コレクションを備えます（ `ansibleforms-rte-full` または独自のもの） |
| **[式](expressions/)** | フィールドの値を計算する JavaScript。ブラウザー（ `runLocal: true` ）またはサーバーで実行されます |
| **[Extravars](formfields/)** | フィールドの値から組み立てられ、プレイブックやテンプレートに送られる変数 |
| **[フォーム](forms/)** | 入力を集め、プレイブック、テンプレート、またはワークフローを実行する YAML の定義 |
| **[フォームフィールド](formfields/)** | `text` 、 `enum` 、 `checkbox` など、フォームの 1 つの入力。その値は extravar になります |
| **[ジョブ](jobs/)** | フォームの 1 回の実行。ステータス、extravars、出力を持ち、ジョブ履歴に残ります |
| **[参加トークン](runners/list.html#join-tokens)** | 管理者を待たずに、新しいランナーまたはビルダーをすぐに承認するトークン（ `afj_...` ） |
| **[起動時の検証](launch-validation/)** | 誰が送信したかにかかわらず、起動のルールと extravars についてサーバー自身が行う検査 |
| **[Node ランナー](rte/run.html)** | 最初の AnsibleForms ランナー。 `AF_ROLE=rte` で起動したサーバーで、すべてのプレイブックを自身のコンテナー内で実行します。非推奨で、8.0 で削除されます |
| **[通知チャネル](notification-channels.html)** | 通知や承認依頼の送り先となるメールサーバー、Slack や Teams のチャネル、Telegram のチャット、または Webhook |
| **[永続フォルダー](customization/paths.html)** | 再起動やアップグレードをまたいで AnsibleForms が保持しなければならないファイルを置くフォルダー |
| **[プレースホルダー](expressions/placeholders.html)** | `$(name)` と書く参照。別のフィールドの値、定数、または現在のユーザーに置き換えられます |
| **[レジストリ](registries.html)** | 実行環境のイメージのプッシュ先とプル元になるコンテナーレジストリ |
| **[リポジトリ](repositories/)** | AnsibleForms がクローンして最新の状態に保つ git リモート。用途の種類で指定したフォーム、プレイブック、設定に使います |
| **[ロール](repositories/roles.html)** | ユーザーとグループの集まり。フォームには、そのフォームを表示・実行できるロールを列挙します。全員を対象にするには `default` です |
| **[ロールオプション](repositories/role-options.html)** | `showDesigner` や `allowJobRelaunch` など、メンバーに機能を許可するロールのスイッチ |
| **[ランナー](runners.html)** | ジョブの実行場所。 **接続 > ランナー** で追加します。プレイブックには AnsibleForms ランナー、テンプレートやジョブには AWX、AAP、Ascender、Semaphore、Rundeck、Jenkins を使います。フォームは `runner:` で 1 つを選ぶか、その種類の既定のランナーで実行されます |
| **[スケジュール](jobs/schedules.html)** | 選んだ時刻に一度だけ、または繰り返し、後で実行するように設定したフォーム |
| **[シークレットストア](secret-stores/)** | 認証情報のユーザーとパスワードを提供する、HashiCorp Vault または CyberArk への接続 |
| **[サブフォーム](forms/subform.html)** | `list` フィールドの行や `yaml` フィールドのオブジェクトを記述する、再利用可能なフィールドの集まり |
| **[ワーカー](production/scaling.html#roles)** | スケジュール、バックアップ、リポジトリの同期など、コントローラーのバックグラウンド処理。コントローラーノードが複数ある場合は独立したプロセスになります |
| **[ワークフロー](workflows/)** | 成功時、失敗時、または常にでつながれたプレイブック、承認、その他のワークフローのグラフ。AWX の構文で記述します |
{: .terms }
