---
layout: default
title: "Ohne Container"
parent: "Secrets aus der Umgebung"
nav_order: 4
translated_from: b467281525878a3c52b54d2c8228a67c18346e6b
---

# Ohne Container
{: .no_toc }

Die native Installation, ein eigener Dienst oder eine Shell
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Ein Server, der als eigener Prozess läuft, erhält seine Variablen von seinem Dienst oder von der Shell, die ihn startet.

---

## Die native Installation

Die [native Installation](../installation/native.html) betreibt die App als systemd-Dienst mit den Einstellungen aus `app.env`. Fügen Sie die Variablen dort hinzu und starten Sie den Dienst neu:

```bash
sudo systemctl restart ansibleforms
```

---

## Ein eigener Dienst

In einer selbst geschriebenen Unit bewahren Sie die Secrets in einer Datei auf, die nur root lesen kann:

```ini
[Service]
EnvironmentFile=/etc/ansibleforms/secrets.env
```

---

## Aus einer Shell

Wenn Sie den Server [aus dem Quellcode](../installation/from-source.html) starten, exportieren Sie zuerst die Variable:

```bash
export LDAP_BIND_PASSWORD='<password>'
npm start
```
