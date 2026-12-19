---
layout: default
title: Approval Points
parent: "Form types"
nav_order: 8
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

From 7.3.0 the user who launched a job cannot approve it, even with one of the approval's roles, so it takes a second person; an admin can always approve, their own jobs too. The launcher can still reject (withdraw) their own job. Set `allowSelf: true` when they may approve it too, for example in a test form:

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

From 7.12.0 an approval names its approvers by `roles`, local `groups` (`local/<group>`) and `users` (`<type>/<username>`, a bare name being local), any of the three. With `stages`, the approval runs in order: each stage has its own approvers, `required`, `timeout` and `onTimeout`, and an optional `title`. The next stage starts when one is approved; a reject at any stage ends the job. A team lead, then 2 of 3 DBAs:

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

Someone who approved one stage cannot approve a later one, so each stage takes another person; set `allowSameApprover: true` to let them. The job page shows the stages in a chain, with the votes of the stage running and who still has to decide. A form with a single approval and no `stages` works as before, as one stage.

In the designer, the **Ask for approval** section of a form's **Visual** tab edits the stages: **Add stage** adds one, and each has its title, roles, groups, users, quorum and timeout.

---

## Delegation

From 7.12.0 a user who is away hands their approvals to another user, a group or a role for a while, from **Profile > Approvals** (see [Approvals](../profile/approvals.html)). From the first day to the last, the delegate approves or rejects for them on every stage that names them, and the job's votes say so: `approved by john, for ldap/maria`.

- To a group or a role, any member of the group or holder of the role may vote, matched when the vote is cast.
- Its vote says which one: `approved by john (ldap/DBAs), for ldap/maria`.
- A user counts once in a stage's `required`, whether they or their delegate votes.
- The delegate never votes for the user who launched the job, unless `allowSelf` is set.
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
