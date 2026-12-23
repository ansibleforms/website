---
layout: default
title: "トラブルシューティング"
parent: "環境からのシークレット"
nav_order: 6
translated_from: 8020a36256fc9828ddf526c5c29a19e751d6b625
---

# トラブルシューティング
{: .no_toc }

変数がない、拒否される、または想定と異なる場合
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者向けです。シードのメッセージはサーバーログに、リポジトリのメッセージはそのプルの出力に表示されます。

---

## メッセージ

メッセージには変数名またはフィールド名が示されます。

| メッセージ | やること |
|---|---|
| `Seed file references undefined environment variables: LDAP_BIND_PASSWORD` | シードの場合：アプリが動作する場所で変数を設定し、もう一度起動します。空の値も設定済みとみなされます |
| `it references undefined environment variables: LDAP_BIND_PASSWORD` | リポジトリの項目でも同じです。設定して再起動し、もう一度プルします |
| `password must be an ${ENV} reference: a secret is never written plain in git` | 平文のシークレットを変数に置き換えます。git には履歴が残るので、そのシークレット自体も変更します |
| `it references DB_PASSWORD, the server's own` | 別の名前の変数を使います。リポジトリがサーバー自身の変数を読むことはありません |

---

## 変数は届いているか

次のコマンドで、値を表示せずに、変数がサーバーに届いているかを確認できます。

```bash
docker exec <container> sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
kubectl -n ansibleforms exec deployment/<name> -- sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
```

---

## 値は設定されているが、ログインに失敗する

届いた値が、入力した値と異なっている可能性があります。

| 設定した場所 | 確認すること |
|---|---|
| Compose の `env_file` | 値の中の `$` は置き換えられます。値を単一引用符で囲みます |
| `docker run --env-file` のファイル | 引用符は値の一部になります。付けないでください |
| ファイルまたは `base64` で作成した Kubernetes の `Secret` | 末尾の改行は値の一部になります。 `--from-literal` を使うか、 `echo` の代わりに `printf '%s'` を使います |
| すべての場所で、変更した後 | サーバーにはまだ古い値があります。 [再起動してください](changing-a-secret.html#restarting-the-server) |
