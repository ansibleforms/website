---
layout: default
title: "Docker と Podman"
parent: "環境からのシークレット"
nav_order: 3
translated_from: b8132f664bd1df8290cc6d254e9612501c20feff
---

# Docker と Podman
{: .no_toc }

ファイル、コマンドライン、またはエンジンのシークレット
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者向けです。コンテナーは作成時に変数を受け取るため、新しい変数には新しいコンテナーが必要です。

---

## Docker Compose

プロジェクトの `.env` ファイルは `env_file` でアプリに渡されるので、そこに 1 行追加するだけで済みます。シークレットを分けておくには、専用のファイルを追加します。

```yaml
services:
  app:
    env_file:
      - ./.env
      - ./secrets.env      # LDAP_BIND_PASSWORD=...
```

どちらのファイルも git に入れず、所有者だけが読めるようにしてください（ `chmod 600` ）。Compose は値の中の `$` を置き換えるので、それを含む値は単一引用符で囲みます。

---

## docker run と podman run

[Docker でのインストール](../installation/docker.html) と同じく、コンテナーの起動に使う環境ファイルに変数を追加します。

```bash
docker run --env-file /srv/apps/ansibleforms/ansibleforms.env ...
```

ここでは値が書いたとおりにそのまま使われるので、引用符で囲まないでください。値なしの `-e LDAP_BIND_PASSWORD` はシェルの変数を渡すので、パスワードがシェルの履歴に残りません。

---

## Podman のシークレット

Podman は自分でシークレットを保管し、変数として渡せます。

```bash
printf '%s' "$LDAP_BIND_PASSWORD" | podman secret create ldap_bind_password -
podman run --secret ldap_bind_password,type=env,target=LDAP_BIND_PASSWORD ...
```

---

## Docker Swarm のシークレット

Swarm はシークレットを `/run/secrets` の下にファイルとしてマウントします。AnsibleForms には `*_FILE` 変数がないので、独自のエントリポイントでファイルを変数に読み込みます。

```yaml
services:
  app:
    image: ghcr.io/ansibleforms/ansibleforms:7
    secrets:
      - ldap_bind_password
    entrypoint:
      - /bin/sh
      - -c
      - |
        export LDAP_BIND_PASSWORD="$$(cat /run/secrets/ldap_bind_password)"
        exec /usr/bin/tini -- node ./index.js
secrets:
  ldap_bind_password:
    external: true
```

二重の `$$` は、Compose で `$` を 1 つ書くための書き方です。最後の行はイメージ自身のエントリポイントで、サーバーを正常に停止させます。

---

## シークレット管理ツールからスクリプトで取得する

スクリプトでシークレットを読み取ってコンテナーを起動すれば、ディスクには何も書き込まれません。

```bash
export LDAP_BIND_PASSWORD="$(vault kv get -field=password secret/ansibleforms/ldap)"
docker run -e LDAP_BIND_PASSWORD ...
```

エンジンはコンテナーの変数を保持します。 `docker inspect` を実行できる人なら誰でも読み取れます。
