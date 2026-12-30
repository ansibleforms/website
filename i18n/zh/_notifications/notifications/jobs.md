---
layout: default
title: "作业通知"
nav_order: 2
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: 60a2ba709a6dae4ebbb91cbe3ecc7554ffde5c17
---

# 作业通知
{: .no_toc }

作业结束或发生某事时的邮件或聊天消息
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 用途

表单可以告诉人们其作业的进展。例如，夜间补丁表单可以在一切顺利时保持安静，而在某次运行失败时立即在运维团队的 Teams 频道中发帖并给他们发邮件。一切都在表单的 `notifications` 中设置，因此每个表单自己决定谁在何时得知。

```yaml
notifications:
  recipients:
    - ops@example.com
  channels:
    - ops-teams
  onStatus:
    - failed
```

---

## 谁会得知

`recipients` 是邮件地址：每个地址收到一封邮件。`channels` 是管理员在 **连接 > 通知** 下添加的[通知通道](../notification-channels.html)的名称：Slack、Microsoft Teams、Telegram 或 Webhook，每个都会收到一条简短的消息，写明表单、作业和发生的事，并带有指向作业的链接。表单需要两者之一，或两者都有。

`channels` 中也可以写邮件通道。这样，发给 `recipients` 的邮件会通过该服务器而不是默认服务器发送，适合邮件必须经由特定中继发出的表单。没有 `recipients` 时，邮件通道不发送任何内容。

关于已结束作业的邮件包含作业的输出；聊天通道和 Webhook 只收到简短消息。

---

## 何时发送

两个列表决定何时发送：`onStatus` 针对作业如何结束，`onEvent` 针对作业过程中发生的事情。没有 `onStatus` 时，每次结束都会发送，与 `any` 相同，即使表单设置了 `onEvent` 也是如此；空列表 `onStatus: []` 则都不发送。

`onStatus` 在作业结束时触发：

- `success`、`failed` 或 `aborted`，作业的结果；
- `warning`，已结束但[需要关注](../jobs/statuses.html#a-job-that-needs-attention)的作业；
- `changed`（从 7.12.0 起），以成功、警告或失败结束并在某台主机上做了更改的作业；消息会写明它更改了哪些主机；
- `abandoned`（从 7.14.0 起），AnsibleForms 丢失的作业，因为其运行器或跟踪它的节点已消失；
- `any`，以上每一种结束。

被拒绝的作业在这里不算结束，而是下面的事件 `reject`；如果其审批超时，则为 `timeout`。7.13 及之前，`abandoned` 作业不发送任何内容。

从 7.14.0 起，`any` 或没有 `onStatus` 时包括[已放弃的作业](../jobs/cleanup.html#abandoned-jobs)，而 `failed` 不包括。其消息只发送一次，在作业被放弃 10 分钟或更久之后，且仅当它仍处于已放弃状态时：如果作业在此期间被重新跟踪并结束，则改为发送其真实的结果。

`onEvent` 在作业运行过程中发生某事时触发：

- `launch` 和 `relaunch`，在作业启动或重新启动时；
- `approve` 和 `reject`，在其审批被决定时，以及 `timeout`，在审批超时做出决定时，或从 7.14.0 起由实例的时间上限（`APPROVAL_MAX_HOURS`）做出决定时；
- `delete`，在作业被删除时；
- `any`，以上每一种。

分多个[阶段](../forms/approval.html#approvers-and-stages)的审批只发送一次 `approve`，即在最后一个阶段获得批准时。多步骤表单的步骤可以有自己的 `notifications`：它们会发送该步骤的 `launch` 及其结束方式，而其审批的事件则遵循表单的 `notifications`。

想要得知其审批的每个决定以及失败情况的表单，可以将两者结合：

```yaml
notifications:
  channels:
    - ops-teams
  onStatus:
    - failed
  onEvent:
    - approve
    - reject
```

---

## 消息无法发送时

不存在的通道名称，或已关闭的聊天或 Webhook 通道，会被跳过，服务器日志会记录这一点。已关闭的邮件通道不会被跳过：邮件改由默认邮件通道发送，日志同样会记录。**公共根 URL**（**系统 > 常规** 的 **服务器** 选项卡）为空时，不会发出任何邮件。无法发送的消息会写入日志，从不导致作业失败。

邮件由 HTML 模板构建，您可以用自己的模板替换它们：见[邮件模板](#mail-templates)。

---

## 邮件模板

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign notifications_object = form_object.help | where: "name", "Notifications" | first %}

{{ notifications_object.description | markdownify }}

---

## 属性

`notifications` 对象的属性：

<table>
  <thead>
    <tr>
      <th>属性</th>
      <th>说明</th>
    </tr>
  </thead>
  <tbody>
    {% for var in notifications_object.items %}
    <tr>
      <td>
        <span id="{{notifications_object.name}}_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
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
        {% if var.choices.size > 0 %}
        <div>
          <strong>选项：</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description | normalize_whitespace | escape_once }}" class="af-default-choice">{{ c.name }}（默认）</span>
              {% else %}
              <span title="{{ c.description | normalize_whitespace | escape_once }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}               
        <div>
          <strong>默认值：</strong><br>
          <span>{{ var.default }}</span>
        </div>   
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## 示例

通知示例（YAML）：

{% for example in notifications_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
