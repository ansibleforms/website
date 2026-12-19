---
layout: default
title: 作业通知
nav_order: 3
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: 3d9a2cbe6c19b1cc023a11194db461216b4162ba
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

`channels` 中也可以写邮件通道。这样，发给 `recipients` 的邮件会通过该服务器而不是默认服务器发送，适合邮件必须经由特定中继发出的表单。

---

## 何时发送

两个列表决定何时发送，表单至少需要其中一个。

`onStatus` 在作业结束时触发：

- `success`、`failed` 或 `aborted`，作业的结果；
- `warning`，已结束但[需要关注](../jobs/statuses.html#a-job-that-needs-attention)的作业；
- `changed`（从 7.12.0 起），以成功、警告或失败结束并在某台主机上做了更改的作业；消息会写明它更改了哪些主机；
- `any`，每一种结束。

`onEvent` 在作业运行过程中发生某事时触发：

- `launch` 和 `relaunch`，在作业启动或重新启动时；
- `approve` 和 `reject`，在其审批被决定时，以及 `timeout`，在审批超时做出决定时；
- `delete`，在作业被删除时；
- `any`，以上每一种。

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

不存在的通道名称，或已关闭的聊天或 Webhook 通道，会被跳过，服务器日志会记录这一点。已关闭的邮件通道不会被跳过：邮件改由默认邮件通道发送，日志同样会记录。无法发送的消息会写入日志，从不导致作业失败。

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
        {% if var.required==true %}<span class="af-required"> / 必填</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / 唯一</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">在版本 {{var.version}} 中添加</span>{% endif %}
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
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }}（默认）</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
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

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}定义（YAML）：{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
