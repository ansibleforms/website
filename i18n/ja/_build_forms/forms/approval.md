---
layout: default
title: 承認ポイント
parent: "フォームの種類"
nav_order: 8
translated_from: 068e14af25fe0725e85a756a167801c307ecf3ef
---

# 承認ポイント
{: .no_toc }

誰かが承認するまでジョブを一時停止する
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## しくみ

承認ポイントは、承認者が応答するまで、フォーム内のその位置でジョブを一時停止します。

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign approval_object = form_object.help | where: "name", "Approval point" | first %}

{{ approval_object.description | markdownify }}

---

## 自分のジョブを承認する

7.3.0 以降、ジョブを起動したユーザーは、承認のロールのいずれかを持っていてもそのジョブを承認できないため、2 人目の確認が必要になります。管理者は、自分のジョブも含めて常に承認できます。起動したユーザーは、自分のジョブを却下 (取り下げ) することはできます。起動したユーザーにも承認を許可する場合は、テスト用のフォームなどで `allowSelf: true` を設定します。

```yaml
approval:
  title: Approve the change
  message: Please approve this change
  roles:
    - approvers
  allowSelf: true
```

---

## 承認者と段階

7.12.0 から、承認は承認者を `roles`、ローカルの `groups` （`local/<group>`）、`users` （`<type>/<username>`。名前のみはローカル）のいずれかで指定します。 `stages` を使うと承認は順番に進みます。各段階には独自の承認者、 `required`、 `timeout`、 `onTimeout` と任意の `title` があります。ある段階が承認されると次の段階が始まり、どの段階でも却下されるとジョブは終了します。チームリーダー、次に DBA 3 人のうち 2 人の例です。

```yaml
approval:
  title: Production database change
  message: Please approve this change
  stages:
    - title: Team lead
      users:
        - ldap/maria
    - title: DBAs
      groups:
        - local/dbas
      required: 2
      timeout: 86400       # seconds, one day
      onTimeout: reject
```

ある段階を承認した人は後の段階を承認できないため、各段階には別の人が必要です。許可するには `allowSameApprover: true` を設定します。ジョブのページには段階が連なって表示され、進行中の段階の投票と、まだ判断していない人がわかります。 `stages` のない単一の承認を持つフォームは、これまでどおり 1 つの段階として動作します。

デザイナーでは、フォームの **ビジュアル** タブの **承認を求める** セクションで段階を編集します。 **段階を追加** で段階を追加し、各段階にタイトル、ロール、グループ、ユーザー、定足数、タイムアウトがあります。

---

## 委任

7.12.0 から、不在のユーザーは **プロフィール > 承認** から、一定期間自分の承認を別のユーザー、グループ、ロールに委任できます（[承認](../profile/approvals.html) を参照）。初日から最終日まで、委任先はそのユーザーを指定するすべての段階で代わりに承認または却下し、ジョブの投票にもそれが示されます: `approved by john, for ldap/maria`。

- グループやロールへの委任では、グループのメンバーやロールを持つ人なら誰でも投票でき、投票の時点で照合されます。
- その投票には経由したものが示されます: `approved by john (ldap/DBAs), for ldap/maria`。
- ユーザーは、本人が投票しても委任先が投票しても、段階の `required` で 1 回だけ数えられます。
- `allowSelf` が設定されていない限り、委任先はジョブを起動したユーザーの代わりに投票しません。
- 委任先は委任されたものをさらに委任できず、ブロックされたユーザーは委任することも委任先になることもできません。

---

## 属性

承認ポイントの属性:

<table>
  <thead>
    <tr>
      <th>属性</th>
      <th>説明</th>
    </tr>
  </thead>
  <tbody>
    {% for var in approval_object.items %}
    <tr>
      <td>
        <span id="approval_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / 必須</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / 一意</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">バージョン {{var.version}} で追加</span>{% endif %}
      </td>
      <td>
        <p>
          <strong>{{var.short}}</strong><br>
          {% if var.allowed != nil %}
          <span class="af-type">{{ var.allowed }}</span>
          {% endif %}
        </p>
        <p>
          {{ var.description | markdownify }}
        </p>
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## 例

承認ポイントの YAML での例です。

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}YAML での定義です。{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
