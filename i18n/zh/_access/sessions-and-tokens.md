---
layout: default
title: "会话和令牌"
nav_order: 5
has_children: true
has_toc: false
translated_from: e815e95741f4052e70cdafa49cff7993263e0863
---

# 会话和令牌
{: .no_toc }

登录和 API 令牌的有效时长，以及什么会让它们提前结束
{: .fs-6 .fw-300 }

---

面向管理员：设置用户保持登录的时长，并了解如何立即结束会话或令牌。

---

## 什么可以授予访问权限

调用 AnsibleForms 的一切都要出示令牌，令牌有三种：

| 令牌 | 谁使用它 | 有效时长 |
|---|---|---|
| **会话** | 登录后的浏览器 | 只要在使用就一直有效；默认在 `24h` 未使用后失效，参见 [浏览器会话](sessions-and-tokens/sessions.html) |
| **API 令牌** | 脚本、流水线或 AI 代理，以创建它的用户的身份 | 创建时选择的天数，默认最多 `90` 天，或永久有效，参见 [API 令牌](sessions-and-tokens/api-tokens.html) |
| **您的身份提供商的令牌** | 已经持有其用户令牌的集成，从 7.10.0 起 | 由提供商决定，参见 [JWT 身份验证](authentication/jwt.html) |

AnsibleForms 用同一个密钥签名前两种令牌，并保存一份由所有应用节点共享的已结束令牌列表。因此，会话或 API 令牌始终可以在过期之前结束。

---

## 本节内容

每个主题都有单独的页面：

| 页面 | 涵盖内容 |
|---|---|
| [浏览器会话](sessions-and-tokens/sessions.html) | 会话如何保持有效、持续多久，以及新角色何时对其生效 |
| [API 令牌](sessions-and-tokens/api-tokens.html) | 谁可以创建令牌、它的有效时长，以及它拥有谁的角色 |
| [提前结束](sessions-and-tokens/ending.html) | 让用户退出登录、撤销令牌，或一次结束所有会话 |
| [签名密钥](sessions-and-tokens/signing-key.html) | 所有令牌背后的密钥，用于一个或多个节点 |
| [故障排查](sessions-and-tokens/troubleshooting.html) | 用户过早退出登录，以及脚本收到 401 响应 |
