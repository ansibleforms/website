---
layout: default
title: "Kubernetes"
parent: "アップグレード"
nav_order: 4
translated_from: 4fb1f962b09645a1999473388ee9fa0d045c6813
---

# Kubernetes
{: .no_toc }

Helm チャートで作成したインストールをアップグレードします
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

チャートの各バージョンは 1 つの AnsibleForms リリースをデプロイします。アップグレードでは、既存の values を使って新しいチャートのバージョンをインストールします。永続ボリューム上のデータはそのまま残ります。何も変更しないアップグレードでは、Pod には手が加えられません。

---

## アップグレードの前に

問題が起きたときに元に戻せるよう、アップグレードの準備をします。

* **設定 → バックアップ** で **バックアップを取ります** 。新しいリリースは初回起動時にデータベースのスキーマをアップグレードします。
* クラスターの外にも **データベースを保存します** 。方法は [下記](#save-the-database) のとおりです。 [ロールバック](#roll-back) ではこれを読み込みます。
* **values ファイルがチャートの values の完全なコピーになっていませんか?** その場合は古いイメージのままになります。まず [values ファイル](#your-values-file) を参照してください。
* 現在のバージョンと新しいバージョンの間のリリースについて **[変更履歴](../changelog) を読みます** 。
* **新しいメジャーバージョンに移行しますか?** 先に [v7 へのアップグレード](../upgrade-7.html) に従ってください。
* values の変更点について **チャートの [変更履歴](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) を読みます** 。
* **生成された認証情報を使っている場合** （ `secrets.generate` ）は、 `<release>-secrets` Secret をバックアップしてください。 `ENCRYPTION_SECRET` は復元できません。
* **6.5 から移行しますか?** チャートにランナーとほかの設定が加わります。まず [6.5 から 7 へ](#from-65-to-7) を参照してください。
* **7.2 から移行しますか?** サーバー Pod 内のランナーのモードが変わります。 [7.2 から 7.3 へ](#from-72-to-73) を参照してください。
* **7.6 以前から移行する場合：** チャートの MySQL が 8.4 から 9.7 に変わります。先に [7.6 から 7.7 へ](#from-76-to-77) を参照してください。
* **7.8 以前から移行しますか?** ランナーは各ジョブを専用の Pod で実行します。 [7.8 から 7.9 へ](#from-78-to-79) を参照してください。
* **7.13 以前から移行しますか?** MySQL の root は、自分で閉じるまでどのホストからも接続できる状態のままです。 [7.13 から 7.14 へ](#from-713-to-714) を参照してください。
* **`config.yaml` を ConfigMap に置いている場合** （ `forms.configMap` ）：これは 7.11.0 から非推奨で、8.0 では読み込まれなくなります。ロール、カテゴリ、定数は、それらに使用するリポジトリに保持してください。

### データベースを保存する

チャート自身の MySQL データベースをファイルに書き出します。最後まで書き出されていれば、最後の行は `-- Dump completed` で始まります。

```bash
kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
  sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --databases AnsibleForms' > ansibleforms-before.sql
```

### values ファイル

イメージのバージョンはチャートの values に含まれています。 `helm show values` が書き出すようなすべての values を含むファイルは、作成した日のイメージを固定します。アップグレードは新しいバージョンを報告しますが、古いリリースが動き続けます。変更した values だけを残してください。次のコマンドは、それらを `>` で始まる行として一覧表示します。

```bash
diff <(helm show values ansibleforms/ansibleforms --version <the version the file was made from>) my_values.yaml
```

これらの行を親キーの下に置いて新しいファイルにコピーし、以後はそのファイルを使います。自分で選んだイメージもそこに入れます。

---

## 6.5 から 7 へ

チャート 7 はアプリの隣にランナーを追加し、両方を uid 1000 で実行します。全体の一覧は、チャートの変更履歴の [Upgrading from 6.x](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) にあります。7.9.0 以降は、さらに次の点が加わります。

* [自分の変更だけ](#your-values-file) を含む values ファイルから始めます。6.5 の完全なファイルでは、6.5 のイメージと、データベースを確認しないプローブが残ります
* MySQL 9.7 のために [7.6 から 7.7 へ](#from-76-to-77) の手順を行います
* `ANSIBLE_PATH` は `applications.server.env` に残します。ランナーはプレイブックをアプリから受け取ります
* ロール、コレクション、 `ansible.cfg` など、プレイブックが自分のフォルダーの外で読むものは `containers.rte.podPerJob.mounts` に指定します。各ジョブは専用の Pod で実行されます
* サーバーは 1 つだけ動作します。1 を超える `replicas` は取り除きます
* Argo CD、Flux、 `helm template` を使う場合は、 `applications.server.env.ACCESS_TOKEN_SECRET` と `applications.rte.token` を設定します。そこではチャートがこれらを作成できません

---

## 7.2 から 7.3 へ

チャート 7.3.0 では、アプリの隣にあるランナー（チャート 7.9.0 までは Node ランナー）を、7.3.0 で非推奨になり 8.0.0 で削除されるデータベースモードから移行します。アプリは `127.0.0.1` のランナーに接続して 1 本の WebSocket を開いたままにします（ `RTE_MODE=inbound` 、 [モード](../rte/modes.html) を参照）。

* `rte` コンテナーは `DB_HOST` 、 `DB_USER` 、 `DB_PASSWORD` 、 `ENCRYPTION_SECRET` 、 `RTE_URL` を受け取らなくなり、ジョブのファイルを共有ボリュームから取得します（ `RTE_FILES=local` ）
* チャートの構成シードは、トークンとアドレスを持つ AnsibleForms の認証情報と、それでサインインする `rte_mode: inbound` のランナーを宣言します。チャートのシードを使っていれば、何もする必要はありません
* `containers.rte.seedRunner: false` を指定している場合や独自の構成シード（ `CONFIG_SEED_PATH` ）を使っている場合、ランナーは自分自身を追加しなくなります。シードまたは **接続 → ランナー** で自分で宣言してください。 `http://127.0.0.1:<port>` とトークンを持つ AnsibleForms の認証情報と、それを指定する `rte_mode: inbound` の種類 AnsibleForms のランナーです。方法はアップグレード後に Helm が表示するノートに記載されています

7.3.0 以降、チャートは `runner.enabled` でランナーだけをインストールすることもできます（ [Kubernetes 上のランナー](../installation/kubernetes.html#a-runner-on-kubernetes) を参照）。

---

## 7.6 から 7.7 へ

チャート 7.7.0 は、8.4 の次の LTS リリースである MySQL 9.7 を実行します。8.4 が動いている間に次の手順を済ませておけば、データベースは Pod の再起動時にその場でアップグレードされます。独自のデータベース（ `mysql.enabled: false` ）を使う場合は、何もする必要はありません。

1. どのアップグレードの前とも同じく、データベースをバックアップします
2. MySQL 9 にはなくなった `mysql_native_password` でまだサインインしているユーザーを一覧表示し、それぞれを自身のパスワードのまま `caching_sha2_password` に移行します（MySQL の Deployment の名前は `kubectl -n ansibleforms get deploy` でわかります）。

   ```bash
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. values の `mysql.config` に `mysql_native_password=ON` を追加していた場合は、取り除きます。これがあると MySQL 9 は起動を拒否します
4. リリースをアップグレードします。当面 8.4 を使い続けるには、values で `containers.mysql.image: mysql:8.4` を設定します

---

## 7.8 から 7.9 へ

チャート 7.9.0 では、Node ランナーに代わって [AnsibleForms ランナー](../rte/runner/) が各ジョブを専用の Pod で実行します（ [EE イメージを選ぶ](../installation/kubernetes.html#4-choose-the-ee-image) を参照）。

* 共有ボリュームから読むプレイブックのファイルは、そのリポジトリか `containers.rte.podPerJob.mounts` に置きます
* `containers.rte.podPerJob.enabled: false` にすると Node ランナーのまま、各ジョブはこれまでどおりそのコンテナーで動きます
* `keepOnUninstall` は `helm uninstall` でボリュームと鍵を残します。 [アンインストール](../installation/kubernetes.html#uninstalling) を参照

### ボリュームのロールやコレクションを使うプレイブック

Docker では、各ジョブはボリュームのロールとコレクションを `/etc/ansible/roles` と `/etc/ansible/collections` で受け取ります。Kubernetes のジョブの Pod は [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-ee-image) にあるものしかマウントせず、それらを使うプレイブックは失敗します。

values ファイルで、両方を読み取り専用で各ジョブの Pod にマウントします。

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # rte コンテナー内
          mountPath: /etc/ansible/roles                     # 各ジョブの Pod 内
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

パスは先にボリューム上に必要です。ないと Kubernetes が root 所有の空フォルダーを作り、 `ansible.cfg` なら全ジョブが失敗します。

---

## 7.13 から 7.14 へ

チャート 7.14.0 が MySQL の root を閉じるのは新規インストールだけです。また、ingress-nginx に自分のアノテーションは必要なくなりました。

* **MySQL の root**: 7.13.0 までのチャートで作成したインストールでは、root はアプリのデータベースのパスワードでどのホストからもサインインできます。MySQL がこれらの設定を読み込むのはデータディレクトリが空のときだけなので、アップグレードではここは何も変わらず、アプリは引き続き動作します。バックアップを取ってから、チャートの README にある [Closing root on an existing install](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/README.md#closing-root-on-an-existing-install) の手順で手動で閉じてください
* **root のパスワード**: `applications.mysql.rootPassword` または `containers.mysql.existingRootSecret` は、その手順の最後にだけ設定してください。これらは MySQL のパスワードを変更せず、このページのコマンドはこれらで指定したパスワードでサインインします
* **ingress-nginx**: チャートは `proxy-body-size: 10g` を設定するようになり、 `rewrite-target` は設定しなくなりました。 `ingress.extraAnnotations` にある自分の `proxy-body-size` が引き続き優先されるので、それより小さいものは削除してください（ [AnsibleForms を開く](../installation/kubernetes.html#7-open-ansibleforms) を参照）

自分で用意したデータベース（ `mysql.enabled: false` ）を使う場合は、最後の項目だけが当てはまります。

---

## 1. 新しいチャートのバージョンを探す

チャートリポジトリを更新し、利用できるチャートのバージョンを一覧表示します。

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. リリースをアップグレードする

インストール時と同じ `helm upgrade` コマンドを、自分の values ファイルと新しいチャートのバージョンを指定して実行します。

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <chart version>
```

OCI レジストリを使う場合は、チャートとして `oci://ghcr.io/ansibleforms/charts/ansibleforms` を指定します。

---

## 3. アップグレードを確認する

新しい Pod を待ってから、Pod が実行しているイメージを一覧表示します。AnsibleForms の各イメージは新しいバージョンでなければなりません。古いものがあれば、まだ [values ファイル](#your-values-file) で固定されています。

```bash
kubectl -n ansibleforms get pods -w
kubectl -n ansibleforms get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```

チャートのテストは、Web ページと MySQL のポートが応答することを確認します。バージョン、サインイン、ランナーは確認しません。チャート 7.13.0 までは、 `BASE_URL` が設定されていると失敗します。

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

MySQL はバージョンが変わるとファイルをアップグレードします。遅いディスクや大きなデータベースでは、Kubernetes が途中で再起動しないように、先に `containers.mysql.startup.failureThreshold` を引き上げてください。

AnsibleForms では、 **ヘルプ → バージョン情報** で実行中のバージョンを確認でき、 **可観測性 → 概要 → ステータス** でデータベース、スキーマ、AnsibleForms が依存するその他のシステムの状態を確認できます。

---

## ロールバック

**7.11.0 以降** に戻る場合は、古いチャートだけで済みます。 `helm rollback` ではなく、アップグレードとして実行します。

```bash
helm upgrade ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <old chart version>
```

`helm rollback` は古い MySQL イメージも戻します。7.7.0 以降から 7.6.x 以前に戻ると MySQL 8.4 になり、9.7 のファイルを拒否します。Helm は成功を報告しますが、MySQL は起動しません。すでに実行してしまった場合は、下記のステップ 5 で MySQL が元に戻ります。

**それより古いリリース** に戻る場合は、そのデータベースと構成も戻す必要があります（ [古いリリースに戻す](index.html#going-back-to-an-older-release) を参照）。

1. AnsibleForms がアップグレード前に作成したバックアップを探します。説明は *Before the upgrade to* と新しいバージョンです。

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent/backups && grep -H description */meta.yaml'
   ```

2. その `config.yaml` とフォームを戻し、7.11.0 で追加された `roles` フォルダー (7.9.0 より前に戻る場合は `categories` と `constants` も) を、その後にそこで行った変更ごと削除します。

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent && cp backups/<folder>/config.yaml config.yaml && rm -rf roles && cp -r backups/<folder>/forms/. forms/'
   ```

3. アプリを停止します。

   ```bash
   kubectl -n ansibleforms scale deploy/ansibleforms-server --replicas=0
   kubectl -n ansibleforms wait --for=delete pod -l app.kubernetes.io/component=server --timeout=90s
   ```

4. データベースを空にし、 [保存した](#save-the-database) ファイルを読み込みます。

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms"'
   kubectl -n ansibleforms exec -i deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < ansibleforms-before.sql
   ```

5. MySQL を 9.7 のままにして、古いチャートをインストールします。これでアプリも再び起動します。

   ```bash
   helm upgrade ansibleforms ansibleforms/ansibleforms \
     --namespace ansibleforms \
     --values my_values.yaml \
     --version <old chart version> \
     --set containers.mysql.image=mysql:9.7
   ```

7.7.0 より古いチャートを実行している間は、values に `containers.mysql.image: mysql:9.7` を残してください。
