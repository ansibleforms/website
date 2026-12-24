---
layout: default
title: "管理委托"
parent: "审批"
nav_order: 3
translated_from: 0e7e776d5522db6be72a855a9b4ad8e997202376
---

# 管理委托
{: .no_toc }

谁可以委托，以及所有用户的委托
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：角色选项、设置中的列表，以及保存在文件中的委托。

---

## 谁可以委托

每位用户都可以，除非其某个角色关闭了 `allowApprovalDelegation` 角色选项（参见 [角色选项](../../repositories/role-options.html)）。这时视图会说明原因，并且不提供 **新建委托**。

---

## 在设置中查看所有委托

**设置 > 访问 > 委托** 为拥有 `showSettings` 或（从 7.13.0 起）`showAccessSettings` 角色选项的用户列出所有用户的委托，每个代理人前带有用户、组或角色的图标。**添加委托** 和 **编辑** 会打开同一个对话框，并多出 **用户** 字段。委托也可以来自具有 **委托** 用途类型的仓库，写在 `controller_approval_delegations:` 列表中（参见 [配置即代码](../../repositories/config-types.html#approval-delegations)），或来自配置种子的 `approval_delegations:` 部分：

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays

  - user: ldap/tom
    delegate_type: group
    delegate_to: ldap/DBAs
    start: 2027-02-01
    end: 2027-02-14
```

`delegate_type` 取值为 `user`、`group` 或 `role`，省略时为 `user`，表示 `delegate_to` 指的是什么。每个条目按其用户和第一天来识别。
