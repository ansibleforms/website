---
layout: default
title: "ソースから"
parent: "アップグレード"
nav_order: 5
translated_from: 2d32c448ef7cb37eb010342e1fe6c1b4a2d523dc
---

# ソースから
{: .no_toc }

ソースからビルドしたインストールをアップグレードします
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

ソースからビルドしたインストールは、新しいリリースをチェックアウトし、再ビルドして、アプリケーションを再起動することでアップグレードします。設定、フォーム、プレイブック、証明書、ログは `server/persistent` に保存されており、Git やビルドによって変更されることはありません。

---

## アップグレードの前に

問題が起きたときに元に戻せるよう、アップグレードの準備をします。

* **設定 → バックアップ** で **バックアップを取ります** 。新しいリリースは初回起動時にデータベースのスキーマをアップグレードします。
* 現在のバージョンと新しいバージョンの間のリリースについて **[変更履歴](../changelog) を読みます** 。
* **新しいメジャーバージョンに移行しますか?** 先に [v7 へのアップグレード](../upgrade-7.html) に従ってください。
* 新しいリリースのビルドに使われている **Node.js のバージョンを確認します** 。ステップ 1 の `git fetch` の後に、 `git show <version>:.nvmrc` で表示できます。
* **MariaDB クライアントをインストールします** （ `mariadb-client` 、RHEL では `mariadb` ）。まだない場合のみです。バックアップに必要で、AnsibleForms はバックアップを作成するまでデータベースをアップグレードしません。
* **6.5 から移行しますか?** プレイブックは専用のランナーで実行されます。 [6.5 から 7 へ](#from-65-to-7) も参照してください。

---

## 6.5 から 7 へ

6.5 はプレイブックをアプリの中で実行していました。7 は 2 つ目のプロセスであるランナーで実行します。以下のステップに加えて、次を一度だけ行います。

1. 6.5 を停止する前に、MariaDB クライアントと `sshpass` をインストールし、バックアップを取り、 `persistent` フォルダー全体のコピーを保存します。バックアップにはプレイブック、証明書、 `persistent/.env` は含まれません。

   ```bash
   sudo apt-get install -y mariadb-client sshpass
   cp -a /srv/apps/ansibleforms/server/persistent ~/persistent-6.5
   ```

2. 新しいリリースの Node.js のバージョンに移行し、 `pm2 stop ansibleforms` でアプリを停止して、下記のステップ 1 と 2 を行います
3. 初回起動の前に、 `persistent/.env` に `RTE_TOKEN` と `CONFIG_SEED_PATH` を追加し、構成シード `persistent/seed.yaml` を作成します。どちらも [インストール](../installation/from-source.html#run) のとおりです
4. 下記のステップ 3 の代わりに、アプリを起動し、続いてランナーを初めて起動します。

   ```bash
   cd /srv/apps/ansibleforms/server
   pm2 restart ansibleforms
   AF_ROLE=rte RTE_MODE=inbound RTE_FILES=local PORT=8010 HTTPS=0 LISTEN_HOST=127.0.0.1 \
     NODE_ENV=production pm2 start index.js --name ansibleforms-rte
   pm2 save
   ```

既定のパスワードのままの管理者は、次のサインイン時に新しいパスワードを設定します。 `ADMIN_PASSWORD` は既存の管理者を変更しません。

---

## 1. 新しいリリースを取得する

リリースタグを取得し、目的のリリースをチェックアウトします。リリースタグにはバージョン番号が付いており、 `git tag` で一覧表示できます。 `main` ブランチには、まだリリースされていない変更が含まれていることがあります。

```bash
cd /srv/apps/ansibleforms
git fetch --tags
git checkout <version>
```

---

## 2. 再ビルドする

インストール時と同じ 3 つのステップで再ビルドします。まずクライアントを再ビルドします。

```bash
cd client
npm ci
npm run build
```

次にサーバーの依存関係を更新します。

```bash
cd ../server
npm ci --omit=dev
```

最後に、再ビルドしたクライアントをもう一度サーバーの `views` フォルダーにコピーします。

```bash
rm -rf views
mkdir views
cp -r ../client/dist/. views/
```

リポジトリのルートにある `.env.example` と自分の `persistent/.env` を比較し、リリースで追加された設定を取り込みます。

---

## 3. 再起動する

新しいコードを読み込むため、アプリケーションとそのランナー、 [Node ランナー](../rte/run.html) （ `AF_ROLE=rte` の同じサーバー）を再起動します。データベースのスキーマは初回起動時にアップグレードされます。

```bash
pm2 restart ansibleforms ansibleforms-rte
```

7.2 から移行する場合、ランナーはデータベースの設定と `RTE_URL` を使うデータベースモードで動いていました。このモードは 7.3.0 で非推奨になり、8.0.0 で削除されます。[インストール](../installation/from-source.html#run) にあるとおり、ランナーをインバウンドモードで起動し直し、シードまたは **接続 → ランナー** で AnsibleForms の認証情報とともに宣言します。手順は `pm2 delete ansibleforms-rte` の後に、その `pm2 start` コマンドです。

PM2 を使わずにアプリケーションを実行している場合は、 `npm run start` とランナーのプロセスを停止して、もう一度起動します。

---

## 4. アップグレードを確認する

起動中のアプリケーションのログを追います。

```bash
pm2 logs ansibleforms
```

バージョンだけでは、データベースがアップグレードされたかどうかはわかりません。アップグレードが済むと、次のコマンドは `{"status":"ready"}` を返します。アドレスとポートは自分のインストールのものにしてください。

```bash
curl -k https://localhost:8443/api/v2/ready
```

AnsibleForms では、 **ヘルプ → バージョン情報** で実行中のバージョンを確認でき、 **可観測性 → 概要 → ステータス** でデータベース、スキーマ、AnsibleForms が依存するその他のシステムの状態を確認できます。

---

## ロールバック

**7.11.0 以降** に戻る場合は、古いコードだけで済みます。以前実行していたバージョン（ **ヘルプ → バージョン情報** に表示されていたもの）を `git checkout <version>` でチェックアウトし、ステップ 2 と 3 のとおり再ビルドして再起動します。

**それより古いリリース** に戻る場合は、アップグレード前に作成されたバックアップも必要です（ [古いリリースに戻す](index.html#going-back-to-an-older-release) を参照）。

1. `pm2 stop ansibleforms ansibleforms-rte` で両方のプロセスを停止し、古いバージョンをチェックアウトして、ステップ 2 のとおり再ビルドします
2. データベースを空にしてバックアップを読み込みます。 `<folder>` はバックアップのフォルダーで、 `persistent/.env` のデータベースユーザーを使います。

   ```bash
   cd /srv/apps/ansibleforms/server/persistent
   mariadb -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mariadb -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

   独自の証明書を持つ MySQL サーバーが `self-signed certificate in certificate chain` で拒否される場合は、 `--ssl-verify-server-cert=OFF` を追加します
3. バックアップの構成とフォームを戻し、7.11.0 で追加された `roles` フォルダー (7.9.0 より前に戻る場合は `categories` と `constants` も) を削除します。

   ```bash
   cp backups/<folder>/config.yaml config.yaml
   cp -r backups/<folder>/forms/. forms/
   rm -rf roles
   ```

4. `pm2 restart ansibleforms ansibleforms-rte` で両方のプロセスをもう一度起動します

**6.5 に戻る場合** 、6.5 にはランナーがなく、7 の構成シードも拒否するため、アプリを起動する前にランナーも削除します。 `pm2 delete ansibleforms-rte` の後に `pm2 save` を実行します。 `persistent/.env` から `RTE_TOKEN` と `CONFIG_SEED_PATH` を取り除き、7 で `ENCRYPTION_SECRET` を追加した場合はそれも取り除きます。バックアップのパスワードは、それなしで暗号化されているためです。
