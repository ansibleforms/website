---
layout: default
title: "Webhook"
parent: "通道"
nav_order: 6
translated_from: f2cd59a946033af4dd8221a4979b930cf45fd83e
---

# Webhook
{: .no_toc }

根据模板构建、发往任意 HTTP 端点的 JSON 请求
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 用途

Webhook 通道向任意网址发送 JSON 请求：工单工具、Slack 或 Teams 以外的聊天工具，或您自己的脚本。您用模板决定 JSON 的样子，使接收方得到它期望的字段。夜间补丁表单可以在其通知中引用一个 Webhook 通道，在运行失败时在您的服务台中创建工单。

---

## 添加

在 **连接 > 通知** 下，点击 **添加通知通道**，为它取一个名称，例如 `servicedesk`，并选择类型 **Webhook**。接着有三个步骤：

- **凭据**：**Bearer 令牌**，即 [连接 > 凭据](../credentials.html) 中的一个 **api** 凭据，其密码以 `Authorization: Bearer <password>` 发送。端点不需要令牌时留空。
- **端点**：请求发往的 **URL**、**方法**（默认 `POST`，或 `PUT`），以及默认开启的 **校验 TLS 证书**。仅对使用自签名证书的端点关闭校验。
- **内容**：以 JSON 对象表示的额外 **请求头**，例如 `{ "X-Source": "ansibleforms" }`，以及 **内容**，即请求体的 JSON 模板。内容留空时发送下方所示的默认模板。

端点须在 10 秒内以成功状态应答；否则日志会说明失败原因，且请求不会重新发送。

---

## 模板

{% raw %}
内容是带有双花括号占位符的 JSON，每条消息都会填入：

- `{{title}}` 和 `{{text}}`：通知的标题和正文。
- `{{status}}` 和 `{{event}}`：作业的状态，例如 `failed`，以及事件，例如 `approval`。
- `{{statusMessage}}`：状态为 `warning` 时作业[需要关注](../jobs/statuses.html#a-job-that-needs-attention)的原因；否则为空（从 7.8.0 起）。
- `{{jobId}}`、`{{form}}` 和 `{{user}}`：作业的 ID、其表单，以及启动它的用户。
- `{{link}}`：指向作业的链接。
- `{{approveLink}}` 和 `{{rejectLink}}`：审批请求的[批准和拒绝链接](../notifications/approvals.html#deciding-from-the-message)；否则为空（从 7.12.0 起）。

占据整个 JSON 字符串的占位符，例如 `"{{text}}"`，会被替换为 JSON 形式的值。位于较长字符串内部时，其文本会按 JSON 进行转义。应用不认识的占位符保持原样。内容为空时发送以下模板：

```json
{
  "title": "{{title}}",
  "text": "{{text}}",
  "status": "{{status}}",
  "event": "{{event}}",
  "job": { "id": "{{jobId}}", "form": "{{form}}", "user": "{{user}}" },
  "link": "{{link}}"
}
```
{% endraw %}

---

## 作为代码

在仓库或配置种子中，通道引用其凭据：

```yaml
controller_notifications:
  - name: servicedesk
    type: webhook
    url: https://servicedesk.example.com/api/tickets
    method: POST
    token_credential: servicedesk-token
```

见[作为代码](../notifications/as-code.html)。

---

## 测试

通道页面或其行菜单中的 **发送测试** 会向端点发送一个测试请求。测试使用已保存的通道，因此请先保存您的更改；它对已关闭的通道也有效。失败时，对话框会说明原因。
