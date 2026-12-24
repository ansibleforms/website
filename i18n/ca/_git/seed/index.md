---
layout: default
title: "Config seed"
nav_order: 3
has_children: true
has_toc: false
permalink: /seed/
translated_from: 30d1b52308c10d0861bf393b641f0db56a91ef02
---

# Config seed
{: .no_toc }

Declara els objectes d'administració en un fitxer
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors que aprovisionen des de git: declara els objectes d'administració en un fitxer, perquè una instància es pugui reconstruir sobre una base de dades buida.

---

## Què cobreix

Posa a `CONFIG_SEED_PATH` un fitxer YAML, i AnsibleForms l'aplica en arrencar. El fitxer declara objectes i ajustos que altrament només existeixen a la base de dades:

| Secció             | Què declara                                                                       |
|--------------------|-----------------------------------------------------------------------------------|
| `runners`          | On s'executen les tasques: AnsibleForms, AWX / AAP / Ascender, Semaphore, Rundeck, Jenkins |
| `secret_stores`    | Magatzems de secrets (HashiCorp Vault, ...)                                       |
| `credentials`      | Credencials                                                                       |
| `registries`       | Els registres de contenidors dels entorns d'execució, des de la 7.9.0              |
| `databases`        | Les bases de dades que consulten els formularis, cadascuna amb la seva credencial, des de la 7.5.0 |
| `sso` | Proveïdors SSO: Entra ID, OIDC i, des de la 7.10.0, Autenticació JWT (`oauth2` abans de la 7.8.0) |
| `repositories`     | Repositoris git, i què en llegeix l'aplicació de cadascun                         |
| `syslog`           | Els servidors syslog que reben el registre del servidor i les entrades d'auditoria (`syslog_servers` abans de la 7.8.0) |
| `tracing`          | Els col·lectors als quals s'envia la traça d'OpenTelemetry de cada job, des de la 7.13.0 |
| `notifications`    | Servidors de correu, Slack, Teams, Telegram i webhooks (`notification_channels` abans de la 7.8.0) |
| `labels`           | Les etiquetes al costat del logotip de la capçalera, des de la 7.3.0               |
| `ldap`             | La configuració de LDAP                                                           |
| `settings`         | La URL pública; les seves claus de correu són obsoletes des de la 7.6.0, en favor d'un canal de correu |
| `chat_assistant`   | El proveïdor de models de l'assistent de xat (`chat` abans de la 7.8.0)           |
| `users`            | Usuaris, locals i d'un directori, des de la 7.8.0                                 |
| `groups`           | Grups locals i els seus membres, des de la 7.8.0                                  |
| `approval_delegations` | Qui aprova en nom de qui mentre és fora, des de la 7.12.0 |
| `defaults`         | **Configuració > Aparença > Valors predeterminats**: tema, idioma, zona horària, des de la 7.8.0 |
| `logo`, `icon`     | El logotip i la icona del lloc web, fitxers d'imatge al costat del seed, des de la 7.8.0 |
| `name`             | El nom de l'aplicació, des de la 7.8.0                                            |
| `links`            | Els enllaços de la capçalera, i si es mostra l'enllaç del dissenyador, des de la 7.8.0 |
| `announcements`    | Els anuncis sota la capçalera, des de la 7.8.0                                    |
| `disclaimer`       | Les versions de l'avís legal que accepten els usuaris, des de la 7.8.0            |
| `mcp`              | Els interruptors del servidor MCP, des de la 7.8.0                                |
| `ssh`              | La clau privada SSH de l'aplicació i els seus amfitrions coneguts, des de la 7.8.0 |
| `awx`              | Obsolet des de la 7, eliminat a la 8: fes servir `runners` amb `type: awx`        |

L'[Exemple](example.html) mostra totes les seccions, i [Objectes gestionats](managed-objects.html) fins on és propietari el seed del que declara cadascuna: la majoria de seccions fan que els seus objectes siguin només de lectura a l'aplicació, unes poques només els creen o els canvien.

Un seed escrit abans de la 7 continua funcionant: cada element de la seva secció `awx` s'aplica com un runner de tipus `awx`, i el registre n'avisa a cada aplicació. Mou aquests elements a `runners` amb `type: awx` abans d'actualitzar a la 8.

El seed **no** conté els rols, ni les categories ni les constants: els conté un repositori com a [configuració com a codi](../repositories/config-as-code.html), i si no les seves carpetes locals (`ROLES_PATH`, `CATEGORIES_PATH`, `CONSTANTS_PATH`). Tampoc no conté les programacions, la configuració General ni els entorns d'execució, que només un repositori desa a git. Aquest repositori és un dels objectes que declara el seed, de manera que el seed no pot viure a dins seu.

El primer admin continua venint d'`ADMIN_USERNAME` / `ADMIN_PASSWORD`, i els usuaris de LDAP o SSO del seu directori en iniciar sessió. Des de la 7.8.0 les seccions `users` i `groups` poden afegir usuaris i grups locals, i bloquejar un usuari extern abans que iniciï sessió.

---

## Seccions reanomenades

Des de la 7.8.0 quatre seccions porten el nom de les claus amb què un [repositori git](../repositories/) desa els mateixos objectes, sense `controller_` (`sso:` per a `controller_sso:`):

| Abans de la 7.8.0         | Des de la 7.8.0    |
|---------------------------|--------------------|
| `oauth2:`                 | `sso:`             |
| `syslog_servers:`         | `syslog:`          |
| `notification_channels:`  | `notifications:`   |
| `chat:`                   | `chat_assistant:`  |

Els seus elements no canvien. Els noms antics encara es llegeixen, obsolets des de la 7.8.0 i eliminats a la 8: cadascun que s'aplica registra un avís al registre del servidor, amb el nom nou. Un seed que dona una mateixa secció amb tots dos noms es rebutja. Reanomena-les al fitxer abans d'actualitzar a la 8.

---

## En aquesta secció

Cada tema té la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| [Exemple](example.html) | Un fitxer de seed complet, secció per secció |
| [Objectes gestionats](managed-objects.html) | Com el seed és propietari dels objectes que llista, i com manté els secrets fora |
| [Recàrrega i arrencada](reloading.html) | Canviar el fitxer sense reiniciar, i què passa en arrencar |
| [Kubernetes](kubernetes.html) | Aprovisionar AnsibleForms des d'un ConfigMap i Secrets |
| [Edició i auditoria](environment-and-audit.html) | Bloquejar les pàgines de configuració, i què registra el registre d'auditoria |
