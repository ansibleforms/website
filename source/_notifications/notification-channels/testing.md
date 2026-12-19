---
layout: default
title: Testing a channel
parent: Notification channels
nav_order: 6
---

# Testing a channel
{: .no_toc }

Send test, and what it proves
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Sending a test

**Send test**, at the top right of a channel's page or in its row menu, sends a test message through the channel. For a mail channel it first asks for the address to send to; the other types post in their own channel or endpoint. The dialog then says whether it worked, and when it did not, why, in plain words and without showing any secret.

The test goes through the channel as saved, so save your changes first. It works on a channel that is turned off too, so you can check a new channel before forms start using it.

---

## What it proves

A test that works proves that AnsibleForms can reach the server or the webhook, that the credential or the webhook address is accepted, and, for mail, that the server takes the sender and the recipient. It does not prove that a form names the channel: check the form's `channels:` for that, and the server log, which says for each notification which channels got it and which were skipped.
