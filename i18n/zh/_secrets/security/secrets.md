---
layout: default
title: "加密密钥"
nav_order: 4
has_children: true
has_toc: false
translated_from: 46e0b6ec365155cbfb80583e0e825c6fc50ba93f
---

# 加密密钥
{: .no_toc }

两个主密钥、它们保护什么，以及如何更改它们
{: .fs-6 .fw-300 }

---

面向管理员：AnsibleForms 自身所需的密钥。它登录其他系统所用的密钥是[凭据](../credentials.html)，密钥如何传递给它们，参见 [来自环境的密钥](../secrets-from-the-environment.html)。

---

## 两个主密钥

两个主密钥保护其他一切，各有各的作用：

| 密钥 | 保护的内容 | 未设置时 | 如果更改 |
|---|---|---|---|
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | 存储在数据库中的密码和令牌 | 使用一个默认密钥，该密钥在源代码中是公开的 | 如果您同时提供旧密钥，存储的机密会被[重新加密](secrets/changing.html) |
| [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) | 会话和 API 令牌 | 每次启动时生成一个随机密钥，因此每次重启都会让所有人退出登录 | 所有会话和 API 令牌都会终止 |

请在实例保存真实数据之前设置这两个密钥：

1. 生成两个不同的随机值，每个密钥一个。
2. 将它们放在服务器的环境中，绝不要放在您会提交的文件中。
3. 在您的密钥管理器中保留两者的副本：AnsibleForms 从不显示它们，其备份也不包含它们。

只要缺少其中一个，每次启动都会记录一条 `[SECURITY]` 警告，并且 [监控](../production/monitoring.html) 的 **密钥** 检查显示为琥珀色。

---

## 本节内容

每个主题都有单独的页面：

| 页面 | 涵盖内容 |
|---|---|
| [数据加密密钥](secrets/encryption-secret.html) | 它加密什么、如何生成一个好的密钥，以及哪些服务器需要它 |
| [更改密钥](secrets/changing.html) | 首次设置或替换它，而不丢失存储的机密 |
| [备份与密钥丢失](secrets/backups-and-loss.html) | 在另一台主机上恢复，或在没有旧密钥的情况下重新开始 |
| [故障排查](secrets/troubleshooting.html) | 启动时的消息，以及应对方法 |
| [签名密钥](../sessions-and-tokens/signing-key.html) | `ACCESS_TOKEN_SECRET`，见“会话和令牌”部分 |
