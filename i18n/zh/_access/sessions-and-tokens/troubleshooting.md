---
layout: default
title: "故障排查"
parent: "会话和令牌"
nav_order: 5
translated_from: b3ff6e7c36acadb3a2a20dbcb1d5de4a71d68f89
---

# 故障排查
{: .no_toc }

用户过早退出登录，以及脚本收到 401 响应
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：从用户或脚本看到的现象入手。

---

## 用户过早退出登录

| 何时发生 | 原因 | 要做的事 |
|---|---|---|
| 每次重启之后 | 未设置 `ACCESS_TOKEN_SECRET`，因此每次启动都会生成新的密钥 | [设置它](signing-key.html#setting-it) |
| 过了一夜或一个周末之后 | 浏览器的空闲时间超过了刷新令牌的有效时长 | 调高 [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) |
| 时不时发生，且有多个控制器节点 | 各节点的 `ACCESS_TOKEN_SECRET` 不相同 | 为所有节点设置相同的值 |
| 刚修改密码之后 | 新密码会结束所有会话，包括当前会话 | 无需处理：用新密码登录 |
| 每次登录后的几秒或几分钟内 | 过期时间没有写单位，被视为毫秒 | 请写 `30m` 或 `24h`，不要只写数字 |

---

## 脚本收到 401 响应

令牌未被接受。请依次检查：

1. **令牌已过期或已被结束。** 此时它不再出现在该用户的 **API 令牌** 选项卡上：请创建新的令牌。
2. **用户修改了密码，或被阻止。** 任何一种情况都会结束其所有 API 令牌。
3. **`ACCESS_TOKEN_SECRET` 已更改**，或者未设置且应用已重启。选项卡上可能仍会列出该令牌。
4. **请求头不正确。** 应为 `Authorization: Bearer <token>`，写在一行内。

---

## 创建令牌被拒绝

| 消息 | 原因 |
|---|---|
| `Your role does not allow API tokens` | 该用户的角色都没有授予 `allowApiTokens`，或其中一个角色将其设为 `false` |
| `Sign in again to make an API token: your last sign-in is too long ago` | SSO 用户在最近 10 分钟内没有在提供商处进行确认。仅退出登录再重新登录是不够的：请使用个人资料中的 **新令牌**，它会要求提供商重新进行登录 |
| `An API token cannot make another API token` | 请求是用 API 令牌或 [JWT 提供商](../authentication/jwt.html) 的令牌发送的，而不是用会话 |

---

## 响应为 429

登录失败次数过多，或来自同一地址的登录请求过多：该账户或地址会被暂时限制。这些限制在 [加固](../security/hardening.html) 中说明。
