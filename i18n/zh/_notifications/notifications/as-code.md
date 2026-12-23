---
layout: default
title: "作为代码"
nav_order: 6
translated_from: a82965520c949836e80abd4f2c8a4b373adfd442
---

# 作为代码
{: .no_toc }

仓库或配置种子中的通知通道
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 为什么作为代码保存

通道通常在 **连接 > 通知** 下手动添加。它们也可以保存在文件中：放在 git 仓库里，像表单一样经过审核和版本管理，或者放在配置种子中，一次性设置好新实例。这样，同时运行测试和生产 AnsibleForms 的团队可以为两者提供相同的通道，每个通道通过环境变量指向各自的 Webhook。

机密从不写在这些文件中。Webhook 地址是 `${ENV}` 引用，密码或令牌则是通道引用的凭据。

---

## 在仓库中

用途为 **通知**（`use_for_notifications`）的仓库在其任意 YAML 文件的 `controller_notifications:` 列表中保存通道。每个条目按其 `name` 识别，因此重命名会产生一个新通道（见[git 中的配置](../repositories/config-as-code.html)）。

每种类型一个示例：

{% raw %}
```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login           # smtp 凭据：服务器、端口、TLS 和登录信息
    from_address: ansibleforms@example.com
    is_active: true                  # 应用发送自身邮件所用的邮件通道

  - name: m365
    type: mail
    credential: m365-mail            # entraid 凭据：通过 Microsoft 365 发送邮件
    send_through: graph              # graph（默认）或 smtp
    from_address: noreply@example.com

  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}    # Slack 传入 Webhook

  - name: dba-slack
    type: slack
    delivery: app                    # 使用 Slack 应用，从 7.12.0 起
    chat_id: C0123456789             # Slack 频道的 ID
    token_credential: slack-bot      # 密码为机器人令牌的 api 凭据
    app_token_credential: slack-app  # 密码为应用级令牌的 api 凭据

  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}    # Teams Workflows Webhook

  - name: ops-telegram
    type: telegram
    chat_id: "-1001234567890"        # 机器人发帖所在的聊天、群组或频道
    token_credential: telegram-bot   # 密码为机器人令牌的 api 凭据

  - name: itsm
    type: webhook
    url: https://itsm.example.com/api/events
    method: POST
    token_credential: itsm-token     # 作为 Bearer 令牌发送
    payload: '{ "summary": "{{title}}", "detail": "{{text}}", "link": "{{link}}" }'
```
{% endraw %}

每个条目还可以写 `enabled: false` 使通道保持关闭，以及用 `description` 写一行说明。只有一个邮件通道可以是 `is_active`。

---

## 在配置种子中

[配置种子](../seed/)在其 `notifications:` 部分的 `items:` 下声明相同的条目（7.8.0 之前为 `notification_channels`）。种子声明的通道在应用中其页面上为只读。[种子示例](../seed/example.html)展示了完整文件。

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
