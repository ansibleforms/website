---
layout: default
title: "角色的存放位置"
parent: "角色"
nav_order: 6
translated_from: 0abccace306705b494d4c6b2f7c332dd6bd62731
---

# 角色的存放位置
{: .no_toc }

在 git 仓库中，或在本地文件夹中
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向将角色保存在文件中的管理员：文件放在哪里，以及如何检查它们。

---

## 仓库中的角色

角色是 `controller_roles:` 下的一个列表，从用途类型为 **角色** 的仓库中读取，最多一个仓库。

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

**角色** 用途类型位于仓库 **用途** 步骤的 **访问** 下（参见 [用途类型](../config-as-code.html#the-usage-types)）。仓库中任何在顶层给出 `controller_roles:` 的 YAML 文件（名称和文件夹任意）都包含角色：一个文件可以包含全部角色，也可以分散在多个文件中，按文件的顺序提供。角色按名称确定，因此只在一个文件中给出一次。

---

## 如何检查文件

每个角色单独检查：无效的角色被单独拒绝，在此期间提供它最后读取的版本，其他角色照常提供。引用了不存在的本地组或用户、运行器或密钥库的角色会原样提供，该名称会显示在仓库页面及其拉取输出中，因此拼写错误不会被忽视。`admin` 和 `default` 角色始终存在：拉取中不再给出的角色保留其最后的版本，否则 `admin` 包含 `local/admins`，`default` 只有应用的默认值。

---

## 不使用仓库时

没有用于角色的仓库时，角色从 7.11.0 起是本地文件夹 [`ROLES_PATH`](../../customization/paths.html#env_ROLES_PATH) 中的文件，格式相同，检查方式也相同，在 **角色** 页面上编辑。从 7.12.0 起，新安装会在该文件夹中自带一个 `roles.yaml`，其中包含 `admin` 和 `default` 角色。已弃用的 `config.yaml` 中的角色会在启动时移到该文件夹的 `roles.yaml` 中（参见 [角色、类别和常量的存放位置](../../customization/configuration.html#where-the-roles-categories-and-constants-are-kept)）。为某个仓库开启 **角色** 会把角色写入该仓库，等待其 **推送**（参见 [开启或关闭用途](../config-as-code.html#turning-a-usage-on-or-off)）。
