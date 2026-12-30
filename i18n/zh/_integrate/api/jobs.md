---
layout: default
title: "作业"
parent: "REST API"
nav_order: 2
translated_from: 662f2edd525a10919195a2be467315f3d217d43d
---

# 作业
{: .no_toc }

启动表单、跟踪作业、中止、重新运行或批准作业
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

作业是表单的一次运行。用表单的名称和值启动它，然后通过其 ID 跟踪它。

---

## 启动表单

把表单名称及其值发送到 `POST /api/v2/job`：

```bash
curl -X POST https://af.example.com/api/v2/job \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{
        "formName": "Create Virtual Machine",
        "extravars": { "vm_name": "test-vm", "datacenter": "dc1" },
        "rawFormData": { "vm_name": "test-vm", "datacenter": "dc1" }
      }'
```

请求接受以下属性：

| 属性 | 含义 |
|---|---|
| `formName` | 要启动的表单名称。必填。 |
| `extravars` | 作业的额外变量。也接受 `payload` 作为它的别名。 |
| `rawFormData` | 表单字段的值，与浏览器中保存的一致。[运行验证](../launch-validation/) 会检查这些值，并据此构建 extravars。 |
| `credentials` | 按名称传给作业的凭据。 |
| `storedJobId` | 从 7.7.0 起，值所来自的[保存的作业](../jobs/stored-jobs.html)的 ID，会计为对它的一次使用。值本身仍需放在请求中。 |
| `files` | 表单文件字段的上传内容（参见 [文件上传](../launch-validation/file-uploads.html)）。 |

响应包含新作业的 ID：

```json
{ "id": 42 }
```

要以详细模式运行作业，请在 extravars 中添加 `"__verbose__": true`。这需要 `allowVerboseMode` 角色选项，否则启动会返回 `403`。

从 7.13.0 起，extravars 中的 `"__check__": true` 以[检查模式](../jobs/actions.html#check-mode)（试运行）运行作业，作业随后包含 `check_mode: 1`。这需要 `allowCheckMode` 角色选项，否则启动会返回 `403`。Rundeck 或 Jenkins 表单会返回 `400`；对于没有检查模式的 AWX 或 Semaphore 模板，作业会失败，而不会真实运行。对于带有 `__check__` 字段的表单，由该字段决定。

`GET /api/v2/job/check-mode?form=<name>` 可以事先告知表单是否有检查模式：返回 `{ "available": true }`，或返回没有的原因，例如 `{ "available": false, "reason": "runner", "name": "Jenkins" }`。

从 7.14.0 起，`GET /api/v2/job/form-history?form=<name>` 返回表单以往运行的情况：`{ "usual": 360, "days": 90, "runs": 57, "succeeded": 56, "last": [ ... ] }`。`usual` 是通常耗时（秒），在还没有运行能说明时为 `null`。`runs` 和 `succeeded` 统计最近 `days` 天的运行，`days` 为 `0` 时统计所有运行。`last` 包含您可以看到的最近五次运行。

---

## 上传文件

带有文件字段的表单需要先上传文件。将文件作为 multipart 部分 `file` 发送到 `POST /api/v2/job/upload`：

```bash
curl -X POST https://af.example.com/api/v2/job/upload \
  -H "Authorization: Bearer <token>" -F "file=@firmware.bin"
```

响应描述了已存储的上传内容：

```json
{ "fieldname": "file", "originalname": "firmware.bin", "encoding": "7bit", "mimetype": "application/octet-stream",
  "destination": "<UPLOAD_PATH>", "filename": "3f9c...", "path": "<UPLOAD_PATH>/3f9c...", "size": 1048576 }
```

在启动的 `files` 中，以文件字段的名称原样传入它：`"files": { "firmware": { ... } }`。服务器会对照自己磁盘上的文件进行检查（参见 [文件上传](../launch-validation/file-uploads.html)）。

---

## 跟踪作业

通过 ID 读取作业：

```bash
curl https://af.example.com/api/v2/job/42 -H "Authorization: Bearer <token>"
```

作业包含其 `status`、`extravars`（也以 `payload` 提供，是同一个对象）、`subjobs` 和 `output`。输出是带有作业页面颜色的 HTML；添加 `?text=true` 可获得纯文本，适合脚本或日志：

```bash
curl "https://af.example.com/api/v2/job/42?text=true" -H "Authorization: Bearer <token>"
```

从 7.10.0 起，`?output=false` 会省略输出，适用于只等待状态的脚本。

作业运行时其 `status` 为 `running`，等待批准时为 `approve`，[暂停](#pause-and-resume)时为 `paused`。

作业以下列状态之一结束：

| 状态 | 含义 |
|---|---|
| `success` | 作业已完成，没有错误 |
| `failed` | 作业失败 |
| `warning` | playbook 已完成，但[需要关注](../jobs/statuses.html#a-job-that-needs-attention)（从 7.8.0 起，原因在 `status_message` 中）；或者多步骤作业已完成，但途中某个设置了 `continue` 的步骤失败 |
| `aborted` | 作业已被中止 |
| `rejected` | 批准被拒绝，因此等待批准的内容没有运行 |
| `abandoned` | 跟踪该作业的进程停止了（重启、容器被替换），作业被放弃 |

被放弃时正在运行器上运行的作业，如果该运行器最终完成了它，仍可能以其实际结果结束。

从 7.10.0 起，作业还包含其暂停信息，作业页面会读取这些信息：

| 字段 | 含义 |
|---|---|
| `pause_requested` | 已请求暂停但尚未到达时为 `1`，否则为 `0` |
| `paused_by` | 请求暂停的用户，保留到作业恢复为止 |
| `paused_at` | 作业到达暂停的时间，恢复后为 `null` |
| `paused_seconds` | 之前各次暂停的秒数，作业的时长不计入这些时间 |
| `ran_before_pause` | 作业在暂停前运行的秒数，`paused_at` 为 `null` 时也为 `null` |
| `resume_refused` | 仅用于 `paused` 作业：它无法继续的原因（只剩中止），可以继续时为 `null` |

作业列表中的记录也包含 `paused_at`、`paused_seconds` 和 `ran_before_pause`。

---

## 查找作业

`GET /api/v2/job` 列出作业，最新的在前，格式为 `{ "count": ..., "records": [ ... ] }`。以下查询参数可以缩小范围：

| 参数 | 含义 |
|---|---|
| `records` | 返回多少个作业，默认为 `1000`，最多为 `5000`。7.13 及之前由 `JOBS_LIST_SIZE` 设置默认值，其值更高时也作为最大值。 |
| `user`, `user_type` | 只返回该用户的作业。省略 `user_type` 时为 `local`（其他类型为 `ldap`、`azuread`、`oidc`）。 |
| `runner` | 只返回在该运行器上运行的作业 |
| `stored_job` | 仅限从具有此 ID 的保存的作业启动的作业（从 7.7.0 起） |
| `schedule` | 仅限由具有此 ID 的调度启动的作业（从 7.8.0 起） |

```bash
curl "https://af.example.com/api/v2/job?records=20&user=automation" -H "Authorization: Bearer <token>"
```

用户可以看到自己的作业，以及等待其可给予的批准的作业。管理员，或带有 `showAllJobLogs` 或 `manageAllJobs` 选项的角色，可以看到所有作业。每条记录包含作业的摘要（`id`、`form`、`status`、`start`、`end`、`user`、`runner` 等）；要获取 extravars 和输出，请读取作业本身。

从 7.14.0 起，`GET /api/v2/job/list` 读取保留的所有作业，每次一页，与作业页面相同：`limit`（默认 20，最多 500）和 `offset` 选择页，`status` 只保留一种状态，`sort` 和 `dir` 决定排序。其响应包含 `total`、该页的 `records` 及其多步骤作业的 `steps`。`GET /api/v2/job/counts` 统计每种状态的作业数量。

`GET /api/v2/job/approvals` 返回一个数字：有多少个作业在等待该用户可给予且尚未投票的批准。从 7.12.0 起，`GET /api/v2/job/paused` 也返回一个数字：该用户在**作业 > 已暂停**下看到的已暂停作业数量。

---

## 关于作业的更多信息

以下端点读取某个作业的更多内容：

| 调用 | 返回内容 |
|---|---|
| `GET /api/v2/job/{id}/rawformdata` | 启动作业时的字段值，与表单中保存的一致。适用与重新运行相同的权限：您自己的作业（管理员或带有 `manageAllJobs` 的角色则为所有作业）、允许重新运行的表单，以及 `allowJobRelaunch` 角色选项。 |
| `GET /api/v2/job/{id}/events` | playbook 作业的结构化事件（从 7.3.0 起，适用于在 7.3.0 或更高版本的 AnsibleForms 运行器上运行的 playbook）：每个 play、任务、主机结果和汇总，带有其 `order`、`type`、`play`、`task`、`host`、`duration` 和 `time` |
| `GET /api/v2/job/{id}/events/{order}` | 其中一个事件及其完整的 `result`，与 **任务结果** 对话框中显示的一致；`order` 不是整数时返回 `400`，作业没有该事件时返回 `404` |
| `GET /api/v2/job/{id}/node/{nodeId}` | 工作流作业的一个节点：`{ "node", "job", "extravars", "artifacts" }`，其中 `job` 是该节点自身作业的 ID，节点未运行时为 `null`。 |
| `GET /api/v2/job/{id}/votes` | 从 7.12.0 起，对作业审批的投票，最早的在前：`user`、`user_type`、`vote`（`approve` 或 `reject`）、`comment`、`created_at`、审批的 `title` 以及 `round`（同一审批的各个投票共有的 ID）。[代理人](../profile/approvals/delegating.html)的投票还包含 `on_behalf_of`，即该投票所代表的用户，以及 `on_behalf_via`，即它所经由的组或角色 |
| `GET /api/v2/job/{id}/relaunch-options` | 从 7.7.0 起，除完整重新运行外还可以进行的重新运行：`{ "failedHosts", "fromFailedNode" }`（见下文）；对不能重新运行该作业的用户返回 `403` |

---

## 其他操作

以下端点对已有的作业执行操作：

| 调用 | 操作 |
|---|---|
| `POST /api/v2/job/{id}/abort` | 中止正在运行或已暂停的作业，或在审批节点处等待的工作流作业。从 7.14.0 起，对于带有 `abortable: false` 的表单的作业会返回 `403`，除非您是管理员 |
| `POST /api/v2/job/{id}/pause` | 在当前步骤之后暂停正在运行的 Playbook 或工作流作业（参见[暂停和恢复](#pause-and-resume)） |
| `POST /api/v2/job/{id}/resume` | 恢复已暂停的作业，或撤回尚未到达的暂停 |
| `POST /api/v2/job/{id}/relaunch` | 重新运行作业，按原样或带修改（参见 [重新运行](../launch-validation/relaunching.html)） |
| `POST /api/v2/job/{id}/approve` | 批准等待批准的作业（参见[批准和拒绝](#approve-and-reject)）；您自己的作业会返回 `403`，除非其审批设置了 `allowSelf: true` 或您是管理员 |
| `POST /api/v2/job/{id}/reject` | 拒绝等待批准的作业 |
| `GET /api/v2/job/{id}/download` | 下载作业的输出 |
| `DELETE /api/v2/job/{id}` | 删除作业 |

中止、批准、拒绝和删除会返回一条消息，重新运行还会返回新作业的 ID：

```json
{ "message": "Job has been relaunched with job id 43", "id": 43 }
```

在重新运行时添加 `?verbose=true` 可让新作业以详细模式运行，这需要 `allowVerboseMode` 角色选项。如果作业处于不适合该操作的状态，例如中止一个已经结束的作业，会返回 `409`。重新运行以检查模式运行过的作业时，无需指定也是试运行。

### 批准和拒绝

从 7.12.0 起，两个调用都接受可选的请求体，其中包含备注；对于代表多个用户的[代理人](../profile/approvals/delegating.html)，还包含该投票代表谁：

```json
{ "comment": "Checked with the network team", "onBehalfOf": "local/jane" }
```

一次批准可能不够。作业仍在等待时，响应包含 `"waiting": true`：

| 审批的情况 | 响应还包含 |
|---|---|
| 需要更多审批人 | `approvals`，已批准的人数；以及 `required`，必须批准的人数 |
| 有下一个阶段 | `stage`，即将开始的阶段的编号；以及 `stages`，阶段总数 |

对同一审批再次投票会返回 `409`；不是当前阶段审批人的用户会收到 `403`。

### 重新运行作业的一部分

从 7.7.0 起，重新运行的请求体可以用两个标志之一只请求作业的一部分，两者不能同时使用：

| 请求体 | 新作业 |
|---|---|
| `{ "failedHostsOnly": true }` | 像**在失败的主机上**一样，只在作业失败的主机上运行（参见[在失败的主机上重新运行](../jobs/actions.html#relaunch-on-the-failed-hosts)） |
| `{ "fromFailedNode": true }` | 从失败的节点重新运行失败的工作流作业（参见[从失败的节点重新运行](../workflows/running.html#relaunch-from-the-failed-node)） |

两个标志都可以带或不带 `values` 使用。在失败的主机上重新运行时，响应还会给出这些主机：

```json
{ "message": "Job 44 re-runs the 2 failed host(s)", "id": 44, "failedHosts": ["web07", "web19"] }
```

没有可重新运行的失败主机的作业，或无法从失败的节点重新运行的作业，会返回 `400` 并附带原因。同时使用两个标志也会返回 `400`。

要事先知道某个作业接受哪个标志，`GET /api/v2/job/{id}/relaunch-options` 会按作业页面读取的方式回答：

```json
{ "failedHosts": ["web07", "web19"], "fromFailedNode": false }
```

当作业不提供在失败主机上重新运行时（包括在所有主机上都失败的情况），`failedHosts` 为 `null`；对于可以从失败的节点再次运行的失败工作流作业，`fromFailedNode` 为 `true`。对于已结束的作业，`GET /api/v2/job/{id}` 以 `relaunchOptions` 包含同样的回答，对不能重新运行该作业的用户则为 `null`。

### 暂停和恢复

从 7.10.0 起，两个不带请求体的调用可以让作业停在两个步骤之间，然后再让它继续（参见[暂停作业](../jobs/pausing.html)）：

```bash
curl -X POST https://af.example.com/api/v2/job/42/pause -H "Authorization: Bearer <token>"
curl -X POST https://af.example.com/api/v2/job/42/resume -H "Authorization: Bearer <token>"
```

暂停在请求后立即返回：作业会先完成当前任务（Playbook）或正在运行的节点（工作流），然后其 `status` 变为 `paused`。在此之前发送的恢复会撤回暂停，其回答会用 `withdrawn` 说明：

```json
{ "message": "Pause taken back: the job runs on", "id": 42, "withdrawn": true }
```

两者都供作业的所有者、管理员或具有 `manageAllJobs` 的角色使用，仅有 `showAllJobLogs` 不够。表单的 `abortable: false` 只拒绝中止其作业，不影响暂停或恢复。

它们以下列回答拒绝请求：

| 回答 | 何时 |
|---|---|
| `403` | 作业属于其他用户，而您既不是管理员也没有 `manageAllJobs` |
| `404` | 没有该 ID 的作业 |
| 暂停时的 `409` | 作业不能暂停、不在运行，或已经请求了暂停或中止 |
| 恢复时的 `409` | 作业未暂停，或无法继续：消息会说明原因，只剩中止 |

只有 AnsibleForms 运行器上的 Playbook 和独立的工作流作业可以暂停。AWX、AAP、Ascender、Semaphore、Rundeck 或 Jenkins 的作业、多步骤作业以及嵌套在其他工作流中的工作流都会返回 `409`：请改为中止它们。
