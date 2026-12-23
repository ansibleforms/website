---
layout: default
title: "ロール"
nav_order: 4
has_children: true
has_toc: false
redirect_from:
  - /config/roles.html
translated_from: 2cdda9447ad48e93cfc1ee81813f99b13d4ea1e4
---

# ロール
{: .no_toc }

ユーザーに表示されるフォームと、アプリでできること
{: .fs-6 .fw-300 }

---

管理者向けです: ロールは、誰がサインインできるか、各ユーザーがどのフォームを見て実行できるか、アプリでほかに何ができるかを決めます。

---

## ロールの仕組み

ロールはユーザーとグループを指定し、指定された全員がロールの与えるものを得ます。フォームは、自身を実行できるロールを `roles` に並べます。

```yaml
controller_roles:
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators          # ロールを得るグループ
    options:
      allowJobRelaunch: true     # メンバーに許可すること
```

| 質問 | 答えのある場所 |
|---|---|
| ユーザーにはどのフォームが表示されますか? | ユーザーのロールのいずれかを並べているフォームです。 [フォーム](../forms/) を参照 |
| アプリでほかに何ができますか? | ロールの `options` で決まります： [ロールオプション](role-options.html) |
| ユーザーが複数のロールを持つ場合は? | そのすべてのロールのフォームが表示されます。いずれかのロールがオフにしたオプションはオフのままです： [複数のロールの組み合わせ](role-options.html#how-several-roles-combine) |
| どのロールにも指定されていないユーザーは? | サインインしたすべてのユーザーと同じく、 [`default` ロール](roles/admin-and-default.html#the-default-role) を持ちます |

---

## このセクションの内容

各トピックはそれぞれのページで説明しています。

| ページ | 内容 |
|---|---|
| [ロールを得るユーザー](roles/members.html) | ローカルまたは外部のユーザーとグループをロールで指定する |
| [admin ロールと default ロール](roles/admin-and-default.html) | 常に存在する二つのロール |
| [ロールのフィールド](roles/fields.html) | ロールに含められるすべてのもの |
| [ロールオプション](role-options.html) | ロールがメンバーに許可することと、複数のロールの組み合わせ方 |
| [アプリでのロールの編集](roles/editing.html) | ロールのページ、そのウィザード、ロールを変更できる人 |
| [ロールの保存場所](roles/files.html) | git リポジトリ、またはローカルフォルダー |
