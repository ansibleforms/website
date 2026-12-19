---
layout: default
title: 审批点
parent: "表单类型"
nav_order: 8
translated_from: 068e14af25fe0725e85a756a167801c307ecf3ef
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

从 7.3.0 起，运行作业的用户不能批准该作业，即使拥有该审批的某个角色也不行，因此需要第二个人；管理员始终可以批准，包括自己的作业。运行者仍然可以拒绝（撤回）自己的作业。如果也允许运行者批准，请设置 `allowSelf: true` ，例如在测试表单中：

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

自 7.12.0 起，审批可通过 `roles`、本地 `groups`（`local/<group>`）和 `users`（`<type>/<username>`，仅名称表示本地用户）中的任意一种指定审批人。使用 `stages` 时，审批按顺序进行：每个阶段有自己的审批人、`required`、`timeout` 和 `onTimeout`，以及可选的 `title`。一个阶段获批后下一个阶段开始；任何阶段被拒绝都会结束作业。先由团队负责人审批，再由 3 名 DBA 中的 2 名审批：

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

审批过某个阶段的人不能审批后面的阶段，因此每个阶段都需要另一个人；设置 `allowSameApprover: true` 可允许这样做。作业页面以链的形式显示各阶段，以及当前阶段的投票和仍需决定的人。只有一个审批且没有 `stages` 的表单照旧工作，视为一个阶段。

在设计器中，表单 **可视化** 选项卡的 **需要审批** 部分用于编辑阶段：**添加阶段** 会添加一个阶段，每个阶段都有标题、角色、组、用户、法定人数和超时。

---

## 委托

自 7.12.0 起，不在的用户可以在 **个人资料 > 审批** 中把自己的审批在一段时间内交给另一位用户、组或角色（参见 [审批](../profile/approvals.html)）。从第一天到最后一天，受托人在每个指定该用户的阶段代其批准或拒绝，作业的投票也会说明：`approved by john, for ldap/maria`。

- 委托给组或角色时，该组的任何成员或拥有该角色的任何人都可以投票，在投票时匹配。
- 其投票会注明是通过哪一个：`approved by john (ldap/DBAs), for ldap/maria`。
- 无论是本人还是受托人投票，一个用户在阶段的 `required` 中只计一次。
- 除非设置了 `allowSelf`，受托人从不代替发起作业的用户投票。
- 受托人不能把受托的审批再转交他人，被封禁的用户既不能委托也不能成为受托人。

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

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}定义（YAML）：{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
