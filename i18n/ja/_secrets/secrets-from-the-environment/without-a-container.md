---
layout: default
title: "コンテナーを使わない場合"
parent: "環境からのシークレット"
nav_order: 4
translated_from: b467281525878a3c52b54d2c8228a67c18346e6b
---

# コンテナーを使わない場合
{: .no_toc }

ネイティブインストール、独自のサービス、またはシェル
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者向けです。独立したプロセスとして動作するサーバーは、そのサービス、または起動に使うシェルから変数を受け取ります。

---

## ネイティブインストール

[ネイティブインストール](../installation/native.html) では、アプリは `app.env` の設定を使う systemd サービスとして動作します。そこに変数を追加し、サービスを再起動します。

```bash
sudo systemctl restart ansibleforms
```

---

## 独自のサービス

自分で書いたユニットでは、root だけが読めるファイルにシークレットを置きます。

```ini
[Service]
EnvironmentFile=/etc/ansibleforms/secrets.env
```

---

## シェルから

サーバーを [ソースから](../installation/from-source.html) 起動する場合は、先に変数をエクスポートします。

```bash
export LDAP_BIND_PASSWORD='<password>'
npm start
```
