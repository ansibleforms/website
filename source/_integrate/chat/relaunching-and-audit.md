---
layout: default
title: Relaunching and audit
parent: Chat assistant
nav_order: 4
---

# Relaunching and audit
{: .no_toc }

Relaunching from the chat, the audit trail and the limitations
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Relaunching

A request such as "Run job 1234 again" (the user must type the job ID, unless the chat launched that job itself), for a job of a form that takes part, previews a relaunch under the same rules as the MCP server's `relaunch_job`, including the password rule of [launch validation](../launch-validation), and shows a **Relaunch** summary; the button launches it once. "Run job 1234 again with server web02" changes only that field.

---

## Audit

Every launch from the chat is recorded as **chat.launch** with the user, the job, the form, the provider, the payload hash of the summary that was approved and, for a relaunch, the job it runs again. Changes to the chat settings are recorded like any other settings change.

---

## Limitations

The chat assistant does not do everything a browser does yet:

- Passwords and file uploads are not filled in: a form that needs one is launched from the browser.
- **Wizard forms** take part from 7.4.1 only. An optional step the user gives no answer for is skipped, and the assistant says so.
- Replies arrive in one piece; streaming is not supported yet.
- The model can misunderstand a request. The summary card shows exactly what will be sent; review it before you click **Launch**.
