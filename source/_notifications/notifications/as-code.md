---
layout: default
title: As code
nav_order: 6
---

# As code
{: .no_toc }

The notification channels in a repository or in the config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Why keep them as code

The channels are usually added by hand under **Connections > Notifications**. They can also live in files: in a git repository, reviewed and versioned like the forms, or in the config seed, which sets up a new instance in one go. A team that runs a test and a production AnsibleForms can then give both the same channels, each pointing at its own webhook through an environment variable.

Secrets never go in these files. A webhook address is an `${ENV}` reference, and a password or a token is a credential the channel names.

---

## In a repository

A repository with the **Notifications** usage type (`use_for_notifications`) holds the channels in a `controller_notifications:` list, in any of its YAML files. Each entry is found by its `name`, so renaming one makes a new channel (see [Config as code](../repositories/config-as-code.html)).

One example of each type:

{% raw %}
```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login           # an smtp credential: server, port, TLS and login
    from_address: ansibleforms@example.com
    is_active: true                  # the mail channel the app sends its own mail with

  - name: m365
    type: mail
    credential: m365-mail            # an entraid credential: mail through Microsoft 365
    send_through: graph              # graph (the default) or smtp
    from_address: noreply@example.com

  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}    # a Slack incoming webhook

  - name: dba-slack
    type: slack
    delivery: app                    # a Slack app, from 7.12.0
    chat_id: C0123456789             # the ID of the Slack channel
    token_credential: slack-bot      # an api credential whose password is the bot token
    app_token_credential: slack-app  # an api credential whose password is the app-level token

  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}    # a Teams Workflows webhook

  - name: ops-telegram
    type: telegram
    chat_id: "-1001234567890"        # the chat, group or channel the bot posts in
    token_credential: telegram-bot   # an api credential whose password is the bot token

  - name: itsm
    type: webhook
    url: https://itsm.example.com/api/events
    method: POST
    token_credential: itsm-token     # sent as a bearer token
    payload: '{ "summary": "{{title}}", "detail": "{{text}}", "link": "{{link}}" }'
```
{% endraw %}

Every entry may also say `enabled: false` to keep a channel turned off, and `description` for a line about it. Only one mail channel can be `is_active`.

---

## In the config seed

The [config seed](../seed/) declares the same entries in its `notifications:` section, under `items:` (`notification_channels` before 7.8.0). A channel the seed declares is read only on its page in the app. The [seed example](../seed/example.html) shows the whole file.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
