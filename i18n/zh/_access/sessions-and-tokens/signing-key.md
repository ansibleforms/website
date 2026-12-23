---
layout: default
title: "签名密钥"
parent: "会话和令牌"
nav_order: 4
translated_from: b3697637875334d93040c8ca44a03ca398ba8cc2
---

# 签名密钥
{: .no_toc }

所有令牌背后的密钥，用于一个或多个节点
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：`ACCESS_TOKEN_SECRET` 为每个会话和 API 令牌签名，因此任何拥有它的人都可以自行制作令牌。

---

## 设置密钥

在开始使用实例之前，将 [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) 设为一段较长的随机文本：

```bash
openssl rand -hex 32
```

它只能在环境中设置：设置页面既不显示也不更改它，备份也不包含它。请在您的密钥管理器中保留一份副本，与 [加密密钥](../security/secrets.html) 放在一起。

---

## 未设置时

此时 AnsibleForms 会在每次启动时生成一个随机密钥，并记录一条 `[SECURITY]` 警告：

- 每次重启都会让所有人退出登录。
- 每个 API 令牌都会在重启时失效，包括永不过期的令牌。
- 设置了 `AF_ROLE=controller` 的节点会拒绝启动。

---

## 多个节点

所有控制器节点都需要相同的 `ACCESS_TOKEN_SECRET`，这样一个节点发放的令牌才能被其他节点接受。已结束令牌的列表保存在数据库中：在一个节点上退出登录或撤销，对所有节点都有效。参见 [扩展](../production/scaling.html)。

---

## 更改密钥

1. 在每个应用节点上设置新值。
2. 重启这些节点。
3. 用户重新登录，API 令牌的所有者创建新的令牌。

这不会影响保存在数据库中的密码和凭据：它们由 `ENCRYPTION_SECRET` 保护。
