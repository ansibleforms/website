---
layout: default
title: "環境からのシークレット"
nav_order: 3
has_children: true
has_toc: false
translated_from: 7cabf1f4c40242061cf8395bfe9d30b452ad600b
---

# 環境からのシークレット
{: .no_toc }

パスワードやトークンを、構成シードや Git リポジトリに書かずに渡します
{: .fs-6 .fw-300 }

---

AnsibleForms の設定をファイルで管理する管理者向けです。ファイル内の `${VARIABLE}` がどのように値を得るかを、プラットフォームごとに説明します。

---

## 仕組み

[構成シード](seed/) と [Git リポジトリ](repositories/config-as-code.html) のファイルは、シークレットそのものではなく、その名前を書きます。値はサーバーの環境変数から取得されます。

```yaml
controller_credentials:
  - name: ldap-bind
    credential_type: ldap
    user: cn=ansibleforms,ou=services,dc=example,dc=com
    password: ${LDAP_BIND_PASSWORD}
```

リポジトリのファイルはこのように始まります。構成シードでは、同じ項目を `credentials:` とその `items:` の下に置きます。 [例](seed/example.html) を参照してください。

つまり、シークレットには 2 つの手順が必要です。

1. ファイルでは、パスワードの代わりに `${LDAP_BIND_PASSWORD}` と書きます。
2. 以下のページのとおり、サーバーの環境で `LDAP_BIND_PASSWORD` を設定します。

変数は **アプリ** が動作する場所で設定します。アプリノードが複数ある場合は、すべてのノードで設定します。ランナーには不要です。

---

## このセクションの内容

お使いのプラットフォームのページから始めてください。

| ページ | 内容 |
|---|---|
| [ファイル内の変数](secrets-from-the-environment/variables-in-files.html) | 変数の書き方と、シードとリポジトリの違い |
| [Kubernetes](secrets-from-the-environment/kubernetes.html) | `Secret` 、External Secrets、Sealed Secrets、SOPS、Vault のインジェクター |
| [Docker と Podman](secrets-from-the-environment/docker-and-podman.html) | Compose、 `docker run` 、Podman と Swarm のシークレット、またはスクリプト |
| [コンテナーを使わない場合](secrets-from-the-environment/without-a-container.html) | ネイティブインストール、独自のサービス、またはシェル |
| [シークレットの変更](secrets-from-the-environment/changing-a-secret.html) | 各プラットフォームでの新しい値の設定 |
| [トラブルシューティング](secrets-from-the-environment/troubleshooting.html) | メッセージと、変数が届いたかどうかの確認 |

---

## 環境変数を使わない方法

[シークレットストア](secret-stores/) を使えば、変数は不要です。AnsibleForms は、必要なときに HashiCorp Vault または CyberArk からシークレットを読み取ります。

```yaml
controller_credentials:
  - name: production-db
    credential_type: database
    db_type: mysql
    host: db.example.com
    port: 3306
    secret_store: vault
    secret_ref: secret/forms/production-db
```

その場合、ファイルには変数ではなくシークレットの場所を書きます。変更したシークレットは、ストアのキャッシュ時間（変更しなければ 60 秒）が過ぎると、再起動なしで使われます。変数がまだ必要なのはストア自体のログインだけで、これはアプリで入力することもできます。
