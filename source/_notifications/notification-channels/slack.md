---
layout: default
title: Slack
parent: Notification channels
nav_order: 2
redirect_from:
  - /notification-channels/slack-and-teams.html
---

# Slack
{: .no_toc }

A message in a Slack channel, through an incoming webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What it is for

A Slack channel posts messages in one channel of your Slack workspace, for example `#ops`: a failed nightly patch run, or an approval request the team can act on from their phones. AnsibleForms posts through an incoming webhook, a secret address Slack gives you for that channel, so Slack never needs to reach AnsibleForms.

---

## Making the webhook in Slack

An incoming webhook belongs to a Slack app, which you make once for your workspace:

1. At [api.slack.com/apps](https://api.slack.com/apps), choose **Create New App**, then **From scratch**, and pick your workspace.
2. Under **Incoming Webhooks**, turn **Activate Incoming Webhooks** on.
3. Choose **Add New Webhook to Workspace**, pick the channel, such as `#ops`, and allow it.
4. Copy the webhook URL. It starts with `https://hooks.slack.com/services/`.

Each Slack channel needs its own webhook: for `#ops` and `#dba-approvals`, add two webhooks and two channels in AnsibleForms.

---

## Adding it

Under **Connections > Notifications**, **Add notification channel**, give it a name such as `ops-slack`, and choose the type **Slack**. The **Webhook** step asks for one thing, the **Webhook**: paste the URL you copied.

Anyone who has that address can post in your channel, so AnsibleForms treats it as a secret: it is stored encrypted and never shown again once saved. To change it, paste a new one.

---

## What it posts

Each message has its title in bold, its text, and buttons under it:

- A [job notification](../notifications/jobs.html) has one button, to the job.
- An [approval request](../notifications/approvals.html) has, from 7.12.0, **Approve**, **Reject** and **Open the job**. Approve and Reject open the job's review in AnsibleForms with that choice ready; the approver still confirms there, after signing in if needed.
- When an approval stage is decided, a short follow-up arrives, such as "Job 42: approved by maria at 10:42", with a button to the job (from 7.12.0). A message posted through a webhook cannot be changed afterwards, so the follow-up is how the channel learns the outcome.

Without a **Public root URL** (**System > General**, **Server** tab) the messages carry no buttons, since there is no address to link to.

---

## As code

In a repository or the config seed, the webhook comes from an environment variable, so it never sits in git:

```yaml
controller_notifications:
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
```

See [As code](../notifications/as-code.html).

---

## Testing

**Send test**, on the channel's page or in its row menu, posts a test message in the Slack channel. The test uses the channel as saved, so save your changes first, and it works on a channel that is turned off. If it fails, the dialog says why.
