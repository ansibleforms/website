---
layout: default
title: "数据加密密钥"
parent: "加密密钥"
nav_order: 1
translated_from: 7b50556f4e7e5fe2339245933369396d4add8247
---

# 数据加密密钥
{: .no_toc }

它加密什么、如何生成一个好的密钥，以及哪些服务器需要它
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：[`ENCRYPTION_SECRET`](../../customization/security.html#env_ENCRYPTION_SECRET) 是存储在数据库中的所有机密的密钥。

---

## 它加密什么

每个存储的机密都用 AES-256 加密，并各有自己的随机初始值，因此两个相同的密码在数据库中看起来并不相同：

| 存储的机密 | 输入的位置 |
|---|---|
| 密码、令牌、客户端密钥和密钥的密码短语 | [凭据](../../credentials.html) |
| Slack 和 Teams 的 Webhook 地址 | [通知通道](../../notification-channels.html) |
| 模型的 API 密钥（未使用凭据提供时） | 配置种子或仓库中的[聊天助手](../../chat/)；应用则要求使用凭据 |
| 已暂停的 playbook 的 facts 和变量，直到其作业结束 | 无需输入：由[检查点](../../jobs/pausing.html)保存 |
| 已启动作业的密码字段，从 7.13.0 起 | 表单 |

[密钥更改](changing.html)时，作业的密码字段不会重新加密。此后，重新运行用旧密钥创建的作业会被拒绝，除非 [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) 仍保存着该密钥：请重新启动表单并输入密码。

以下内容不依赖于它：

- **本地用户的密码**以单向哈希保存，因此无论有没有密钥，任何人都无法还原它们。
- **会话和 API 令牌**用 [`ACCESS_TOKEN_SECRET`](../../sessions-and-tokens/signing-key.html) 签名。
- **[密钥库](../../secret-stores/)中的机密**保留在那里；数据库中只有存储本身的登录信息。

---

## 生成一个好的密钥

以下命令生成 32 个随机字符，这是该密钥能容纳的全部长度：

```bash
openssl rand -base64 24
```

| 规则 | 原因 |
|---|---|
| 32 个字符 | 只有前 32 个字符有效。较短的密钥会用源代码中公开的文本补足，因此比看起来更弱 |
| 普通字母、数字和符号，不带重音符号 | 如果其中有带重音符号的字母，则无法加密任何内容 |
| 不要与 `ACCESS_TOKEN_SECRET` 相同 | 这样其中一个泄露时，不会暴露另一个 |

---

## 设置密钥

在保存第一个凭据之前，请在服务器的环境中设置它：

| 服务器运行的位置 | 设置的位置 |
|---|---|
| Kubernetes | chart 的 values、自动生成的 `Secret` 或您自己的 Secret：参见 [Kubernetes](../../installation/kubernetes.html#3-set-the-credentials) |
| Docker 和 Podman | 应用的环境文件：参见 [Docker](../../installation/docker.html) |
| 原生安装 | `app.env`：参见 [原生安装](../../installation/native.html) |

设置页面拒绝编辑它，API 也从不返回它。

---

## 哪些服务器需要它

每台读取数据库的服务器都需要相同的值：

| 服务器 | 是否需要 |
|---|---|
| 每个控制器节点和 worker | 是，全部相同：参见 [扩展](../../production/scaling.html) |
| 套接字模式（`outbound` 或 `inbound`）的运行器 | 否 |
| 采用已弃用的数据库模式并自行注册的 [Node 运行器](../../rte/run.html) | 是，参见 [模式](../../rte/modes.html) |

不要将它提供给其他任何对象：有了该密钥和数据库的副本，任何人都能读取所有存储的机密。
