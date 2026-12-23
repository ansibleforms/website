---
layout: default
title: "在 git 和 API 中"
parent: "调度"
nav_order: 6
translated_from: e5570bd2d39422473ba1f7c027d3eb95b87f3457
---

# 在 git 和 API 中
{: .no_toc }

保存在 git 仓库中的调度，以及它们在 API 中的字段
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员和脚本：从应用之外管理调度。

---

## git 仓库中的调度

从 7.8.0 起，调度也可以保存在 git 仓库中，作为其 YAML 文件中 `controller_schedules:` 列表的条目。最多只有一个仓库具有**调度**用途：每次拉取时，其条目都会读入**作业 > 已计划**，按 `cron`、`rrule` 或 `one_time_run` 安排时间；在应用中创建或修改的调度会写回其文件，等待仓库的推送。这样的调度结束时只会被关闭，而在应用中删除它也会从文件中移除其条目。参见 [Git 仓库](../../repositories/)。

---

## 在 API 中

从 7.8.0 起，API 中的调度有三个时间安排字段，其中恰好设置一个：`cron`、`rrule` 或 `one_time_run`。

| 字段 | 内容 |
|---|---|
| `cron` | 一个 cron 表达式 |
| `rrule` | 一条重复规则，占一行 |
| `one_time_run` | 其唯一一次运行的时间，带偏移量或 `Z` 的 ISO 8601 时间（`2026-11-15T22:00:00+01:00`） |
| `ends`、`end_at`、`end_count`、`end_action` | 其结束：`never`、`date` 或 `count`，其日期，其运行次数，以及 `disable` 或 `remove` |
| `remove_after_run` | 一次性调度：`false` 表示运行后将其关闭并保留 |

{: .warning }
> 7.8.0 之前 API 接受的组合，即 `one_time_run: true` 加 `run_at`，自 7.8.0 起已弃用，并将在 8 中移除。它仍会被读取为该时间的 `one_time_run`，同时在服务器日志中记录一条警告；`one_time_run: false` 加 cron 会被读取为该 cron。
