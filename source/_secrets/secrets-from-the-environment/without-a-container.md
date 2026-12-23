---
layout: default
title: Without a container
parent: Secrets from the environment
nav_order: 4
---

# Without a container
{: .no_toc }

The native installation, a service of your own, or a shell
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: a server that runs as a process of its own gets its variables from its service, or from the shell that starts it.

---

## The native installation

The [native installation](../installation/native.html) runs the app as a systemd service with the settings of `app.env`. Add the variables there and restart the service:

```bash
sudo systemctl restart ansibleforms
```

---

## A service of your own

In a unit you wrote, keep the secrets in a file that only root can read:

```ini
[Service]
EnvironmentFile=/etc/ansibleforms/secrets.env
```

---

## From a shell

When you start the server [from source](../installation/from-source.html), export the variable first:

```bash
export LDAP_BIND_PASSWORD='<password>'
npm start
```
