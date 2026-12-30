---
layout: default
title: "承認ポイント"
parent: "フォームファイル"
nav_order: 6
translated_from: 1a92f5e0efea46e97b6e462891fde124b7f755de
---

# 承認ポイント
{: .no_toc }

誰かが承認するまでジョブを一時停止する
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 仕組み

承認ポイントは、承認者が応答するまで、フォーム内のその位置でジョブを一時停止します。

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign approval_object = form_object.help | where: "name", "Approval point" | first %}

{{ approval_object.description | markdownify }}

---

## 自分のジョブを承認する

7.3.0 以降、ジョブを起動したユーザーは、承認のロールのいずれかを持っていてもそのジョブを承認できないため、2 人目の確認が必要になります。管理者は、自分のジョブも含めて常に承認できます。起動したユーザーが承認者の 1 人である場合は、自分のジョブを却下して取り下げることはできます。起動したユーザーにも承認を許可する場合は、テスト用のフォームなどで `allowSelf: true` を設定します。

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

7.12.0 から、承認は承認者を `roles`、 `groups` （ `<type>/<group>` ）、 `users` （ `<type>/<username>` ）のいずれかで指定します。種類は `local`、 `ldap`、 `entraid`、 `oidc` のいずれかで、名前のみの場合はローカルです。誰も指定しない承認は管理者を待ちます。 `stages` を使うと承認は順番に進みます。各段階には独自の承認者、 `required`、 `timeout`、 `onTimeout` があり、任意で独自の `title`、 `notifications`、 `channels` も持てます。ある段階が承認されると次の段階が始まり、どの段階でも却下されるとジョブは終了します。チームリーダー、次に DBA 3 人のうち 2 人の例です。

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

ある段階を承認した人は後の段階を承認できないため、各段階には別の人が必要です。許可するには `allowSameApprover: true` を設定します。管理者は常に承認できます。ジョブのページには段階が連なって表示され、進行中の段階の投票と、まだ判断していない人がわかります。 `stages` のない単一の承認を持つフォームは、これまでどおり 1 つの段階として動作します。

デザイナーでは、フォームの **ビジュアル** タブの **承認を求める** セクションで段階を編集します。 **段階を追加** で段階を追加し、各段階にタイトル、ロール、グループ、ユーザー、定足数、タイムアウトがあります。

---

## 複数の承認者

7.12.0 からは、ジョブの実行前に何人の異なる人が承認する必要があるかを `required` で指定します。既定は 1 です。次の例では、DBA のうち 2 人の承認が必要です。

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  required: 2
```

- それまでジョブは待機を続け、出力には投票の数が `approved by alice, 1 of 2` のように表示されます。
- 投票は 1 人 1 回です。委任先の投票は、委任した本人の投票として数えられます。
- それまでに何人が承認していても、1 人が却下すれば却下されます。
- 管理者は承認者 1 人として数えられます。
- ロールもグループも指定せず、 `required` が `users` の人数を超えている場合、決して承認されないため、フォームの保存時に拒否されます。

`stages` を使う場合は、段階ごとに独自の `required` があります。

---

## 制限時間

7.12.0 からは、ジョブが承認を待つ秒数を `timeout` で、時間切れになったときの動作を `onTimeout` で指定します。値は `reject` （既定）または `approve` です。次の例では 1 日後に却下されます。

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  timeout: 86400
  onTimeout: reject
```

- `timeout` がないか `0` の場合、ジョブは誰かが判断するまで待ちます。7.14.0 からは、インスタンスに制限時間があれば、その時間までです。
- `required` が 1 より大きい場合も、その時点で何人が承認していても `onTimeout` で決まります。
- `stages` を使う場合は、段階ごとに独自の設定があります。時間切れによって承認された段階の後は、次の段階が始まります。
- ジョブの出力には `expired after 86400 seconds` または `automatically approved after 86400 seconds` と表示されます。これは投票ではありません。
- `onEvent: [timeout]` を設定した [通知](../notifications/jobs.html) で知らせを受け取れます。

7.14.0 からは、独自の `timeout` を持たないすべての承認に対して、管理者が時間単位の制限時間を設定できます。 **設定 > システム > ジョブ** の **制限** タブにある [`APPROVAL_MAX_HOURS`](../customization/features.html#env_APPROVAL_MAX_HOURS) です。既定は `0` で、制限はありません。

- それだけ待ったジョブは却下され、出力に `expired after 48 h (APPROVAL_MAX_HOURS)` と表示されます。 `timeout` イベントも送られます。
- `timeout` を持つ承認は、短くても長くてもその値と `onTimeout` を使います。
- `stages` を使う場合、 `timeout` のない各段階は、その段階の開始から数えます。
- 変更は再起動なしで反映され、すでに待機しているジョブにも適用されます。

**期限切れの承認を終了** の [システム処理](../jobs/system-tasks.html) が、両方を 1 分ごとに確認します。

---

## 投票した人

7.12.0 からは、誰が、いつ、誰のために承認または却下したかと、任意のコメントを含め、すべての投票が保存されます。ジョブのページの **投票** に表示され、ジョブがクリーンアップされた後も残ります。 [投票した人](../profile/approvals/answering.html#who-voted) を参照してください。

---

## ワークフローでの承認

[ワークフロー](../workflows/running.html#approvals) は、承認ノードで承認を求めます。承認者、段階、チャネルは、そのフォームの `approval` のものを使います。ノードごとに独自の定足数と制限時間を設定できます。

---

## Slack、Teams、Telegram、メールでの承認依頼

承認の依頼は、 `notifications` のメールアドレスと、 `channels` の [通知チャネル](../notification-channels.html) に送られます。

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  notifications:
    - dba-team@example.com
  channels:
    - dba-slack
    - dba-teams
```

7.12.0 からは、メッセージに **承認** と **却下** が付きます。チャネルが [Slack アプリ](../notification-channels/slack.html#voting-from-slack) を使う場合は Slack 上でそのまま投票でき、Slack の Webhook、Microsoft Teams、Telegram、メールからは AnsibleForms のジョブの確認画面が開きます。 [承認依頼](../notifications/approvals.html) を参照してください。

---

## 委任

7.12.0 から、不在のユーザーは **プロフィール > 承認** から、一定期間自分の承認を別のユーザー、グループ、ロールに委任できます（[承認](../profile/approvals.html) を参照）。初日から最終日まで、委任先はそのユーザーを指定するすべての段階で代わりに承認または却下し、ジョブの投票にもそれが示されます: `approved by john, for ldap/maria`。

- グループやロールへの委任では、グループのメンバーやロールを持つ人なら誰でも投票でき、投票の時点で照合されます。
- その投票には経由したものが示されます: `approved by john (ldap/DBAs), for ldap/maria`。
- ユーザーは、本人が投票しても委任先が投票しても、段階の `required` で 1 回だけ数えられます。
- `allowSelf` が設定されていない限り、委任先はジョブを起動したユーザーの代わりに承認しません。ただし、代わりに却下することはできます。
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
        {% if var.required==true %}<span class="af-required"> / required</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / unique</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">added in version {{var.version}}</span>{% endif %}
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

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
