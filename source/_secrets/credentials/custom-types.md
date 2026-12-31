---
layout: default
title: Custom credential types
parent: Credentials
nav_order: 4
---

# Custom credential types
{: .no_toc }

Define what your own credentials ask, and what a job gets from them
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For admins and form designers: from 7.15.0, make a credential type for a service the [built-in types](types.html) do not cover.

---

{% raw %}
## How it works

A credential type says which fields its credentials ask, and how a job gets their values. The types are made in the designer and kept in git, in the format AWX uses for its own custom credential types.

1. Tick **Credential types** on the **Usage** tab of a [repository](../repositories/config-as-code.html#the-usage-types). Several repositories may have it.
2. Open **Designer &gt; Credential types**, choose **New credential type**, add its fields and what a job gets, then save and push. The **Preview** tab shows both.
3. On the [credentials page](list.html), **Add credential** now lists the type by its name. Fill in its fields.
4. Name the credential in the `credentials` of a form, as any other:

```yaml
- name: Open a ticket
  type: ansible
  playbook: ticket.yml
  credentials:
    snow: my-servicenow
```

---

## Defining a type

The designer writes this for you, and **Import YAML** takes a type exported from AWX. The file can have any name, in any folder of the repository:

```yaml
controller_credential_types:
  - name: ServiceNow
    description: The ServiceNow API
    inputs:
      fields:
        - { id: host, label: Instance }
        - { id: token, label: API token, secret: true }
        - { id: ca, label: CA certificate, multiline: true }
      required: [host, token]
    injectors:
      extra_vars:
        snow_url: "https://{{ host }}/api"
      env:
        SN_TOKEN: "{{ token }}"
        SN_CA_FILE: "{{ tower.filename.ca }}"
      file:
        template.ca: "{{ ca }}"
```

| Key | Meaning |
|---|---|
| `name`, `description` | The name the **Add credential** dialog shows, and an optional description |
| `inputs.fields` | What a credential asks. `type` is `string` (the default) or `boolean`; `secret`, `multiline`, `choices`, `default` and `help_text` are optional |
| `inputs.required` | The fields that cannot be left empty |
| `injectors` | What a job gets besides the values, see [What a job gets](#what-a-job-gets) |

---

## What a job gets

The playbook always gets the values under the name the form gives the credential: `{{ snow.host }}` in the example. The type can add three more things:

| Part | What it gives | Runners |
|---|---|---|
| `extra_vars` | Variables of the playbook | All |
| `env` | Variables of the playbook's environment | AnsibleForms only |
| `file` | Files, private to the job and removed when it ends | AnsibleForms only |

In their texts `{{ host }}` is the value of a field, and `{{ tower.filename }}` the path of the file, or `{{ tower.filename.ca }}` for the one of `template.ca`. A file may name another file's path. On an AWX, Semaphore, Rundeck or Jenkins runner the job runs without the environment variables and the files, and its output says so.

---

## Good to know

These rules keep a job from running with the wrong login:

- **Secrets**: secret fields are stored encrypted, never shown again, and masked in the job's output, whatever their name.
- **A type in use** cannot be renamed nor removed, and its repository cannot be deleted or turned off.
- **A job stops** with the reason when the type is gone, a required field has no value, or two of its credentials set the same variable to different values.
- **Refused variables**: a type cannot set those that change how the playbook or the app runs, such as `PATH`, `LD_*`, `PYTHON*`, `ANSIBLE_*` or the app's own.
- **Types from AWX**: filters and `{% if %}` are not supported; a type that has them is refused with a message.
- **Secret stores**: a custom credential keeps its own values, it does not read them from a [secret store](../secret-stores/).
- **An older runner**, before 7.15.0, refuses only the jobs that need environment variables or files.
- **A lost runner**: when you resume a playbook whose runner was lost, its files are made again at new paths. Use the variable of the type each time, not a copy of the path kept with `set_fact`.
{% endraw %}
