---
layout: default
title: "Docker と Podman"
parent: "AnsibleForms ビルダー"
nav_order: 2
translated_from: ad69cc971c623a28f017c5863b186bb464272014
---

# Docker と Podman
{: .no_toc }

Docker、Docker Compose、Podman でビルダーを実行する
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

ビルダーのコンテナーを手動で起動する管理者向けです。

---

## Docker

ビルダーは専用の rootless BuildKit を実行し、ユーザー名前空間を作るために二つのセキュリティオプションが必要です。

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

参加を申請するビルダーには、16 文字以上の専用トークンを `RTE_TOKEN` に指定し、すぐに承認させるには `RTE_JOIN_TOKEN` も指定します。ビルダーの [README](https://github.com/ansibleforms/builder#readme) にも同じコマンドがあります。

---

## Docker Compose

同じものをサービスとして実行します。作業フォルダーをボリュームに置くので、再起動しても BuildKit のキャッシュが残ります。

```yaml
services:
  builder:
    image: ghcr.io/ansibleforms/ansibleforms-rte-builder:7
    restart: unless-stopped
    security_opt: [seccomp=unconfined, apparmor=unconfined]
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: builder-1
      RTE_TOKEN: ${RTE_TOKEN}
    volumes:
      - builder:/home/node/work
volumes:
  builder:
```

---

## Podman

root の Podman では、Docker と同じコマンドの `docker run` を `podman run` に置き換えてビルダーを実行します。rootless の Podman では、さらに二つのオプション `--user 0` と `--privileged` が必要です。

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

rootless のコンテナーはすでにユーザー名前空間の中で動いており、そこでは rootlesskit がイメージの従属 ID を再びマッピングできません。そのためビルダーはコンテナーの root として動き、buildkitd を直接起動します。この root はホストのユーザー自身の特権のない ID で、 `--privileged` はそのユーザーの名前空間の中でだけケーパビリティを与えます。コンテナーは、実行するユーザーがホスト上ですでに持っている以上のものを得ません。buildkitd は作業ボリューム上で `overlayfs` スナップショッターを使います。 `BUILDKIT_SNAPSHOTTER` で別のものを指定できます（ `native` はどこでも動きますが低速で、 `fuse-overlayfs` には `--device /dev/fuse` が必要です）。rootless の Podman では、 [インストーラー](../../installation/installer.html#a-builder) がこれらのオプションを自動で書き込みます。
