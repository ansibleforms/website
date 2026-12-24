---
layout: default
title: "Docker"
parent: "アップグレード"
nav_order: 3
translated_from: 7f0a0de4961a6428e3351b49ead98a20b037a8d7
---

# Docker
{: .no_toc }

docker-compose を使わない単独のコンテナーをアップグレードします
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

単独のインストールは、コンテナーを置き換えることでアップグレードします。新しいイメージを pull し、古いコンテナーを削除して、同じ `run` コマンドで新しいコンテナーを起動します。バージョン 7 以降、コンテナーは 2 つあり、常に同じリリースです。AnsibleForms と、プレイブックを実行する [ランナー](../rte/runner/docker.html) で、ランナーは各ジョブを専用のコンテナーで実行します。ファイルはマウントした `/app/dist/persistent` フォルダーに、データは MySQL に保存されているため、どちらもそのまま残ります。

---

## アップグレードの前に

問題が起きたときに元に戻せるよう、アップグレードの準備をします。

* **設定 → バックアップ** で **バックアップを取ります** 。新しいリリースは初回起動時にデータベースのスキーマをアップグレードします。
* 現在のバージョンと新しいバージョンの間のリリースについて **[変更履歴](../changelog) を読みます** 。
* **新しいメジャーバージョンに移行しますか?** 先に [v7 へのアップグレード](../upgrade-7.html) に従ってください。
* **6.5 から移行しますか?** 7 のイメージは root ではなく uid 1000 で動作します。マウントするフォルダーの所有者を一度だけこのユーザーにしてください。たとえば `sudo chown -R 1000:1000 /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh` です。
* **7.2 から移行しますか?** ランナーは専用のファイルを使い、アプリがランナーに接続するようになります。まず [7.2 から 7.3 へ](#from-72-to-73) を参照してください。
* **Node ランナーを実行していますか?** `ansibleforms-rte-full` の `rte` コンテナーは、 [ステップ 2](#2-replace-the-containers) で AnsibleForms ランナーに移行します。

---

## 7.2 から 7.3 へ

7.2.0 までは、Node ランナーはデータベースの設定を含むアプリの環境ファイルを読み取り、 `RTE_URL` から自分自身をランナーとして追加していました。これがデータベースモードで、7.3.0 で非推奨になり、8.0.0 で削除されます。7.3.0 以降、アプリはランナーに接続して 1 本の WebSocket を開いたままにし（ `RTE_MODE=inbound` 、 [モード](../rte/modes.html) を参照）、ランナーはデータベースの設定を持ちません。ステップ 2 の前に一度だけ、次を行います。

1. [インストール](../installation/docker.html#prepare-the-folders) と同じように `/srv/apps/ansibleforms/rte.env` を作成し、 `RTE_MODE=inbound` 、同じ `RTE_TOKEN` 、 `RTE_FILES=local` 、 `PORT=8000` 、 `HTTPS=0` 、 `RTE_IMAGE` 、 `RTE_JOB_MOUNTS` を設定します。 `DB_*` 、 `ENCRYPTION_SECRET` 、 `RTE_URL` は入れません
2. そのモードでランナーを宣言します。インストールの [構成シード](../seed/) 、つまり AnsibleForms の認証情報（ `url: http://rte:8000` 、 `password: ${RTE_TOKEN}` ）とランナー `rte` （ `rte_mode: inbound` ）を持つ `persistent/seed.yaml` を追加し、アプリの環境ファイルに `CONFIG_SEED_PATH=/app/dist/persistent/seed.yaml` を追加します。またはシードを使わずに、ランナーの初回起動のために `CONTROLLER_URL` （アプリのアドレス）と `RTE_URL=http://rte:8000` を `rte.env` に追加し、 `RTE_NAME` に **接続 → ランナー** でのランナーの名前を設定します。ランナーは自分のトークンでサインインし、AnsibleForms が自動で新しいモードに移行します（ [モード](../rte/modes.html#database-deprecated) を参照）

シードを使う場合は、アプリの環境ファイルにも同じトークンの `RTE_TOKEN` を入れます。シードがそこから読み取るためです。

---

## 1. 新しいイメージを pull する

実行しているタグの最新のイメージをダウンロードします。AnsibleForms、ランナー、そしてそのジョブが実行される実行環境（ `RTE_IMAGE` ）です。ランナーはホストにないときだけ実行環境を pull するので、ここで改めて pull します。

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker pull ghcr.io/ansibleforms/ansibleforms:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman pull ghcr.io/ansibleforms/ansibleforms:7
podman pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
podman pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
</div>

---

## 2. コンテナーを置き換える

古いコンテナーを削除し、 [インストール](../installation/docker.html) の `run` コマンドで新しいコンテナーを起動します。アプリは環境ファイルから、AnsibleForms のデータベースユーザー（root ではない）を使ったデータベースの接続設定を読み取ります。ランナーはデータベースの設定を含まない専用の `rte.env` を読み取り、ジョブのコンテナーを起動するためにエンジンのソケットをマウントします。アプリは両方のコンテナーが共有するネットワーク経由でランナーに接続します。

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker stop ansibleforms rte
docker rm ansibleforms rte

docker run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

docker run -d --name rte --hostname rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman stop ansibleforms rte
podman rm ansibleforms rte

podman run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

podman run -d --name rte --hostname rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env -e RTE_ENGINE=podman \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /run/podman/podman.sock:/run/podman/podman.sock --group-add "$(stat -c %g /run/podman/podman.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

</div>
</div>

`ansibleforms-rte-full:7` から起動した `rte` コンテナー（以前このページで示していたもの）は [Node ランナー](../rte/run.html) で、非推奨であり 8.0 で削除されます。AnsibleForms ランナーに移行するには、 [インストール](../installation/docker.html#prepare-the-folders) のとおり `rte.env` に `RTE_IMAGE` と `RTE_JOB_MOUNTS` を追加し、上記のコマンドで起動します。それまで Node ランナーを使い続けるには、これまでどおり `ansibleforms-rte-full:7` から、ソケットなしで、停止時にプレイブックが終われるよう `--stop-timeout 30` を付けて起動します。

6.5 から移行する場合は、まだランナーのコンテナーがないため、 `stop` と `rm` のコマンドはアプリだけを対象にします。共有ネットワークは `docker network create ansibleforms` （または `podman network create ansibleforms` ）で一度だけ作成します。[インストール](../installation/docker.html#prepare-the-folders) と同じように、データベースの接続設定、 `ENCRYPTION_SECRET` 、16 文字以上の `RTE_TOKEN` 、 `CONFIG_SEED_PATH` をアプリの環境ファイルに入れ、 `rte.env` と構成シードを作成します。6.5 のインストールで別のフォルダーをマウントしていた場合は、そのフォルダーを使ってください。シードによってランナーが **接続 → ランナー** に既定のランナー `rte` として追加されます。[v7 へのアップグレード](../upgrade-7.html#playbooks-run-on-a-runner) を参照してください。

---

## 3. アップグレードを確認する

起動中の AnsibleForms のログを追います。新しいリリースの初回起動ではデータベースのスキーマがアップグレードされます。

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker logs -f ansibleforms
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman logs -f ansibleforms
```

</div>
</div>

ランナーは専用のログを書き込み、 `docker logs rte` で確認できます。AnsibleForms では、 **ヘルプ → バージョン情報** で実行中のバージョンを確認でき、 **可観測性 → 概要 → ステータス** でデータベース、スキーマ、AnsibleForms が依存するその他のシステムの状態を確認できます。

---

## ロールバック

**7.11.0 以降** に戻る場合は、古いタグだけで済みます。AnsibleForms のイメージ、ランナーのイメージ、ジョブのイメージ（ `RTE_IMAGE` ）に、 `7` の代わりに以前実行していたバージョン（ **ヘルプ → バージョン情報** に表示されていたもの）を指定して、ステップ 2 をもう一度実行します。

**それより古いリリース** に戻る場合は、アップグレード前に作成されたバックアップも必要です（ [古いリリースに戻す](index.html#going-back-to-an-older-release) を参照）。

1. ステップ 2 と同じように、両方のコンテナーを停止して削除します
2. データベースを空にしてバックアップを読み込みます。 `<folder>` はバックアップのフォルダーで、AnsibleForms のデータベースユーザーを使います。

   ```bash
   cd /srv/apps/ansibleforms/persistent
   mysql -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mysql -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

3. バックアップの構成とフォームを戻し、7.11.0 で追加された `roles` フォルダー (7.9.0 より前に戻る場合は `categories` と `constants` も) を削除します。

   ```bash
   sudo cp backups/<folder>/config.yaml config.yaml
   sudo cp -r backups/<folder>/forms/. forms/
   sudo rm -rf roles
   ```

4. 古いバージョンのタグでコンテナーを起動します

ランナーのイメージには 7.8.0 より前のリリースがありません。それより古いバージョンでは、同じバージョンの `ansibleforms-rte-full` から [Node ランナー](../rte/run.html) を起動します。6.5 にはランナーがなく、root で動作します。 `ssh` フォルダーを `/root/.ssh` にマウントしてアプリだけを起動し、6.5 は 7 のシードを拒否するため、アプリの環境ファイルから `CONFIG_SEED_PATH` を取り除きます。7 で `ENCRYPTION_SECRET` を追加した場合は、それも取り除きます。
