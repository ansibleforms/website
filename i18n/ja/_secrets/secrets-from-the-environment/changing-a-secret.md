---
layout: default
title: "シークレットの変更"
parent: "環境からのシークレット"
nav_order: 5
translated_from: 83313cb8242195321bb331afd8828acfeff08aa4
---

# シークレットの変更
{: .no_toc }

サーバーに新しい値を渡し、使わせます
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者向けです。サーバーは起動時にしか環境を読み込まないため、新しい値には再起動が必要です。

---

## 手順

Git リポジトリでは、再起動の後にプルも必要です。

1. 値が保管されている場所（シークレット管理ツール、 `Secret` 、またはファイル）で値を変更します。
2. [サーバーを再起動します](#restarting-the-server)。
3. 構成シードは起動時に適用されます。Git リポジトリでは、リポジトリの **プル** を使うか、次のプルを待ちます。

---

## サーバーの再起動

再起動の方法は、サーバーが動作する場所によって異なります。

| 位置 | コマンド |
|---|---|
| Kubernetes | `kubectl rollout restart deployment/<name>` |
| Docker Compose | `docker compose up -d` |
| Docker または Podman | コンテナーを削除して、もう一度実行します。再起動だけでは古い変数が残ります |
| ネイティブインストール | `sudo systemctl restart ansibleforms` |

`Secret` が変わっても、誰が変更したかに関係なく、それを変数として読み込む Pod は再起動しません。アプリノードが複数ある場合は、すべて再起動してください。
