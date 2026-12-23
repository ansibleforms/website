---
layout: default
title: Changing a secret
parent: Secrets from the environment
nav_order: 5
---

# Changing a secret
{: .no_toc }

Give the server a new value, and make it use it
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: the server reads its environment only when it starts, so a new value takes a restart.

---

## The steps

A git repository also takes a pull after the restart:

1. Change the value where it is kept: the secret manager, the `Secret` or the file.
2. [Restart the server](#restarting-the-server).
3. The config seed is applied at the start. For a git repository, use **Pull** on the repository, or wait for its next pull.

---

## Restarting the server

How to restart depends on where the server runs:

| Where | Command |
|---|---|
| Kubernetes | `kubectl rollout restart deployment/<name>` |
| Docker Compose | `docker compose up -d` |
| Docker or Podman | Remove the container and run it again: a restart alone keeps the old variables |
| Native installation | `sudo systemctl restart ansibleforms` |

A `Secret` that changes does not restart the pods that read it as variables, whoever changed it. With several app nodes, restart all of them.
