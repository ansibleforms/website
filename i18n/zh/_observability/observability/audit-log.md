---
layout: default
title: "审计日志"
nav_order: 6
translated_from: b00f507feacd3aa363df714ea9be54676df1aa29
---

# 审计日志
{: .no_toc }

谁修改了什么，以及是否被允许
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 审计记录

**审计日志** 页面（在 **可观测性 > 日志** 下）记录谁修改了什么，这是日志文件难以回答的问题。它记录：

* 通过 API 进行的每一次修改（`POST`、`PUT`、`PATCH`、`DELETE`），包括被 401 或 403 拒绝的尝试
* 登录，包括尝试使用的用户名
* 应用自身的事件，例如每晚备份、删除的备份、清理的作业以及配置种子的应用

每个条目都包含时间、操作者（某个用户，或执行自身任务的应用本身）、客户端 IP 地址、操作、操作对象及其结果：`success`、`failure` 或 `denied`。页面可以按操作者、操作、结果以及（从 7.7.0 起）年、月或日进行筛选，**下载** 可将这些条目保存为 CSV 文件。拥有 `showSettings` 或 `showAuditLog` 角色选项的用户可以打开它。

IP 地址是 AnsibleForms 看到的地址，在代理之后运行时就是代理的地址。请将 [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) 设为代理的数量或地址，AnsibleForms就会改为记录代理在 `X-Forwarded-For` 中报告的客户端地址；参见 [反向代理](../production/reverse-proxy.html)。

---

## 保存在实例之外

要将审计记录保存在实例之外以供 SIEM 使用，请添加一台接收审计条目的 syslog 服务器（参见 [Syslog](../production/logs.html#syslog)）。每个条目在发生时即被发送，形式为一行 `audit {...}`，其中条目为 JSON，与服务器的级别无关。syslog 中的副本不会被[保留策略](../production/logs.html#retention)删除，也不会被数据库恢复所替换。
