---
layout: default
title: "暗号化キー"
nav_order: 4
has_children: true
has_toc: false
translated_from: 46e0b6ec365155cbfb80583e0e825c6fc50ba93f
---

# 暗号化キー
{: .no_toc }

二つのマスターシークレット、それが保護するもの、その変更方法
{: .fs-6 .fw-300 }

---

管理者向けです。AnsibleForms 自身が必要とするキーについて説明します。ほかのシステムへのサインインに使うシークレットは [認証情報](../credentials.html) で、認証情報にシークレットを渡す方法は [環境からのシークレット](../secrets-from-the-environment.html) で説明しています。

---

## 二つのマスターシークレット

二つのシークレットがほかのすべてを保護し、それぞれに役割があります。

| シークレット | 保護するもの | 設定されていない場合 | 変更した場合 |
|---|---|---|---|
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | データベースに保存されたパスワードとトークン | ソースコードで公開されている既定のキーが使われます | 古いキーも指定すれば、保存されたシークレットは [再暗号化](secrets/changing.html) されます |
| [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) | セッションと API トークン | 起動のたびにランダムなキーが生成されるため、再起動のたびに全員がサインアウトされます | すべてのセッションと API トークンが終了します |

インスタンスに実際のデータが入る前に、両方を設定してください。

1. それぞれに一つずつ、異なるランダムな値を二つ作成します。
2. それらをサーバーの環境に設定します。コミットするファイルには決して書かないでください。
3. 両方の控えをシークレット管理ツールに保管します。AnsibleForms がそれらを表示することはなく、バックアップにも含めません。

どちらかがない間は、起動のたびに `[SECURITY]` の警告がログに記録され、 [ステータス](../observability/status.html) の **シークレット** のチェックが黄色になります。

---

## このセクションの内容

各トピックはそれぞれのページで説明しています。

| ページ | 内容 |
|---|---|
| [暗号化シークレット](secrets/encryption-secret.html) | 暗号化する対象、適切な値の作り方、必要とするサーバー |
| [変更方法](secrets/changing.html) | 保存されたシークレットを失わずに、初めて設定する、または置き換える方法 |
| [バックアップとキーの紛失](secrets/backups-and-loss.html) | 別のホストへの復元、または古いキーなしでのやり直し |
| [トラブルシューティング](secrets/troubleshooting.html) | 起動時のメッセージと対処方法 |
| [署名鍵](../sessions-and-tokens/signing-key.html) | `ACCESS_TOKEN_SECRET` 。「セッションとトークン」のセクションにあります |
