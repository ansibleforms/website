---
layout: default
title: "Senza container"
parent: "Segreti dall'ambiente"
nav_order: 4
translated_from: b467281525878a3c52b54d2c8228a67c18346e6b
---

# Senza container
{: .no_toc }

L'installazione nativa, un servizio tuo, o una shell
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: un server che gira come processo a sé riceve le sue variabili dal suo servizio, o dalla shell che lo avvia.

---

## L'installazione nativa

L'[installazione nativa](../installation/native.html) esegue l'app come servizio systemd con le impostazioni di `app.env`. Aggiungi lì le variabili e riavvia il servizio:

```bash
sudo systemctl restart ansibleforms
```

---

## Un servizio tuo

In una unit scritta da te, tieni i segreti in un file che solo root può leggere:

```ini
[Service]
EnvironmentFile=/etc/ansibleforms/secrets.env
```

---

## Da una shell

Quando avvii il server [dal codice sorgente](../installation/from-source.html), esporta prima la variabile:

```bash
export LDAP_BIND_PASSWORD='<password>'
npm start
```
