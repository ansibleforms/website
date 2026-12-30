---
layout: default
title: "监控"
nav_order: 11
translated_from: eb4051fff9881653c2faae1c2c889e57a29a4add
---

# 监控
{: .no_toc }

用于负载均衡器或 Kubernetes 的健康探针，以及 Prometheus 指标
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 健康探针

有两个端点可以告诉负载均衡器、容器健康检查或 Kubernetes，某个进程是否可以接收流量。两者都不需要登录，也都不返回任何关于部署配置的信息：

| 端点 | 应答 | 用途 |
|----------|---------|------------|
| `/api/v2/live` | 只要进程在运行，就返回 `200` 和 `{"status":"live"}` | 存活探针：进程不再应答时重启它 |
| `/api/v2/ready` | 返回 `200` 和 `{"status":"ready"}`，或 `503` 和 `{"status":"not ready","reason":"..."}` | 就绪探针：只向就绪的进程发送流量 |

当以下条件全部满足时，进程即为就绪：

* 它没有在关闭（`stopping`）
* 数据库有应答（`database unreachable`）
* schema 存在（`schema not provisioned`）且完整，包含此版本的所有表、列和索引（`schema not upgraded`）；最后这项检查会缓存 30 秒，因此每隔几秒探测一次的开销也很小

在 [`BASE_URL`](../customization/server.html#env_BASE_URL) 下时，路径以它开头，例如 `/ansibleforms/api/v2/ready`。[AnsibleForms 运行器](../rte/runner/)（包括 Node 运行器）在 `/live` 和 `/ready` 上应答相同的探针，但不做 schema 完整性检查；它在关闭时排空作业期间处于未就绪状态，因此不会再有新作业发给它。出站运行器在与控制器的套接字建立之前也处于未就绪状态（`not connected to the controller`）。以 `AF_ROLE=worker` 启动的进程没有 Web 界面：它只应答 `/api/v2/version` 和用于容器健康检查的 `/health`。各种角色参见 [扩展](scaling.html)。

---

## Prometheus 指标

将 [`METRICS_TOKEN`](../customization/features.html#env_METRICS_TOKEN) 设为一个较长的随机字符串，即可提供 Prometheus 指标。提供 Web 应用的进程在 `/api/v2/metrics` 上应答，[Node 运行器](../rte/run.html)在 `/metrics` 上应答；AnsibleForms 运行器不提供指标：

```yaml
scrape_configs:
  - job_name: ansibleforms
    metrics_path: /api/v2/metrics
    authorization:
      type: Bearer
      credentials: <METRICS_TOKEN>
    static_configs:
      - targets: ['forms01.example.com:8000']
```

没有 `METRICS_TOKEN` 时，这些端点返回 `404`，就像它们不存在一样；没有正确的 `Authorization: Bearer <token>` 请求头的请求会得到 `401`。每个进程都报告自己的数据，因此请分别抓取每个进程：

| 指标 | 测量内容 |
|--------|------------------|
| `af_process_*`、`af_nodejs_*` | 进程：CPU、内存、事件循环延迟、垃圾回收 |
| `af_http_requests_total{route,method,status}` | 已处理的请求 |
| `af_http_request_duration_seconds{route}` | 请求耗时 |
| `af_jobs{status}` | 当前正在运行（`running`）或等待批准（`approve`）的作业 |
| `af_jobs_ended_24h{status}` | 过去 24 小时内结束的作业，按状态统计 |
| `af_nodes{role,alive}` | 在数据库中注册的进程，按角色以及是否存活统计 |
| `af_login_failures_total`、`af_login_lockouts_total` | 登录失败次数和账户锁定次数 |
| `af_rte_running_jobs`、`af_rte_max_jobs` | 在 Node 运行器上：当前运行的 playbook 数量，以及最多可同时运行的数量 |
| `af_rte_socket_connected` | 在套接字模式的 Node 运行器上：其套接字打开时为 `1`，否则为 `0` |

作业和节点的数据在每次抓取时从数据库读取。数据库没有应答时会省略这些数据，抓取仍会成功，并返回其他指标。
