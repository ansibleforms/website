---
layout: default
title: "可观测性页面"
nav_order: 1
permalink: /observability/
translated_from: 9bea52afbe343cc1db8d0e6be065a06cd832d711
---

# 可观测性页面
{: .no_toc }

实例当前的运行状况，以及实例上发生过什么
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 各个页面

从 7.13.0 起，页眉中的 **可观测性** 会打开展示实例运行状况和所发生事情的页面。这里不做任何配置：配置仍在 **设置** 下。每个页面都需要一个 [角色选项](../repositories/role-options.html)：

| 页面 | 显示内容 | 角色选项 |
|---|---|---|
| [**摘要**](summary.html) | 当前正在运行什么、今天的情况如何以及哪些需要关注 | `showObservability` |
| [**拓扑**](topology.html) | 控制器节点、运行器和构建器，以及各自的连接方式 | `showObservability` |
| [**资源**](resources.html) | 服务器使用的 CPU、内存和磁盘 | `showObservability` |
| [**状态**](status.html) | 实例及其所依赖系统的健康状况 | `showObservability` |
| [**审计日志**](audit-log.html) | 谁修改了什么，以及是否被允许 | `showAuditLog` |
| [**服务器日志**](../production/logs.html) | 服务器自身的日志，用于故障排查 | `showLogs` |

`showSettings` 可以打开除 **服务器日志** 之外的所有页面，后者始终需要 `showLogs`。在 7.13.0 之前，**状态**、**审计日志** 和 **服务器日志** 位于 **设置** 下。

---

## 用于其他工具

监控系统、追踪工具或 SIEM 无需这些页面即可获取数据：

| 页面 | 显示内容 |
|---|---|
| [监控](../production/monitoring.html) | 健康探针和 Prometheus 指标 |
| [追踪](../production/tracing.html) | 每个作业的 OpenTelemetry 追踪 |
| [Syslog](../production/logs.html#syslog) | 服务器日志和审计条目，写入时即发送 |
