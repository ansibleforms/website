---
layout: default
title: Microsoft Teams
parent: Notification channels
nav_order: 2.5
---

# Microsoft Teams
{: .no_toc }

A card in a Teams channel, through a Workflows webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What it is for

A Microsoft Teams channel posts cards in one channel of a team, for example the Operations team's General channel: a failed nightly patch run, or an approval request with buttons. AnsibleForms posts through a Workflows webhook, a secret address Teams gives you for that channel, so Teams never needs to reach AnsibleForms.

---

## Making the webhook in Teams

The webhook is a workflow of the channel:

1. In Teams, on the channel, open **...** and choose **Workflows**.
2. Pick **Post to a channel when a webhook request is received**, give it a name, and confirm the team and the channel.
3. Copy the URL the workflow shows once it is made.

Each Teams channel needs its own workflow: for two channels, add two workflows and two channels in AnsibleForms.

---

## Adding it

Under **Connections > Notifications**, **Add notification channel**, give it a name such as `ops-teams`, and choose the type **Microsoft Teams**. The **Webhook** step asks for one thing, the **Webhook**: paste the URL you copied.

Anyone who has that address can post in your channel, so AnsibleForms treats it as a secret: it is stored encrypted and never shown again once saved. To change it, paste a new one.

---

## What it posts

Each message is an Adaptive Card with its title in bold, its text, and buttons under it:

- A [job notification](../notifications/jobs.html) has one button, to the job.
- An [approval request](../notifications/approvals.html) has, from 7.12.0, **Approve**, **Reject** and **Open the job**. Approve and Reject open the job's review in AnsibleForms with that choice ready; the approver still confirms there, after signing in if needed. Teams cannot take a vote inside the card itself without a bot that Microsoft calls on a public address, which AnsibleForms does not need.
- When an approval stage is decided, a short follow-up card arrives, such as "Job 42: approved by maria at 10:42", with a button to the job (from 7.12.0). A posted card cannot be changed, so the follow-up is how the channel learns the outcome.

Without a **Public root URL** (**System > General**, **Server** tab) the cards carry no buttons, since there is no address to link to.

---

## As code

In a repository or the config seed, the webhook comes from an environment variable, so it never sits in git:

```yaml
controller_notifications:
  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}
```

See [As code](../notifications/as-code.html).

---

## Testing

**Send test**, on the channel's page or in its row menu, posts a test card in the Teams channel. The test uses the channel as saved, so save your changes first, and it works on a channel that is turned off. If it fails, the dialog says why.
