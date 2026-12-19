---
layout: default
title: 审批
parent: 个人资料
nav_order: 6
translated_from: 6f23763aa676f77549aa2eff602909b856ad7196
---

# 审批
{: .no_toc }

在您不在时把审批交给另一位用户
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 委托的作用

自 7.12.0 起，委托可在一段时间内（例如休假期间）把您的审批交给另一位用户。

从第一天到最后一天（含两端，按应用的时区，见 **设置 > 外观 > 默认值**），您的受托人在每个指定您的审批阶段代您批准或拒绝：无论是通过您的某个角色、某个组还是您的用户。作业的投票会说明谁代谁投票，`approved by john, for ldap/maria`，无论谁投票，您在阶段的法定人数中只计一次。参见审批页面上的 [委托](../forms/approval.html#delegation)。

- 除非审批设置了 `allowSelf`，受托人从不在您自己发起的作业上代您投票。
- 受托人不能把您委托的审批再转交他人，只要你们中有一人被封禁，委托就不起作用。
- 您的组是您最近一次登录时的组：从未登录过的目录用户还没有组。

---

## 您的委托

**个人资料 > 审批** 列出您的委托，包括用户、第一天和最后一天以及备注。标题行上的 **新建委托** 会打开一个对话框：

| 字段 | 填写内容 |
|---|---|
| **委托给** | 用户，写成 `<type>/<username>`：`ldap/john`、`entraid/anna`，本地用户可只写名称 |
| **开始**、**结束** | 第一天和最后一天 |
| **备注** | 可选，例如原因 |

委托给自己、在开始之前结束、或与您的另一个委托重叠的委托会被拒绝。行菜单中的 **删除委托** 会结束一个委托。保存在仓库中的委托会显示一把锁，需要在其文件中修改。

下方的 **委托给我的** 以只读方式列出他人委托给您的审批。

---

## 谁可以委托

每位用户都可以，除非其某个角色关闭了 `allowApprovalDelegation` 角色选项（参见 [角色选项](../repositories/roles.html#role-options)）。这时视图会说明原因，并且不提供 **新建委托**。

---

## 在设置中查看所有委托

**设置 > 访问 > 委托** 为管理员列出所有用户的委托。**新建** 和 **编辑** 会打开同一个对话框，并多出 **用户** 字段。委托也可以来自具有 **委托** 用途类型的仓库，写在 `controller_approval_delegations:` 列表中（参见 [git 中的配置](../repositories/config-as-code.html#approval-delegations)），或来自 config seed 的 `approval_delegations:` 部分：

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays
```

每个条目由其用户和第一天确定。
