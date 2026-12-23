---
layout: default
title: "Zonder container"
parent: "Geheimen uit de omgeving"
nav_order: 4
translated_from: b467281525878a3c52b54d2c8228a67c18346e6b
---

# Zonder container
{: .no_toc }

De native installatie, een eigen service of een shell
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: een server die als eigen proces draait, krijgt zijn variabelen van zijn service, of van de shell die hem start.

---

## De native installatie

De [native installatie](../installation/native.html) draait de app als een systemd-service met de instellingen uit `app.env`. Voeg de variabelen daar toe en herstart de service:

```bash
sudo systemctl restart ansibleforms
```

---

## Een eigen service

In een unit die je zelf hebt geschreven, bewaar je de geheimen in een bestand dat alleen root kan lezen:

```ini
[Service]
EnvironmentFile=/etc/ansibleforms/secrets.env
```

---

## Vanuit een shell

Als je de server [vanuit de broncode](../installation/from-source.html) start, exporteer je eerst de variabele:

```bash
export LDAP_BIND_PASSWORD='<password>'
npm start
```
