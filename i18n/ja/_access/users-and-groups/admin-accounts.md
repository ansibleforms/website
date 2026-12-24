---
layout: default
title: "管理者権限を与えるアカウント"
parent: "ユーザーとグループ"
nav_order: 5
translated_from: 039d1fab585d306325f61d6f7fa1457f82a0a9a4
---

# 管理者権限を与えるアカウント
{: .no_toc }

管理者だけが変更できるユーザーとグループ
{: .fs-6 .fw-300 }

---

admin ロールを持たないユーザーに `showSettings` 、または 7.13.0 からは `showAccessSettings` を与える管理者向けです。

[admin ロール](../repositories/roles/admin-and-default.html#the-admin-role) はローカルのグループとユーザーを指定するので、それが指定するアカウントとグループを変更できるのは管理者だけです。7.6.0 からは、 [`admin` オプション](../repositories/role-options.html) を持つほかのすべてのロールも同様です。以下の「admin ロール」は、それらすべてを指します。 `showSettings` を持ち admin ロールを持たないユーザーは、admin ロールが（直接、またはそのグループのいずれかを通じて）指定するローカルアカウントの変更、ブロック、グループの変更、パスワードの設定、API トークンの取り消し、削除ができません。admin ロールが指定するグループの作成、名前の変更、削除や、そこへのユーザーの追加もできません。admin ロールに対応付けられる LDAP や SSO のユーザーも同様です。そのブロック、セッションの終了、削除、API トークンの取り消しは管理者が行います。サーバーはそうしたリクエストに `403` を返します。

`showAccessSettings` を持ち `showSettings` を持たないユーザーは、さらに制限されます。管理者のものかどうかにかかわらず、変更できるのは自分より多くの権限を持たないアカウントとグループだけです。
