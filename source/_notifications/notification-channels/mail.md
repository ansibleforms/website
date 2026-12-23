---
layout: default
title: Mail
parent: Channels
nav_order: 1
---

# Mail
{: .no_toc }

Mail through an SMTP server, and the default mail server
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What it is for

A mail channel is a mail server AnsibleForms sends through: the approval requests a form asks for, its job notifications, and the app's own mails. It can be an SMTP server, or Microsoft 365 from 7.6.0, described on [Microsoft 365](microsoft-365.html). You can keep several, for example one per department, and a form picks one by naming it in `channels:`. A form that names no mail channel sends its mails through the **default** one.

---

## What you need first

The mail server's address and port, whether it uses TLS, and the account it signs in with, if any. In AnsibleForms these go in a credential: under [Connections > Credentials](../credentials.html), make an **smtp** credential holding the **Mail server**, **Mail port**, **Use TLS** and the login. A relay that takes mail without a login gets an smtp credential with **No login**: only the server, port and TLS, no user or password.

---

## Adding it

Under **Connections > Notifications**, **Add notification channel**, give it a name such as `mail-ops`, and choose the type **Mail**. Two steps follow:

- **Credentials**: the **Credential** you made, the smtp one, or a Microsoft Entra ID one to send through Microsoft 365. With Entra ID, **Send through** appears too; see [Microsoft 365](microsoft-365.html).
- **Sender**: **Mail from**, the address recipients see the mail come from, such as `ansibleforms@example.com`.

The first mail channel becomes the default.

---

## The default mail channel

One mail channel at a time is the default, marked with a **Default** pill in the list. **Make default** in a row's menu moves it to another channel, as does the **Default** switch on the **Details** tab of a channel's page.

From 7.6.0, the app sends no mail while no mail channel is the default, or while the default one is turned off; only a form that names a mail channel of its own still sends through that one. Before 7.6.0, mail settings lived on the settings page; the upgrade turned them into a default mail channel named `default`, with a new smtp credential `mail-login` for its login.

---

## Older channels with their own server

A channel made before credentials held a server keeps its own **Mail server**, **Mail port** and **Use TLS** on its page, and signs in with its credential's login. A channel with no credential at all is a relay: it sends without a login through the server on its page. Once a channel names a credential that has a server, the server typed on the channel is forgotten.

---

## What it sends

An approval request is a mail with the form's title and message and, from 7.12.0, three buttons: **Approve**, **Reject** and **Open the job**. Approve and Reject open the job's review in AnsibleForms with that choice ready; the approver still confirms there. A job notification is a mail with its title, its text and a button to the job; when a job ends, the text is the job's output. While the **Public root URL** (**System > General**, **Server** tab) is empty, neither is sent and the log says so, although **Send test** works.

---

## As code

In a repository or the config seed, a mail channel names its credential:

```yaml
controller_notifications:
  - name: mail-ops
    type: mail
    credential: smtp-login
    from_address: ansibleforms@example.com
    is_active: true          # the default mail channel
```

In the [config seed](../seed/), the same entry goes under `notifications:` (`notification_channels:` before 7.8.0, still read but deprecated); the old `mail_*` keys under `settings:` still work but are deprecated too. See [As code](../notifications/as-code.html).

---

## Testing

**Send test** asks for an address and sends a test mail to it through the channel as saved. It works on a channel that is turned off, and if it fails, the dialog says why.
