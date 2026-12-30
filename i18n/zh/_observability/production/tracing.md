---
layout: default
title: "追踪"
nav_order: 12
translated_from: 23f51c3889f160e768d4a396ac55525fe8eb3eb4
---

# 追踪
{: .no_toc }

在 Jaeger、Grafana Tempo 或其他 OpenTelemetry 工具中跟踪每个作业
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 追踪显示什么

自 7.13.0 起，AnsibleForms 可以把每个已启动作业的 [OpenTelemetry](https://opentelemetry.io) 追踪发送到一个或多个收集器。它显示作业的时间花在了哪里：

| 部分 | 含义 |
|---|---|
| 请求 | 启动作业的 API 请求。计划作业的追踪从作业开始 |
| `approval` | 作业等待审批的时间 |
| `wait for runner` | 运行器接手之前的时间 |
| `run` | 运行本身，其中包含 playbook 的任务 |
| `paused` | 作业暂停的时间 |

多步骤表单的步骤和工作流的节点位于其父作业之内。AWX、Jenkins、Semaphore 或 Rundeck 上的作业显示为一次运行，包括该系统的排队时间。

追踪在作业结束几秒后发送，对于被放弃的作业则在 10 分钟后发送。作业页面会显示其追踪 ID，API（`trace_id`）和启动时的 [JSON 日志行](logs.html)（`traceId`）中也有。

---

## 添加收集器

在 **设置 > 连接 > 追踪** 下添加收集器。更改无需重启即可在每个节点上生效，作业的追踪会以相同的 ID 发送到所有收集器：

| 字段 | 含义 |
|---|---|
| 收集器 URL | 其 OTLP/HTTP 地址，端口通常为 `4318`，例如 `http://tempo:4318`。会自动加上 `/v1/traces` |
| 服务名称 | 其追踪显示在哪个名称下，留空则为 `ansibleforms` |
| 追踪的作业 (%) | 它接收其追踪的作业比例，从 1 到 100 |
| 凭据 | 类型为[追踪收集器](../credentials/types.html)的凭据，仅用于需要令牌的收集器 |

**测试连接** 会向它发送一条测试追踪。没有响应的收集器绝不会延误作业：该追踪会丢失，日志中会有记录。

---

## 令牌

凭据的令牌通过 `Authorization` 标头发送，形式取决于凭据的内容：

| 凭据 | 发送的内容 |
|---|---|
| 一个令牌 | `Authorization: Bearer <token>` |
| 一个用户和一个令牌 | `Authorization: Basic ...` |
| 自带方案的令牌，例如 `Api-Token <token>` | `Authorization: Api-Token <token>` |
| 一个**令牌标头**和一个令牌 | 仅令牌，放在该标头中 |

---

## 环境中的收集器

也可以用 [`OTEL_EXPORTER_OTLP_ENDPOINT`](../customization/features.html#env_OTEL_EXPORTER_OTLP_ENDPOINT) 在环境中设置一个收集器，其他 `OTEL_*` 变量只针对这个收集器：

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4318
OTEL_SERVICE_NAME=ansibleforms-prod
```

请在每个控制器节点、worker 以及数据库模式的运行器上设置这些变量。它们在重启后生效，该收集器以只读方式显示在 **设置 > 连接 > 追踪** 下。

---

## 以代码方式管理

[config seed](../seed/) 在其 `tracing` 部分声明收集器，启用 `use_for_tracing` 的 [git 仓库](../repositories/config-as-code.html)则在 `controller_tracing:` 列表中声明，字段相同：

```yaml
credentials:
  items:
    - name: tempo-token
      credential_type: tracing
      password: ${TEMPO_TOKEN}

tracing:
  items:
    - name: tempo
      url: https://tempo.example.com:4318
      credential: tempo-token
      service_name: ansibleforms-prod
      sample_percent: 100
```

---

## 发送哪些数据

追踪包含作业的 ID、表单、类型、状态和运行器，其调度以及是否以检查模式运行，启动它的请求的方法、路由和状态，以及其任务的名称。它绝不包含用户、字段值、凭据、主机或输出：任务名称中作业的主机和 3 个字符及以上的值会被替换为 `***`。如果名称达到 500 个字符或更多，或者作业需要隐藏的值和主机超过 5,000 个，整个名称都会变为 `***`。

较长的 playbook 只显示其最前面的任务：前 1,000 个事件，play、任务和失败合计。

带有 `traceparent` 标头的启动请求会使作业成为调用方追踪的一部分：启动表单的流水线会在自己的追踪中显示该作业。
