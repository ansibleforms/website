---
layout: default
title: "审批点"
parent: "表单文件"
nav_order: 6
translated_from: 1a92f5e0efea46e97b6e462891fde124b7f755de
---

# 审批点
{: .no_toc }

暂停作业，直到有人批准
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 工作原理

审批点会让作业在表单中它所在的位置暂停，直到审批人作出回应：

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign approval_object = form_object.help | where: "name", "Approval point" | first %}

{{ approval_object.description | markdownify }}

---

## 批准自己的作业

从 7.3.0 起，运行作业的用户不能批准该作业，即使拥有该审批的某个角色也不行，因此需要第二个人；管理员始终可以批准，包括自己的作业。如果运行者是审批人之一，仍然可以拒绝自己的作业，以便将其撤回。如果也允许运行者批准，请设置 `allowSelf: true` ，例如在测试表单中：

```yaml
approval:
  title: Approve the change
  message: Please approve this change
  roles:
    - approvers
  allowSelf: true
```

---

## 审批人和阶段

自 7.12.0 起，审批可通过 `roles`、`groups`（`<type>/<group>`）和 `users`（`<type>/<username>`）中的任意几种指定审批人。类型为 `local`、`ldap`、`entraid` 或 `oidc`，仅写名称表示本地。未指定任何审批人的审批等待管理员处理。使用 `stages` 时，审批按顺序进行：每个阶段有自己的审批人、`required`、`timeout` 和 `onTimeout`，还可以有自己的 `title`、`notifications` 和 `channels`。一个阶段获批后下一个阶段开始；任何阶段被拒绝都会结束作业。先由团队负责人审批，再由 3 名 DBA 中的 2 名审批：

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

审批过某个阶段的人不能审批后面的阶段，因此每个阶段都需要另一个人；设置 `allowSameApprover: true` 可允许这样做。管理员始终可以。作业页面以链的形式显示各阶段，以及当前阶段的投票和仍需决定的人。只有一个审批且没有 `stages` 的表单照旧工作，视为一个阶段。

在设计器中，表单 **可视化** 选项卡的 **需要审批** 部分用于编辑阶段：**添加阶段** 会添加一个阶段，每个阶段都有标题、角色、组、用户、法定人数和超时。

---

## 多个审批人

从 7.12.0 起， `required` 规定作业运行前必须有多少个不同的人批准，默认为 1。这里需要两名 DBA 同意：

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  required: 2
```

- 在此之前作业会一直等待，其输出会统计票数： `approved by alice, 1 of 2` 。
- 每人投一票。代理人的投票计入其所代表的人。
- 一次拒绝就会否决，无论之前有多少人批准。
- 管理员计为一个审批人。
- 如果 `required` 大于 `users` 的数量，且没有角色或组，保存表单时会被拒绝：它永远无法通过。

使用 `stages` 时，每个阶段都有自己的 `required` 。

---

## 时间限制

从 7.12.0 起， `timeout` 规定作业等待审批的秒数， `onTimeout` 规定超时后的处理： `reject` （默认）或 `approve` 。以下审批在一天后被拒绝：

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  timeout: 86400
  onTimeout: reject
```

- 没有 `timeout` 或其值为 `0` 时，作业会一直等待，直到有人作出决定，或者从 7.14.0 起，直到达到实例的时间上限（如果设置了的话）。
- 当 `required` 大于 1 时，无论届时有多少人已批准，都由 `onTimeout` 决定。
- 使用 `stages` 时，每个阶段都有自己的时间限制；因超时而获批的阶段会启动下一个阶段。
- 作业的输出会说明这一点： `expired after 86400 seconds` 或 `automatically approved after 86400 seconds` 。这不算投票。
- 带有 `onEvent: [timeout]` 的[通知](../notifications/jobs.html)会告知您。

从 7.14.0 起，管理员可以为每个自身没有 `timeout` 的审批设置以小时为单位的时间上限：[`APPROVAL_MAX_HOURS`](../customization/features.html#env_APPROVAL_MAX_HOURS)，位于 **设置 > 系统 > 作业** 的 **限制** 选项卡中。默认为 `0`，即不设上限。

- 等待达到该时长的作业会被拒绝，其输出会显示 `expired after 48 h (APPROVAL_MAX_HOURS)`。`timeout` 事件也会发送。
- 设置了 `timeout` 的审批保留自己的值，无论更短还是更长，并使用其 `onTimeout`。
- 使用 `stages` 时，每个没有 `timeout` 的阶段从自己的开始时间算起。
- 更改无需重启即可生效，也适用于已在等待的作业。

**结束过期的审批**[系统任务](../jobs/system-tasks.html)每分钟检查这两种情况。

---

## 谁投了票

从 7.12.0 起，每次投票都会保留：谁批准或拒绝、何时、代表谁，以及可选的备注。作业页面在**投票**下显示它们，作业被清理后它们仍会保留。参见[谁投了票](../profile/approvals/answering.html#who-voted)。

---

## 在工作流中

[工作流](../workflows/running.html#approvals)在其审批节点处请求审批，使用其表单 `approval` 中的审批人、阶段和通道。节点可以设置自己的法定人数和时间限制。

---

## 在 Slack、Teams、Telegram 中或通过邮件请求审批

审批会把请求发送到 `notifications` 中的邮件地址，以及 `channels` 中的[通知通道](../notification-channels.html)：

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

从 7.12.0 起，消息带有**批准**和**拒绝**。当通道使用 [Slack 应用](../notification-channels/slack.html#voting-from-slack)时，它们直接在 Slack 中投票；对于 Slack Webhook、Microsoft Teams、Telegram 和邮件，它们会在 AnsibleForms 中打开作业的审核。参见[审批请求](../notifications/approvals.html)。

---

## 委托

自 7.12.0 起，不在的用户可以在 **个人资料 > 审批** 中把自己的审批在一段时间内交给另一位用户、组或角色（参见 [审批](../profile/approvals.html)）。从第一天到最后一天，代理人在每个指定该用户的阶段代其批准或拒绝，作业的投票也会说明：`approved by john, for ldap/maria`。

- 委托给组或角色时，该组的任何成员或拥有该角色的任何人都可以投票，在投票时匹配。
- 其投票会注明是通过哪一个：`approved by john (ldap/DBAs), for ldap/maria`。
- 无论是本人还是代理人投票，一个用户在阶段的 `required` 中只计一次。
- 除非设置了 `allowSelf`，代理人从不代替发起作业的用户批准，但可以代其拒绝。
- 代理人不能把受托的审批再转交他人，被阻止的用户既不能委托也不能成为代理人。

---

## 属性

审批点的属性：

<table>
  <thead>
    <tr>
      <th>属性</th>
      <th>说明</th>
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

## 示例

审批点示例（YAML）：

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
