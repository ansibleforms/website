---
layout: default
title: "トラブルシューティング"
parent: "暗号化キー"
nav_order: 4
translated_from: 0884dd258a26616ebd85c82aa661328a3f40d89b
---

# トラブルシューティング
{: .no_toc }

起動時のメッセージと対処方法
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者向けです。キーに関するメッセージはサーバーログにあります。 `AF_ROLE` でサーバーを分けている場合は、ワーカーのログです。ほとんどは `[SECURITY]` で始まります。

---

## メッセージ

各メッセージは、何かが変更されたかどうかを示します。

| メッセージ | やること |
|---|---|
| `ENCRYPTION_SECRET is not set. Stored passwords are encrypted with the default key` | 警告だけです。 [キーを設定してください](encryption-secret.html#setting-it) 。保存されたシークレットはそのキーで再暗号化されます |
| `The stored secrets were encrypted with a key that is not ENCRYPTION_SECRET` | サーバーは起動せず、何も変更されていません。 `ENCRYPTION_SECRET_PREVIOUS` に古いキーを設定するか、古いキーに戻します |
| `Could not re-encrypt the stored secrets with ENCRYPTION_SECRET, nothing was changed` | メッセージの残りの部分に理由が示されます。シークレットは古いキーのままです |
| `Re-encrypted 14 stored secrets from the default key with ENCRYPTION_SECRET` | 何もする必要はありません。成功しています |

---

## キーを変更していないのに、サーバーが起動を拒否する

この場合、サーバーに届いている値は、想定している値とは異なります。

| 確認すること | 理由 |
|---|---|
| 値を囲む引用符 | `docker run --env-file` では、引用符もキーの一部になります |
| 値の中の `$` | Docker Compose が置き換えます。値を単一引用符で囲みます |
| 末尾の改行 | `echo` で作成した `Secret` には改行が含まれます。 `printf '%s'` を使います |
| 別のファイルまたは `Secret` | 新しいコンテナーが、以前とは別のものを読み込んでいます |

詳しくは [環境からのシークレット](../../secrets-from-the-environment/troubleshooting.html) を参照してください。

---

## ほかのシステムへのサインインがすべて失敗する

ノードが別のキーでシークレットを読み取ると、LDAP、ランナー、リポジトリのすべてで一斉にパスワードが拒否されます。

- **1 つのノードだけの場合**: そのノードの `ENCRYPTION_SECRET` がほかのノードと同じではありません。
- **復元の後の場合**: バックアップが別のキーで作成されています。 [復元の方法](backups-and-loss.html#restoring-it) を参照してください。
- **ログに `Invalid key length` がある場合**: キーにアクセント付きの文字が含まれています。 [適切な値の作り方](encryption-secret.html#making-a-good-one) を参照してください。
