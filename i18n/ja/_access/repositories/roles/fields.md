---
layout: default
title: "ロールのフィールド"
parent: "ロール"
nav_order: 3
translated_from: 82c0140d333e5426a2644fe15d6fb04abe87c11a
---

# ロールのフィールド
{: .no_toc }

ロールに含められるすべてのもの
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

ロールを手書きする管理者、またはロールで何を制限できるかを知りたい管理者向けです。

---

## フィールド

`controller_roles:` の各項目には次のフィールドがあります。 `default` ロールを除き、ロールは少なくとも 1 つのグループか 1 人のユーザーを指定します。

| フィールド | 内容 |
|---|---|
| `name` | ロールの名前。ロールの中で一意で、フォームは `roles` にこれを並べます |
| `description` | ロールの目的。ロールの一覧に表示されます |
| `groups` | メンバーがロールを得るグループ。それぞれ接頭辞付き: `local/operators`、 `ldap/Domain Admins` |
| `users` | ロールを得るユーザー。それぞれ接頭辞付き: `local/jane`、 `ldap/jdoe`、 `entraid/jane@example.com` |
| `options` | ロールのユーザーにできること。 [ロールオプション](../role-options.html) を参照 |
| `credentials` | ロールのユーザーが使える認証情報。名前全体に一致する正規表現で指定 (7.0.0 から) |
| `secretStores` | ロールのユーザーがインラインで読めるシークレットストア。名前で指定 (7.0.0 から) |
| `runners` | ロールのジョブを実行できるランナー。名前で指定 (7.0.0 から) |

`default` ロールに指定できるのは `name`、 `description`、 `options` だけで、 `admin` オプションは使えません。グループ、ユーザー、制限を含めると拒否されます。

---

## 認証情報、シークレットストア、ランナーの制限

どのロールにも `credentials` がないユーザーは、すべての認証情報を使えます。ロールのいずれかがそれを指定すると、指定しているロールのどれかが許すものを使えます。 `admin` ロールが制限されることはありません。 `__self__` は AnsibleForms 自身のデータベースです。ロールが許さない認証情報を必要とする起動は、ジョブが作られる前に拒否されます。ロールに `credentials` があって `secretStores` がない場合、インラインで読むシークレットも、 `vault:secret/myapp/.*` のように、参照全体が `credentials` に一致する必要があります。 `secretStores` と `runners` も同じようにロール間で組み合わされます: `runners` はフォームの `runner` を、それがない場合は既定のランナーを制限します。
