---
layout: default
title: In the Designer
parent: Execution environments
nav_order: 2
---

# Execution environments in the Designer
{: .no_toc }

Define an execution environment in the Designer, keep it in git, build it
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For form authors and administrators: describe the image your playbooks need, and let a builder build it, from 7.9.0.

---

## Build it in the Designer

From 7.9.0 you describe an execution environment in the Designer; a [builder](builder.html) builds its image, pushes and signs it.

1. Give a repository the **Execution environments** usage (**Settings > Connections > Repositories**); it holds the definitions.
2. Open the Designer's **Execution environments**, click **New execution environment**, name it, and fill it in on **Visual** or **YAML**.
3. **Save**, then **Push** to commit it to the repository, and **Build**: the build is a job on the **Jobs** page, its log live.

Every execution environment is built from `ansibleforms-rte-base` of the app's release, so one tagged `app` whose image was built for an older release is listed in a notice above the editor, with **Rebuild**. **Build** needs a builder that is online, and turns orange when the definition changed since its last good build.

A form runs its jobs in an execution environment with a successful build by naming it, `executionEnvironment: rte-netapp`, on a runner that runs each job in a container of its own (see [Its execution environment](../forms/ansible.html#its-execution-environment)). It finds the image through the job of the last good build, which from 7.14.0 is [kept](../jobs/cleanup.html#job-retention) as long as the environment exists.

---

## The definition

Each execution environment is a folder of its own in the repository, named after it, that holds only its definition:

```text
execution_environments/
  rte-netapp/
    execution_environment.yaml
```

Its `execution_environment.yaml` lists what goes into the image, under `runner_execution_environments:`:

```yaml
runner_execution_environments:
  - name: rte-netapp
    description: NetApp playbooks of the storage team
    arch: all
    python: "3.15"
    ansible_core: "2.22"
    ansible_collections:
      - name: netapp.ontap
        version: 23.1.0
    python_packages:
      - netapp-lib
    os_packages:
      - sshpass
    registry:
      name: ghcr
      path: af/rte-netapp
      tag: app
    sbom: true
    sign:
      credential: cosign-key
```

Every key but the name can be left out, though a build needs a `registry`; the **YAML** tab's toolbar sets each part in a dialog.

Before 7.10.0 the key was `runner_rte:`, and it is still read: the Designer renames it when it saves an entry of the file. Before 7.11.0 the file was named `rte.yaml`, which is read as well.

| Key | What it is |
|---|---|
| `name` | The execution environment's name, its folder's and its image's: lower case letters, digits, dots, dashes and underscores |
| `arch` | `all`, one image for amd64 and arm64 as the published ones, or `amd64` or `arm64` alone; `all` when left out. An architecture other than the builder host's needs [QEMU on that host](builder/architectures.html) |
| `python` | The python the image runs, from 3.11 to 3.15; 3.15 when left out |
| `ansible_core` | An ansible-core release (`2.22`) or version (`2.22.0`) that runs on that python; the newest one that does when left out |
| `ansible_collections` | The collections, each its `name` (namespace.name), an optional `version`, the latest when left out, and an optional `source`, the Galaxy server it comes from. What each collection needs itself, its `requirements.txt` and `bindep.txt` (or its `meta/execution-environment.yml`), is installed with it, as ansible-builder does |
| `python_packages` | Python packages, as lines of a `requirements.txt`; a line that starts with `-`, an option such as `-r` or `--index-url`, is refused |
| `os_packages` | Debian 13 (trixie) packages |
| `registry` | `name`: a registry of [Connections > Registries](../registries.html), which holds its address, its TLS check and its login; `path`: the image's path in it, its name when left out; `tag`: `app`, the app's release (`7.9.0`), so a rebuild follows each upgrade, or a tag of your own |
| `sbom` | Pushes a software bill of materials with the image; on when left out, `false` for none |
| `sign` | `credential`: a **Signing key** credential, with which the builder signs the image with cosign 3; check it with cosign 3's `cosign verify --key <public key>` (cosign 2 does not read its signatures) |

The Dockerfile, `ansible.cfg` and the requirements files are written again for every build, from the definition and the app's release, so they never go stale in the repository. The **Files** tab shows them as the builder gets them.

---

## The Execution environments section

The section has the Designer's file explorer and editor, as the others have. The explorer lists each definition, with **New execution environment** in its header. The **Visual** tab shows the **Base image** the execution environment is built on, the **YAML** tab has the text editor's buttons, and **Validate** checks the YAML that is open. The toolbar's **Import** adds the definitions of a YAML file. The history of an execution environment is the git history of its file, each version showing its entry (see [The Designer](../designer/)).

Two [role options](../repositories/role-options.html) say who may change and build them: `allowRteDesign`, on by default, edits the definitions, and `allowRteBuild`, an admin's by default, builds them. Without the first the section is read only.
