---
layout: default
title: Webhook
parent: Channels
nav_order: 6
---

# Webhook
{: .no_toc }

A JSON request to any HTTP endpoint, built from a template
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What it is for

A webhook channel sends a JSON request to any web address: a ticketing tool, a chat that is not Slack or Teams, or a script of your own. You decide what the JSON looks like with a template, so the receiving side gets the fields it expects. A nightly patch form can open a ticket in your service desk when its run fails, by naming a webhook channel in its notifications.

---

## Adding it

Under **Connections > Notifications**, **Add notification channel**, give it a name such as `servicedesk`, and choose the type **Webhook**. Three steps follow:

- **Credentials**: the **Bearer token**, an **api** credential of [Connections > Credentials](../credentials.html) whose password is sent as `Authorization: Bearer <password>`. Leave it empty when the endpoint needs no token.
- **Endpoint**: the **Url** the request goes to, the **Method**, `POST` by default or `PUT`, and **Check the TLS certificate**, on by default. Turn the check off only for an endpoint with a self-signed certificate.
- **Payload**: extra **Headers** as a JSON object, such as `{ "X-Source": "ansibleforms" }`, and the **Payload**, the JSON template of the body. Leave the payload empty to send the default one shown below.

The endpoint has 10 seconds to answer with a success status; otherwise the log says why it failed, and the request is not sent again.

---

## The template

{% raw %}
The payload is JSON with placeholders in double braces, filled in for each message:

- `{{title}}` and `{{text}}`: the notification's title and text.
- `{{status}}` and `{{event}}`: the job's status, such as `failed`, and the event, such as `approval`.
- `{{statusMessage}}`: why the job [needs attention](../jobs/statuses.html#a-job-that-needs-attention) when its status is `warning`; empty otherwise (from 7.8.0).
- `{{jobId}}`, `{{form}}` and `{{user}}`: the job's id, its form and the user who started it.
- `{{link}}`: the link to the job.
- `{{approveLink}}` and `{{rejectLink}}`: for an approval request, the [Approve and Reject links](../notifications/approvals.html#deciding-from-the-message); empty otherwise (from 7.12.0).

A placeholder that is a whole JSON string, such as `"{{text}}"`, is replaced by the value as JSON. Inside a longer string, its text is escaped for JSON. A placeholder the app does not know is left as written. An empty payload sends this template:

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

## As code

In a repository or the config seed, the channel names its credential:

```yaml
controller_notifications:
  - name: servicedesk
    type: webhook
    url: https://servicedesk.example.com/api/tickets
    method: POST
    token_credential: servicedesk-token
```

See [As code](../notifications/as-code.html).

---

## Testing

**Send test**, on the channel's page or in its row menu, sends a test request to the endpoint. The test uses the channel as saved, so save your changes first, and it works on a channel that is turned off. If it fails, the dialog says why.
