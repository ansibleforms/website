---
layout: default
title: Job notifications
nav_order: 2
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
---

# Job notifications
{: .no_toc }

A mail or a chat message when a job ends or something happens to it
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What they are for

A form can tell people how its jobs go. A nightly patch form, for instance, can stay quiet when all goes well and post in the operations team's Teams channel, and mail them, as soon as a run fails. Everything is set in the form's `notifications`, so each form decides for itself who hears about it and when.

```yaml
notifications:
  recipients:
    - ops@example.com
  channels:
    - ops-teams
  onStatus:
    - failed
```

---

## Who hears about it

`recipients` are mail addresses: each gets a mail. `channels` are the names of [notification channels](../notification-channels.html) an admin added under **Connections > Notifications**: Slack, Microsoft Teams, Telegram or a webhook, each of which gets a short message naming the form, the job and what happened, with a link to the job. A form needs one of the two, or both.

A mail channel may be named in `channels` too. The mail to the `recipients` then goes through that server instead of the default one, which suits a form whose mails must leave through a particular relay. Without `recipients`, a mail channel sends nothing.

The mail about an ended job carries the job's output; the chat channels and webhooks get only the short message.

---

## When it is sent

Two lists say when: `onStatus` for how a job ends, `onEvent` for what happens to it along the way. Without `onStatus`, every ending is sent, as with `any`, also when the form sets `onEvent`; an empty list, `onStatus: []`, sends none.

`onStatus` fires when a job ends:

- `success`, `failed` or `aborted`, the job's outcome;
- `warning`, a job that ended but [needs attention](../jobs/statuses.html#a-job-that-needs-attention);
- `changed` (from 7.12.0), a job that ended in success, warning or failed and changed something on a host; the message names the hosts it changed;
- `abandoned` (from 7.14.0), a job AnsibleForms lost, as its runner or the node that followed it went away;
- `any`, every one of these endings.

A rejected job is not an ending here but the event `reject` below, or `timeout` when its approval timed out. Up to 7.13 an `abandoned` job sends nothing.

From 7.14.0 `any`, or no `onStatus`, covers an [abandoned job](../jobs/cleanup.html#abandoned-jobs), and `failed` does not. Its message is sent once, 10 minutes or more after the job was abandoned, and only when it still is: a job that is followed again and ends in that time sends its real end instead.

`onEvent` fires when something happens to a job along the way:

- `launch` and `relaunch`, when it starts or starts again;
- `approve` and `reject`, when its approval is decided, and `timeout`, when the approval's timeout decided it or, from 7.14.0, the time limit of the instance (`APPROVAL_MAX_HOURS`);
- `delete`, when the job is deleted;
- `any`, every one of them.

An approval in several [stages](../forms/approval.html#approvers-and-stages) sends `approve` once, when its last stage is approved. A step of a multistep form can have `notifications` of its own: they send its `launch` and how it ended, while the events of its approval go by the form's `notifications`.

A form that wants to know about every decision on its approvals, and about failures, combines both:

```yaml
notifications:
  channels:
    - ops-teams
  onStatus:
    - failed
  onEvent:
    - approve
    - reject
```

---

## When a message cannot go

A channel name that does not exist, or a chat or webhook channel that is turned off, is skipped, and the server log says so. A mail channel that is turned off is not skipped: the mail goes through the default mail channel instead, and the log says that too. No mail goes out while the **Public root URL** (**System > General**, **Server** tab) is empty. A message that cannot be sent is written to the log and never fails the job.

The mails are built from HTML templates you can replace with your own: see [Mail templates](#mail-templates).

---

## Mail templates

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign notifications_object = form_object.help | where: "name", "Notifications" | first %}

{{ notifications_object.description | markdownify }}

---

## Attributes

The attributes of the `notifications` object:

<table>
  <thead>
    <tr>
      <th>Attribute</th>
      <th>Comments</th>
    </tr>
  </thead>
  <tbody>
    {% for var in notifications_object.items %}
    <tr>
      <td>
        <span id="{{notifications_object.name}}_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / required</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / unique</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">added in version {{var.version}}</span>{% endif %}
      </td>
      <td>
        <p>
          <strong>{{var.short}}</strong><br>
          {% if var.allowed != nil %}
          <span class="af-type">{{ var.allowed }}</span>
          {% endif %}
        </p>
        <p>
          {{ var.description | markdownify }}
        </p>
        {% if var.choices.size > 0 %}
        <div>
          <strong>Choices:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description | normalize_whitespace | escape_once }}" class="af-default-choice">{{ c.name }} {{ site.data.ui[site.docs_language].default_choice }}</span>
              {% else %}
              <span title="{{ c.description | normalize_whitespace | escape_once }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}               
        <div>
          <strong>Default:</strong><br>
          <span>{{ var.default }}</span>
        </div>   
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Examples

Example notifications, in YAML:

{% for example in notifications_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
