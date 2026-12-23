---
layout: default
title: "Sans conteneur"
parent: "Secrets depuis l'environnement"
nav_order: 4
translated_from: b467281525878a3c52b54d2c8228a67c18346e6b
---

# Sans conteneur
{: .no_toc }

L'installation native, un service à vous, ou un shell
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : un serveur qui tourne comme un processus à part reçoit ses variables de son service, ou du shell qui le démarre.

---

## L'installation native

L'[installation native](../installation/native.html) fait tourner l'application comme un service systemd avec les paramètres de `app.env`. Ajoutez-y les variables et redémarrez le service :

```bash
sudo systemctl restart ansibleforms
```

---

## Un service à vous

Dans une unité que vous avez écrite, gardez les secrets dans un fichier que seul root peut lire :

```ini
[Service]
EnvironmentFile=/etc/ansibleforms/secrets.env
```

---

## Depuis un shell

Quand vous démarrez le serveur [depuis les sources](../installation/from-source.html), exportez d'abord la variable :

```bash
export LDAP_BIND_PASSWORD='<password>'
npm start
```
