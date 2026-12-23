---
layout: default
title: "文件中的变量"
parent: "来自环境的密钥"
nav_order: 1
translated_from: 1e6724a21fa742f8e40a087fad8121d483bc0e70
---

# 文件中的变量
{: .no_toc }

在配置种子或 git 中，用变量代替密钥
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：`${VARIABLE}` 在文件中的作用，以及种子与仓库的规则有何不同。

---

## 书写变量

变量写作 `${NAME}`，名称中可以使用字母、数字和 `_`：

| 您所写的内容 | 结果 |
|---|---|
| `password: ${LDAP_BIND_PASSWORD}` | 变量的值就是密码 |
| `password: ${LDAP_BIND_PASSWORD:-changeme}` | 不是变量：没有默认值的写法 |
| `password: $LDAP_BIND_PASSWORD` | 不是变量：花括号是必需的 |

请选择能说明密钥用途的名称，并且不要与 [服务器的设置](../customization/) 同名。

---

## 种子与仓库

[配置种子](../seed/) 和 [git 仓库](../repositories/config-as-code.html) 的文件读取变量的规则略有不同：

|  | 配置种子 | Git 仓库 |
|---|---|---|
| 替换 `${VARIABLE}` 的位置 | 每个文本值中 | 仅在密钥字段中，例如 `password`、`client_key` 或 `api_key`；在其他位置保持原样 |
| 以明文书写的密钥 | 接受，因此请注意使用变量 | 拒绝，并在拉取输出中指出 |
| 未设置的变量 | 服务器拒绝启动，并指出该变量 | 该条目被拒绝，并在拉取输出中指出 |
| 服务器自身的变量（`DB_*`、`ACCESS_TOKEN_*`、`ENCRYPTION_*`、`ADMIN_*`、`METRICS_TOKEN`、`RTE_JOIN_TOKEN` …） | 可以读取 | 拒绝，因此 git 中的文件永远无法读取它们 |

仓库的规则更严格，因为能向其推送的人可能多于能更改服务器的人。

---

## 在应用中更改密钥

当 git 中的条目以变量形式提供密钥时，应用会拒绝在该对象的页面上输入新值，因为下一次拉取会将其撤销。请改为[更改变量](changing-a-secret.html)，或更改 git 中的条目。

如果 git 中的条目没有写某个密钥，则保留在应用中输入的值。
