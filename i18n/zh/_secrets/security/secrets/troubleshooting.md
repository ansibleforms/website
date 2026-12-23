---
layout: default
title: "故障排查"
parent: "加密密钥"
nav_order: 4
translated_from: 0884dd258a26616ebd85c82aa661328a3f40d89b
---

# 故障排查
{: .no_toc }

启动时的消息，以及应对方法
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：关于密钥的消息在服务器日志中；当 `AF_ROLE` 将服务器拆分时，则在 worker 的日志中。大多数消息以 `[SECURITY]` 开头。

---

## 消息

每条消息都会说明是否有任何更改：

| 消息 | 要做的事 |
|---|---|
| `ENCRYPTION_SECRET is not set. Stored passwords are encrypted with the default key` | 只是警告。[设置密钥](encryption-secret.html#setting-it)：存储的机密会用它重新加密 |
| `The stored secrets were encrypted with a key that is not ENCRYPTION_SECRET` | 服务器没有启动，也没有做任何更改。请将 `ENCRYPTION_SECRET_PREVIOUS` 设为旧密钥，或改回旧密钥 |
| `Could not re-encrypt the stored secrets with ENCRYPTION_SECRET, nothing was changed` | 消息的其余部分会说明原因。机密仍使用旧密钥 |
| `Re-encrypted 14 stored secrets from the default key with ENCRYPTION_SECRET` | 无需操作：已成功 |

---

## 密钥没有更改，但服务器拒绝启动

这说明到达服务器的值不是您以为的那个：

| 要检查的内容 | 原因 |
|---|---|
| 值两边的引号 | `docker run --env-file` 会将其作为密钥的一部分 |
| 值中的 `$` | Docker Compose 会替换它：请将值放在单引号中 |
| 末尾的换行符 | 用 `echo` 创建的 `Secret` 会包含换行符：请使用 `printf '%s'` |
| 另一个文件或 `Secret` | 新容器读取的不是之前的那个 |

更多信息参见 [来自环境的密钥](../../secrets-from-the-environment/troubleshooting.html)。

---

## 登录其他系统全部失败

当某个节点用另一个密钥读取机密时，LDAP、运行器和仓库会同时拒绝其密码：

- **仅在一个节点上**：它的 `ENCRYPTION_SECRET` 与其他节点不同。
- **恢复备份之后**：备份是用另一个密钥创建的，参见 [恢复备份](backups-and-loss.html#restoring-it)。
- **日志中出现 `Invalid key length`**：密钥中有带重音符号的字母，参见 [生成一个好的密钥](encryption-secret.html#making-a-good-one)。
