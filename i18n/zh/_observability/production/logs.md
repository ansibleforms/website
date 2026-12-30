---
layout: default
title: "服务器日志"
nav_order: 10
translated_from: 5a21053e013038afa1d7b7b60663d9c86a2ee0c2
---

# 服务器日志
{: .no_toc }

日志文件、syslog，以及作业和审计条目的保留时长
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 日志文件

AnsibleForms 向 [`LOG_PATH`](../customization/logging.html#env_LOG_PATH) （`%PERSISTENT_FOLDER%/logs`）写入两个按天轮转的日志，压缩较早的日志，并保留 [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS) 天（自 7.6.0 起默认 90 天，之前为 30 天；`0` 表示保留所有文件；在设置页面上的修改会立即生效）：

* `ansibleforms.<date>.log`：[`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL) 及以上级别的所有内容
* `ansibleforms.errors.<date>.log`：仅错误

控制台（用 `docker logs` 或 `kubectl logs` 读取）从 7.14.0 起也遵循 `LOG_LEVEL`；7.13 及之前它有自己的级别 `LOG_CONSOLE_LEVEL`。默认值 `notice` 适合生产环境；只在排查问题时使用 `info` 或 `debug`，并保持 [`ENABLE_DB_QUERY_LOGGING`](../customization/features.html#env_ENABLE_DB_QUERY_LOGGING) 关闭。级别可以在设置页面上修改，无需重启。

从 7.14.0 起，仍然有效但将在以后的版本中移除的内容，例如旧的设置或变量，会以自己的级别 `deprecated` 记录，而不是 `warning`。每个会保留警告的 `LOG_LEVEL` 也会保留它。AnsibleForms 不再读取的变量，例如 `LOG_CONSOLE_LEVEL`，只要仍然设置，就会在启动时写入日志。

---

## 服务器日志页面

该页面位于 **可观测性 > 日志** 下，向拥有 `showLogs` 角色选项的用户显示日志。从 7.14.0 起，它是一个表格，包含标题旁所选[时段](../observability/#the-period)的每一行，打开时为今天，最新的在最前。其卡片将该时段与上一时段进行比较：

| 卡片 | 统计内容 |
|---|---|
| **条目** | 该时段的每一行 |
| **错误** | 级别为 `error` 及更严重的行 |
| **警告** | 级别为 `warning` 的行 |
| **已弃用** | 级别为 `deprecated` 的行 |

图表按天显示相同的内容，点击某一天只显示那一天。时段包含今天时，表格每 2 秒重新读取一次。您阅读较早的行时，新行会等待，点击 **新行** 可转到它们。

搜索在时间、级别或消息中查找文本，不区分大小写。输入请求 ID 的一部分会显示该请求的所有行。点击 **时间** 的标题可按起始日和结束日筛选，并取代所选时段；点击 **级别** 的标题可按级别筛选。

**列** 用于隐藏列，**导出 CSV** 保存搜索和筛选保留的每一行，而不仅是显示的那一页。时间采用您[偏好设置](../profile/preferences.html)中的时区，但时段和图表的日期和小时采用日志的时区 [`LOG_TZ`](../customization/logging.html#env_LOG_TZ)。

7.13 及之前，页面以文本形式一次显示一天的日志，即其最后 `LOG_VIEW_LINES` 行，带有正则表达式搜索和整天日志的 **下载**。脚本仍可从 `/api/v2/log/download?date=2026-12-24` 获取某一天的文件，不带日期时为今天的文件。

---

## JSON 行

对于 Loki、ELK 或 Splunk 等日志收集器，请将 [`LOG_FORMAT`](../customization/logging.html#env_LOG_FORMAT) 设为 `json`。这样，控制台和文件中的每一行都是一个 JSON 对象，而不是 `<time> <level>: <message>`：

```json
{"time":"2026-10-12T08:15:02.113Z","level":"notice","message":"App running on port 8000!","role":"all","host":"forms01"}
```

| 字段 | 内容 |
|-------|---------|
| `time` | 时间，ISO 8601 UTC 格式 |
| `level` | 日志级别，包括 `deprecated`（从 7.14.0 起） |
| `message` | 消息 |
| `requestId` | 该行所属的请求（在处理请求期间写入时） |
| `traceId` | 该行所属作业的[追踪](tracing.html)，出现在被追踪作业的启动日志行上（从 7.13.0 起） |
| `role` | 进程的角色 [`AF_ROLE`](scaling.html)，未设置时为 `all` |
| `host` | 进程所在机器或容器的主机名 |

每个请求都有一个 ID：反向代理发送的 `X-Request-Id` 请求头，或者新生成的 ID。它会在响应的 `X-Request-Id` 头中返回，并由处理该请求期间写入的每一行携带（在文本行中为 `[req <id>]`），因此可以在日志中跟踪一个请求，并与代理的日志对应。在设置页面上的修改会立即生效。

---

## Syslog

Syslog 服务器在 **设置 > 连接 > Syslog** 下管理，这样 syslog 服务器或 SIEM 就能在日志写入时收到日志。您可以添加多台服务器，每台都有自己的设置：

| 设置 | 作用 |
|---------|--------------|
| 已启用 | 只有已启用的服务器才会收到内容，因此可以暂停服务器而不删除它；其行菜单中的 **启用** 和 **停用** 也可以切换它 |
| 协议 | `udp4`（默认）、`udp6`、`tcp4`、`tcp6`、`tls4`、`tls6`、`unix` 或 `unix-connect` |
| 主机和端口 | 发送目标服务器，默认端口为 `514`；`unix` 协议则使用套接字路径 |
| 接收内容 | 服务器日志、审计条目，或两者都接收（新服务器的默认值） |
| 级别 | 接收的服务器日志的最低级别，默认为 `info`；审计条目总是会发送。`deprecated` 行会作为警告发送 |
| 格式 | `BSD`（RFC 3164，默认）或 `RFC 5424` |
| 应用名称 | 日志行所带的名称，默认为 `AnsibleForms` |
| 来源主机 | 日志行所带的主机名，默认为 `localhost` |

修改无需重启即可在每个节点上生效，服务器页面上的 **发送测试消息** 按钮可以向其发送测试消息。无法访问的服务器永远不会导致应用停止：错误会写入控制台。

从 7.3.0 起，syslog 服务器需要完整的设置权限，即 [`showSettings`](../repositories/role-options.html) 角色选项：仅能访问连接设置是不够的，因为 syslog 服务器会接收服务器日志和审计条目。

早期版本的 `LOG_SYSLOG_*` 变量自 7 起已弃用。首次启动时如果发现设置了 [`LOG_SYSLOG_HOST`](../customization/logging.html#env_LOG_SYSLOG_HOST)，会将它们一次性导入为服务器 `syslog`，像以前一样接收服务器日志，此后便忽略这些变量。请在首次启动之后将它们从环境中删除，并在设置页面上管理该服务器。

---

## 保留

有两个带设置的每日任务，防止数据库无限增长：

| 变量 | 默认值 | 运行时间 | 删除内容 |
|----------|---------|---------|---------|
| [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS) | `365` | 3:30 | 早于此期限的审计条目 |
| [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS) | `90` | 2:30 | 早于此期限的已完成作业及其输出 |

对两者而言，`0` 都表示全部保留。另有两个每日任务负责清理：3:00 删除超过 30 天的已保存刷新令牌、已过期的令牌撤销记录和已过期的 API 令牌；4:00 删除已过期的 [保存的作业](../jobs/stored-jobs.html)，以及在 [`STORED_JOB_UNUSED_DAYS`](../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) 天内无人使用的保存的作业（从 7.7.0 起，默认 `0`：从不）。时间以 [`LOG_TZ`](../customization/logging.html#env_LOG_TZ) 的时区为准，由 worker 执行。

这些是默认时间。自 7.8.0 起，这些任务中的每一个都是**作业 > 系统**下的一个[系统任务](../jobs/system-tasks.html)，管理员可在那里修改其运行时间、将其关闭（从 7.9.0 起），并查看每次运行及其结果。

作业输出通常是增长最快的表：**状态** 页面会报告其大小，并在其超过 1 GB 且未设置保留时发出警告。正在运行的作业和等待批准的作业永远不会被删除。请确定一个符合您审计要求的作业保留期限，并让审计记录至少保留同样长的时间。
