---
layout: default
title: "备份与密钥丢失"
parent: "加密密钥"
nav_order: 3
translated_from: 4c5560ee1fa13372ed6f357101c4e3fcb592e37f
---

# 备份与密钥丢失
{: .no_toc }

在另一台主机上恢复，或在没有旧密钥的情况下重新开始
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：备份包含加密后的机密，但从不包含解密它们所需的密钥。

---

## 备份需要什么

备份有意不包含 `ENCRYPTION_SECRET`、`ENCRYPTION_SECRET_PREVIOUS` 和 `ACCESS_TOKEN_SECRET`：这样，得到备份的人无法读取其中的机密。请为每个备份保留创建它时所用的密钥，并存放在另一个地方。参见 [备份](../../production/backups.html)。

---

## 恢复备份

需要设置什么取决于用于恢复的服务器的密钥：

| 服务器的密钥 | 要做的事 |
|---|---|
| 创建备份时所用的密钥 | 无需其他操作：直接恢复 |
| 另一个密钥，例如新主机，或此后更改过的密钥 | 恢复备份，将 `ENCRYPTION_SECRET_PREVIOUS` 设为备份的密钥并重启：恢复的机密会用服务器的密钥[重新加密](changing.html) |

在重启之前，任何使用存储的机密的功能都无法登录。

---

## 密钥丢失时

没有任何办法能找回存储的机密：AnsibleForms 不能，备份也不能。请先在可能存有副本的地方查找：

- 集群中的 `Secret`。Helm chart 生成的那个在 `helm uninstall` 之后仍会保留。
- 应用的环境文件，以及该主机的备份。
- 仍在运行或已停止的容器：`docker inspect <container>` 会显示其变量。

没有该密钥时，服务器会拒绝启动，因为它无法读取存储的内容。要放弃旧的机密并继续使用：

1. 停止服务器，并为数据库制作一份副本。
2. 设置新的 `ENCRYPTION_SECRET`，这次请保留一份副本。
3. 从数据库中删除旧密钥的标记：

   ```sql
   UPDATE AnsibleForms.settings SET encryption_check = NULL;
   ```

4. 启动服务器。存储的机密仍在，但无法读取。
5. 重新输入每个机密：凭据、Webhook 地址，以及聊天助手的 API 密钥（如果它不是凭据）。

{: .warning }
> 只有在密钥确实丢失时才这样做。如果以后找到了它，也只有第 1 步中的数据库副本还能用它读取。

本地用户照常登录。保存在 [配置种子](../../seed/) 中的机密会在启动时恢复，[仓库](../../repositories/config-as-code.html) 中的机密则在其下一次拉取时恢复。
