---
layout: default
title: "Docker と Podman"
parent: "AnsibleForms ランナー"
nav_order: 3
translated_from: b93b4be196478a232398c89a3ed6b631145b4d2b
---

# Docker と Podman 上のランナー
{: .no_toc }

コンテナーホスト上でランナーを実行し、そのジョブを隣のコンテナーで動かします
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 始める前に

ランナーはエンジンの API を通じてジョブごとにコンテナーを起動するので、必要なのはエンジンのソケットだけで、ホストのほかのものは使いません。

1. 16 文字以上のトークンを選び、 `RTE_TOKEN` にします。参加すると、コントローラーがそれを Runner のために保存します。
2. 任意で、 [参加トークン](../../runners/list.html#join-tokens) （ `afj_...` ）を `RTE_JOIN_TOKEN` に指定します。初回にランナーがすぐに承認されます。ない場合は、管理者が **接続 > ランナー** で承認します（ [ランナーの承認](../../runners/list.html#approving-a-runner) を参照）。
3. `RTE_NAME` で名前を付けます。ない場合の名前は `rte-<hostname>-<port>` で、コンテナーとともに変わります。

各ジョブのコンテナーは、 `RTE_IMAGE` が指定するイメージ（既定は `ghcr.io/ansibleforms/ansibleforms-rte-core:7` ）で動きます。ホストになければホストがプルします。

---

## Docker

Docker ソケットをマウントし、ランナーのユーザー（uid 1000）がソケットを開けるように、ソケットのグループを与えます。

```bash
docker run -d --name af-runner --hostname af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_JOIN_TOKEN=<a join token, afj_...> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

`/app/dist/persistent` のボリュームにはスプールとファイルのキャッシュが入ります。再起動したランナーが中断した所から読み続けられるよう、残してください。ホスト名も変えないでください。ランナーはホスト名でジョブのコンテナーを見つけるので、別の名前の新しいコンテナーでは実行中のジョブが置き去りになり、abandoned で終わるか、 [チェックポイント](../../jobs/pausing.html#resuming-after-a-runner-restart) があれば一時停止になります。アウトバウンドのランナーには外部から到達するものがないので、ポートは公開しません。

ジョブのコンテナーは、ランナー自身のネットワークではなく、エンジンの既定のネットワークで動きます。プレイブックは、Compose プロジェクトのほかのサービスに名前では到達できません。

---

## Docker Compose

同じものをサービスとして実行し、状態は名前付きボリュームに置きます。

```yaml
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    hostname: af-runner         # 固定：新しいコンテナーが前のコンテナーのジョブを見つけられます
    restart: unless-stopped
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: runner-1
      RTE_TOKEN: ${RTE_TOKEN}
      RTE_JOIN_TOKEN: ${RTE_JOIN_TOKEN}
    group_add:
      - ${DOCKER_GID}           # the group of /var/run/docker.sock on the host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - runner:/app/dist/persistent
volumes:
  runner:
```

---

## Podman

`RTE_ENGINE=podman` を設定し、ランナーが探す場所 `/run/podman/podman.sock` に Podman ソケットをマウントします。

```bash
podman run -d --name af-runner --hostname af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_ENGINE=podman \
  -v /run/podman/podman.sock:/run/podman/podman.sock \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

ランナーは uid 1000 で動くので、そのユーザーがソケットを開ける必要があります。rootless の Podman のソケットは `$XDG_RUNTIME_DIR/podman/podman.sock` にあるので、代わりにそれをマウントします。別の場所にマウントしたソケットは `RTE_ENGINE_SOCKET` で指定します。

---

## インバウンド

インバウンドのランナーは自分の `PORT` で待ち受け、コントローラーがそこに接続します。

```bash
docker run -d --name af-runner --hostname af-runner --restart unless-stopped -p 8000:8000 \
  -e RTE_MODE=inbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_URL=http://runner-1.example.com:8000 \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

`CONTROLLER_URL` があると参加を申請し、 `RTE_URL` はコントローラーが接続するアドレスです。 `CONTROLLER_URL` がない場合は何も呼び出しません。 [インバウンド](../modes.html#inbound) のとおり、 **接続 > ランナー** で種類 AnsibleForms、モード **インバウンド** のランナーを追加してください。

平文の `http` ではトークンが暗号化されずにネットワークを通り、ランナーはそのことを警告します。プライベートネットワーク内で使うか、 [`HTTPS=1`](settings.html#the-runner-itself) でソケットを TLS で提供してください。

---

## ジョブ内のホストのフォルダー

7.9.0 から、AWX の「Paths to expose to isolated jobs」のように、 `RTE_JOB_MOUNTS` で各ジョブのコンテナーにホストのフォルダーやファイルを渡せます。これはカンマ区切りの `host:container[:ro|rw]` の一覧で、どちらのパスも絶対パスです。 `rw` でない限り読み取り専用で、ホストに置いた `ansible.cfg` 、ロール、コレクション、python パッケージに使います。誤ったエントリがあるランナーは起動せず、どのエントリかを示します。

```bash
-e RTE_JOB_MOUNTS=/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ssh:/home/node/.ssh
```

最初のパスはランナー自身のパスです。同じエンジンのコンテナー内では、ランナーは最初のジョブで自分のマウントを調べ、そのパスを含むマウントの背後にあるホストのフォルダーをジョブに渡します。上の例では `af-runner` ボリュームのフォルダーです。 [バイナリ](#the-binary) のようにホスト上で直接動く場合は、ランナーのパスがそのままホストのパスです。

ランナーに `PYTHONPATH` が設定されていれば、それも各ジョブに届きます。この方法でマウントした python パッケージのためです。Kubernetes では、同じ設定が代わりにランナーの Pod のボリュームをマウントします（ [ジョブ内のランナーのボリューム](kubernetes.html#the-runners-volumes-in-the-jobs) を参照）。

---

## バイナリ

[ansibleforms/runner](https://github.com/ansibleforms/runner/releases) の各リリースには、amd64 と arm64 用の Linux 静的バイナリがあります。

```bash
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/ansibleforms-rte-runner_linux_amd64
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 0755 ansibleforms-rte-runner_linux_amd64 /usr/local/bin/ansibleforms-rte-runner
```

バイナリは同じ [設定](settings.html) を環境から読み込み、各ジョブをやはりコンテナーで実行するので、ホストには Docker か Podman が必要で、バイナリのユーザーにはソケットへのアクセスが必要です。バイナリは自分自身を各ジョブのコンテナーにコピーします。スプールとファイルのキャッシュは既定で `/app/dist/persistent` の下のフォルダーです。ホスト上では `RTE_SPOOL_PATH` と `RTE_CACHE_PATH` を自分のフォルダーに向けてください。

```bash
CONTROLLER_URL=https://forms.example.com \
RTE_NAME=runner-1 RTE_TOKEN=<at least 16 characters> \
RTE_SPOOL_PATH=/var/lib/af-runner/spool RTE_CACHE_PATH=/var/lib/af-runner/files \
ansibleforms-rte-runner
```

`ansibleforms-rte-runner version` はバージョンを表示し、 `ansibleforms-rte-runner health` は動作中の Runner が `PORT` で応答するかを確認し、7.14.0 からはエンジンを使えるかも確認します。
