---
layout: default
title: "Sense contenidor"
parent: "Secrets des de l'entorn"
nav_order: 4
translated_from: b467281525878a3c52b54d2c8228a67c18346e6b
---

# Sense contenidor
{: .no_toc }

La instal·lació nativa, un servei propi, o un shell
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: un servidor que s'executa com a procés propi rep les variables del seu servei, o del shell que l'inicia.

---

## La instal·lació nativa

La [instal·lació nativa](../installation/native.html) executa l'aplicació com a servei de systemd amb els ajustos d'`app.env`. Afegeix-hi les variables i reinicia el servei:

```bash
sudo systemctl restart ansibleforms
```

---

## Un servei propi

En una unitat que has escrit tu, guarda els secrets en un fitxer que només pugui llegir root:

```ini
[Service]
EnvironmentFile=/etc/ansibleforms/secrets.env
```

---

## Des d'un shell

Quan inicies el servidor [des del codi font](../installation/from-source.html), exporta primer la variable:

```bash
export LDAP_BIND_PASSWORD='<password>'
npm start
```
