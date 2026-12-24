---
layout: default
title: "ユーザーとグループ"
nav_order: 3
has_children: true
has_toc: false
permalink: /users-and-groups.html
translated_from: d1f1559f8c0326e162e5cef1a611e26fff2ed5ba
---

# ユーザーとグループ
{: .no_toc }

ローカルのユーザーとグループ、その隣の LDAP とシングルサインオンのもの、そしてサインインのブロック
{: .fs-6 .fw-300 }

---

管理者向けです。ロールオプション `showSettings` を使い、 **設定 > アクセス > ユーザー** と **グループ** で、サインインできるユーザーを管理します。7.13.0 からは、 `showAccessSettings` [オプション](repositories/role-options.html) だけでも、自分より多くの権限を持たないアカウントとグループを管理できます。

組み込みの管理者、ログインの順序、ローカルアカウントのロールへの対応付けは [ローカルアカウント](authentication/local.html) にあります。

---

## リスト

**ユーザー** と **グループ** のリストには、ローカルのユーザーとグループと、その隣に LDAP とシングルサインオンのものが表示されます。LDAP、Entra ID、OIDC のユーザーやグループは、サインインした（またはサインインで確認された）時点、またはロールがそれを指定した時点で表示されます。 **ソース** 列は、それぞれの取得元を示します：ローカル、LDAP、Microsoft Entra ID、OIDC。7.3.0 からは、 **ユーザー** のリストに **最終サインイン** 列もあり、各ユーザーが最後にサインインした日時がわかります。

行をクリックすると、そのユーザーまたはグループのページが開きます。 **ユーザーを追加** と **グループを追加** でローカルのものを作成します。7.8.0 からは、ローカルのユーザーとグループを git リポジトリに保持することもできます。 [コードとしての設定](repositories/config-types.html#users-and-groups) を参照してください。

---

## このセクションの内容

各トピックはそれぞれのページで説明しています。

| ページ | 内容 |
|---|---|
| [ローカルユーザー](users-and-groups/local-user.html) | ユーザーの追加、そのページ、所属グループ |
| [ローカルグループ](users-and-groups/local-group.html) | グループの追加、そのユーザーとロール |
| [外部のユーザーとグループ](users-and-groups/external.html) | LDAP、Entra ID、OIDC のユーザーとグループ |
| [サインインのブロック](users-and-groups/blocking-a-sign-in.html) | 何も削除せずにユーザーを締め出す |
| [管理者権限を与えるアカウント](users-and-groups/admin-accounts.html) | 管理者だけが変更できるユーザーとグループ |
