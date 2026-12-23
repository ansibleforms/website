---
layout: default
title: "トラブルシューティング"
parent: "AnsibleForms ビルダー"
nav_order: 6
translated_from: 9d17a2672db9f0bc5f2d01b436c45924c206af56
---

# トラブルシューティング
{: .no_toc }

ビルダーのメッセージの意味と確認すること
{: .fs-6 .fw-300 }

---

管理者向けです。ビルダーが起動しない、参加しない、またはプッシュしないときの対処方法を説明します。

起動や参加ができない理由はビルダーのログに出ます。ビルド自体のエラーはそのジョブのログにあります。

| 表示される内容 | 確認すること |
|---|---|
| `buildkitd stopped` 、 `failed to setup UID/GID map` | 二つのセキュリティオプションを付けて実行するか、 `BUILDKIT_HOST` を設定します。rootless の Podman では `--user 0 --privileged` を追加します |
| `violates PodSecurity` で Pod が起動しない | 名前空間が **privileged** レベルではありません。ラベルを付けるか、 `builder.buildkitHost` を設定します |
| 接続が 401 で拒否される | `RTE_NAME` または `RTE_TOKEN` がビルダーの名前とその認証情報のトークンではないか、参加トークンが使い切られた、期限切れ、または取り消し済みです |
| 接続が 409 で拒否される | ビルダーではなくランナーがその名前を持っています。別の `RTE_NAME` を設定します |
| `waiting for an admin to approve it` | **設定 > 接続 > ビルダー** で承認します |
| **ビルド** で `No builder is online` と表示される | ビルダーを起動して承認し、 **設定 > 接続 > ビルダー** でオンにします |
| `cannot build linux/arm64` 、または `linux/amd64` | ホストに、もう一方のアーキテクチャ用の QEMU がありません。 [amd64 と arm64](architectures.html) を参照してください |
| ビルドが `Waiting for a free slot` で待つ | ビルダーは許された数だけビルドを実行しています。 **設定** タブの **最大同時ビルド数** を上げるか、ビルダーを追加してください |
| プッシュで `unauthorized` と表示される | レジストリの認証情報のユーザー、パスワード、トークン。レジストリの **接続テスト** で確認できます |
| プッシュで `x509: certificate signed by unknown authority` と表示される | レジストリの証明書が自己署名です。その **TLS チェック** をオフにします |
| `server gave HTTP response to HTTPS client` | レジストリが平文の http で応答しています。レジストリには https でのみ接続します |
| **ビルド** で `The registry '<name>' is disabled` と表示される | レジストリがオフです。 **接続 > レジストリ** でオンにします |
| `the signing key does not open with its password` | 署名鍵の認証情報のパスワードが鍵のものではありません。イメージは署名なしでプッシュされています |
