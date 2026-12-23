---
layout: default
title: "更改密钥"
parent: "加密密钥"
nav_order: 2
translated_from: a7cd3875c1107a49754255c8ee082f2be4f34eb9
---

# 更改密钥
{: .no_toc }

首次设置或替换它，而不丢失存储的机密
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：从 7.3.0 起，新的 `ENCRYPTION_SECRET` 会在下次启动时重新加密所有存储的机密。在更早的版本中，必须重新输入每个机密。

---

## 工作原理

worker 在启动时执行此操作，先于其他任何写入机密的操作：

1. 它找出存储的机密是用哪个密钥加密的：新密钥、旧密钥，还是公开的默认密钥。
2. 它用该密钥解密每个机密，再用新密钥加密。
3. 它一次性保存全部机密：如有任何失败，则不做任何更改，服务器也不会启动。

没有 `AF_ROLE` 的实例就是它自己的 worker，因此重启它就足够了。

---

## 需要设置什么

这取决于到目前为止使用的密钥：

| 到目前为止 | 需要设置的内容 |
|---|---|
| 没有 `ENCRYPTION_SECRET`，即使用公开的默认密钥 | 只需将 `ENCRYPTION_SECRET` 设为新密钥 |
| 您自己的密钥 | 在一次启动中，将 `ENCRYPTION_SECRET` 设为新密钥，并将 [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) 设为旧密钥 |

---

## 分步操作

适用于只有一台服务器且手头有旧密钥的情况：

1. 创建一个[备份](../../production/backups.html)，并在您的密钥管理器中保留旧密钥：该备份只能用旧密钥读取。
2. 让已暂停的 playbook 运行完毕。它们保存的内容不会重新加密，因此使用新密钥重启后，它们无法继续。
3. 按上文设置变量，例如：

   ```bash
   ENCRYPTION_SECRET=<the new key>
   ENCRYPTION_SECRET_PREVIOUS=<the old key>
   ```

4. 重启服务器，并在其日志中查找这一行：

   ```
   [SECURITY] Re-encrypted 14 stored secrets from ENCRYPTION_SECRET_PREVIOUS with ENCRYPTION_SECRET
   ```

5. 删除 `ENCRYPTION_SECRET_PREVIOUS`，然后再重启一次。
6. 在您的密钥管理器中保存新密钥。

---

## 有多个节点时

使用旧密钥的控制器节点无法读取用新密钥加密的机密，而且它在保存凭据时会用旧密钥写入。因此请同时更改所有节点：

1. 停止控制器节点和 worker。
2. 在所有节点上设置新的 `ENCRYPTION_SECRET`，并在 worker 上设置 `ENCRYPTION_SECRET_PREVIOUS`。
3. 启动 worker，并等待其日志中出现该行。
4. 启动控制器节点。
5. 将新密钥提供给每个自行注册的数据库模式 [Node 运行器](../../rte/run.html)。套接字模式的运行器无需任何操作。

---

## 如果密钥泄露

新密钥只保护此后存储的内容，不保护已被复制的内容。如果有人可能同时得到了旧密钥和数据库或备份，请在密码和令牌所属的系统中也更换它们本身。
