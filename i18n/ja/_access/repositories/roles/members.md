---
layout: default
title: "ロールを得るユーザー"
parent: "ロール"
nav_order: 1
translated_from: 016ef0f0bf7e4e7a406393b32271768fb1f377cb
---

# ロールを得るユーザー
{: .no_toc }

ローカルまたは外部のユーザーとグループをロールで指定する
{: .fs-6 .fw-300 }

---

管理者向けです。ロールがソースと名前でメンバーを見つける方法を説明します。

ロールはメンバーをソースと名前で指定し、ユーザーは自分または自分のグループを指定するすべてのロールを得ます。

| 接頭辞 | 指定するもの | 対応付け |
|---|---|---|
| `local/` | ローカルのユーザーまたはグループ | [ローカルアカウント](../../authentication/local.html#mapping-to-roles) |
| `ldap/` | LDAP のユーザー (ユーザー名) とグループ (CN)。どちらも大文字と小文字を区別 | [LDAP](../../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Microsoft Entra ID のユーザー (UPN) とグループ (オブジェクト ID を推奨、または表示名) | [Microsoft Entra ID](../../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | OIDC のユーザー (`preferred_username`) と、プロバイダーのグループクレームが返すグループ | [OpenID Connect](../../authentication/oidc.html#mapping-to-roles) |

7.3 より前の Entra ID の接頭辞 `azuread/` も `entraid/` と同じく使えますが、非推奨で 8.0 で削除されます。アプリは `entraid/` を書き込みます。 [JWT](../../authentication/jwt.html) のベアラートークンは OIDC のサインインとして照合されます。サインインがユーザーのグループを見つける方法は [ユーザーからロールへ](../../authentication/#from-user-to-roles) で説明しており、プロフィールの [アカウント](../../profile/account.html) と [権限](../../profile/permissions.html) のビューで、各ユーザーは自分が得たものを確認できます。
