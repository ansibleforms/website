---
layout: default
title: Approval points
parent: Form files
nav_order: 6
---

# Approval Points
{: .no_toc }

Pause a job until someone approves it
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## How it works

An approval point pauses the job at its place in the form until an approver answers it:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign approval_object = form_object.help | where: "name", "Approval point" | first %}

{{ approval_object.description | markdownify }}

---

## Approving your own job

From 7.3.0 the user who launched a job cannot approve it, even with one of the approval's roles, so it takes a second person; an admin can always approve, their own jobs too. A launcher who is one of its approvers can still reject their own job, to withdraw it. Set `allowSelf: true` when they may approve it too, for example in a test form:

```yaml
approval:
  title: Approve the change
  message: Please approve this change
  roles:
    - approvers
  allowSelf: true
```

---

## Approvers and stages

From 7.12.0 an approval names its approvers by `roles`, `groups` (`<type>/<group>`) and `users` (`<type>/<username>`), any of the three. The type is `local`, `ldap`, `entraid` or `oidc`, and a bare name is local. An approval that names none waits for an admin. With `stages`, the approval runs in order: each stage has its own approvers, `required`, `timeout` and `onTimeout`, and optionally a `title`, `notifications` and `channels` of its own. The next stage starts when one is approved; a reject at any stage ends the job. A team lead, then 2 of 3 DBAs:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  stages:
    - title: Team lead
      users:
        - ldap/maria
    - title: DBAs
      groups:
        - local/dbas
      required: 2
      timeout: 86400       # seconds, one day
      onTimeout: reject
```

Someone who approved one stage cannot approve a later one, so each stage takes another person; set `allowSameApprover: true` to let them. An admin always can. The job page shows the stages in a chain, with the votes of the stage running and who still has to decide. A form with a single approval and no `stages` works as before, as one stage.

In the designer, the **Ask for approval** section of a form's **Visual** tab edits the stages: **Add stage** adds one, and each has its title, roles, groups, users, quorum and timeout.

---

## Several approvers

From 7.12.0 `required` says how many different people must approve before the job runs, 1 by default. Here two of the DBAs must agree:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  required: 2
```

- The job keeps waiting until then, and its output counts the votes: `approved by alice, 1 of 2`.
- Each person votes once. A delegate's vote counts for the person they stand in for.
- One reject refuses it, however many approved before.
- An admin counts as one approver.
- A `required` above the number of `users`, with no roles nor groups, is refused when the form is saved: it could never pass.

With `stages`, each stage has a `required` of its own.

---

## A time limit

From 7.12.0 `timeout` says how many seconds the job waits for its approval, and `onTimeout` what happens then: `reject`, the default, or `approve`. This one is rejected after a day:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  timeout: 86400
  onTimeout: reject
```

- Without a `timeout`, or with `0`, the job waits until someone decides or, from 7.14.0, until the time limit of the instance, when it has one.
- With `required` above 1, `onTimeout` decides however many approved by then.
- With `stages`, each stage has its own; one approved by its timeout starts the next stage.
- The job's output says so, `expired after 86400 seconds` or `automatically approved after 86400 seconds`. It is not a vote.
- A [notification](../notifications/jobs.html) with `onEvent: [timeout]` tells you about it.

From 7.14.0 an admin can set a time limit in hours for every approval without a `timeout` of its own: [`APPROVAL_MAX_HOURS`](../customization/features.html#env_APPROVAL_MAX_HOURS), under **Settings > System > Jobs**, on the **Limits** tab. It is `0` by default, which sets no limit.

- A job that waits that long is rejected, and its output says `expired after 48 h (APPROVAL_MAX_HOURS)`. The `timeout` event is sent as well.
- An approval with a `timeout` keeps it, shorter or longer, with its `onTimeout`.
- With `stages`, each stage without a `timeout` counts from its own start.
- A change applies without a restart, to the jobs already waiting too.

The **End expired approvals** [system task](../jobs/system-tasks.html) checks both every minute.

---

## Who voted

From 7.12.0 every vote is kept: who approved or rejected, when, for whom, and an optional comment. The job's page shows them under **Votes**, and they stay after the job is cleaned up. See [Who voted](../profile/approvals/answering.html#who-voted).

---

## In a workflow

A [workflow](../workflows/running.html#approvals) asks for an approval at its approval nodes, with the approvers, stages and channels of its form's `approval`. A node can set its own quorum and time limit.

---

## Asking in Slack, Teams, Telegram or by mail

An approval sends its request to the mail addresses in `notifications` and to the [notification channels](../notification-channels.html) in `channels`:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  notifications:
    - dba-team@example.com
  channels:
    - dba-slack
    - dba-teams
```

From 7.12.0 the message has **Approve** and **Reject**. They vote in Slack itself when the channel uses a [Slack app](../notification-channels/slack.html#voting-from-slack), and open the job's review in AnsibleForms from a Slack webhook, Microsoft Teams, Telegram and mail. See [Approval requests](../notifications/approvals.html).

---

## Delegation

From 7.12.0 a user who is away hands their approvals to another user, a group or a role for a while, from **Profile > Approvals** (see [Approvals](../profile/approvals.html)). From the first day to the last, the delegate approves or rejects for them on every stage that names them, and the job's votes say so: `approved by john, for ldap/maria`.

- To a group or a role, any member of the group or holder of the role may vote, matched when the vote is cast.
- Its vote says which one: `approved by john (ldap/DBAs), for ldap/maria`.
- A user counts once in a stage's `required`, whether they or their delegate votes.
- The delegate never approves for the user who launched the job, unless `allowSelf` is set, but may reject it for them.
- A delegate cannot hand on what was delegated to them, and a blocked user neither delegates nor is a delegate.

---

## Attributes

The attributes of an approval point:

<table>
  <thead>
    <tr>
      <th>Attribute</th>
      <th>Comments</th>
    </tr>
  </thead>
  <tbody>
    {% for var in approval_object.items %}
    <tr>
      <td>
        <span id="approval_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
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
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Examples

Example approval points, in YAML:

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
