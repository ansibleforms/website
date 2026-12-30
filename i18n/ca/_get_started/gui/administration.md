---
layout: default
title: "Administració"
parent: "Recorregut per la interfície"
nav_order: 3
redirect_from:
  - /gui/settings.html
  - /gui/ldap-configuration.html
  - /gui/credential-manager.html
  - /gui/backups.html
  - /gui/restore.html
  - /gui/server-log.html
  - /gui/swagger-interface.html
translated_from: 120b2a044c778930b1824d35300274ebde044579
---

# Administració
{: .no_toc }

El menú Configuració: el sistema, la seva aparença, l'accés i les connexions, i les pàgines d'observabilitat
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## El menú Configuració

**Configuració** a la capçalera obre les pàgines d'administració, agrupades al menú de l'esquerra a **Sistema**, **Aparença**, **Accés** i **Connexions**. Cada entrada només es mostra a un usuari amb l'opció de rol que necessita la seva pàgina: `allowBackupOps` per a **Còpies de seguretat** i `showSettings` per a totes les altres pàgines. Des de la 7.3.0, tres opcions n'obren una part sense la resta:

| Opció de rol | Obre |
|---|---|
| `showAppearanceSettings` | Les pàgines d'**Aparença** |
| `showAccessSettings` | Les pàgines de **Accés**, excepte **LDAP**, **SSO** i **Credencials**, des de la 7.13.0; només es pot canviar el que no té més permisos que el mateix usuari |
| `showConnectionsSettings` | Les pàgines de **Connexions**, excepte **Syslog** i **Traces**, i **Credencials** (a **Accés** des de la 7.15.0), **SSH**, **Assistent de xat** i **MCP** (a **Sistema** des de la 7.14.0); els repositoris, els magatzems de secrets i les credencials protegides només els pot canviar un administrador |

Consulta [Rols](../repositories/role-options.html) per veure les opcions de rol.

---

## Llistes i pàgines de registre

Des de la 7.3.0, les llistes de configuració i les pàgines de cada registre comparteixen un mateix disseny, amb els controls en una fila pròpia sota el títol:

| Part | Com funciona |
|---|---|
| Quadre de cerca | El primer d'aquesta fila a totes les pàgines de configuració i de registre. Una paraula filtra totes les pestanyes alhora: els camps, les files o les línies que coincideixen es mostren sota el nom de la seva pestanya |
| Mida de pàgina | Una taula mostra tantes files com caben a la pantalla fins que es tria una mida de pàgina: 10, 20, 50 o 100 |
| Columnes | Totes les columnes amb nom es poden ordenar, i una cel·la buida mostra `–`. Arrossega la línia de la dreta de la capçalera d'una columna per canviar-ne l'amplada, des de la 7.1.0; un doble clic li torna l'amplada pròpia |
| Botó **Columnes** | Mostra o amaga columnes. **Desa com a predefinició** conserva la tria amb un nom, en aquest navegador |
| **Exporta a CSV** | Desa les files marcades, o totes les que conserva la cerca quan no n'hi ha cap de marcada, amb totes les seves columnes |
| Caselles | Les files només en tenen on es pot fer alguna cosa amb les files marcades, i el menú de la fila (⋮) ofereix la mateixa acció |
| Menú de la fila | Etiquetes curtes, com ara **Edita** i **Suprimeix**. Una llista amb una columna **Activat** la té en primer lloc, i ofereix **Activa** o **Desactiva** al menú de cada fila, segons correspongui |

Les llistes amb una columna **Activat** són els proveïdors d'SSO, els directoris LDAP, els runners, les programacions, els canals de notificació, els servidors syslog, els anuncis, les etiquetes i les versions de l'avís legal, i des de la 7.9.0 els repositoris, els registres d'imatges, les credencials, els magatzems de secrets, les bases de dades i els builders, i des de la 7.13.0 els col·lectors de traces.

---

## Sistema

La mateixa instància: la seva configuració, les seves còpies de seguretat i, des de la 7.14.0, la seva clau SSH, el seu assistent de xat i el seu servidor MCP.

| Pàgina | Per a què serveix |
|---|---|
| **General** | Les variables d'entorn del servidor, en pestanyes, des de la 7.14.0 **Servidor**, **Base de dades**, **Carpetes**, **Retenció**, **Còpies de seguretat**, **Git**, **YTT** i **Registre**. No inclou les que canvia una altra pàgina (**Tasques**, **Seguretat**, **MCP**, **Assistent de xat**, els [processos del sistema](../jobs/system-tasks.html)) ni les que només defineix l'entorn, com ara `OTEL_*`. Consulta [Variables d'entorn](../customization/). |
| **Tasques** | Des de la 7.14.0, com s'executen les tasques i què pot fer un llançament, en pestanyes: **Llançament**, **Sortida**, **Límits**, **Pujades** i **AWX / Ascender**. Fins a la 7.13 aquests ajustos eren a **General**. Consulta [Funcions](../customization/features.html). |
| **Còpies de seguretat** | Fer, restaurar i suprimir còpies de seguretat de la base de dades i les carpetes locals del Dissenyador. Consulta [Còpies de seguretat](../production/backups.html). |
| **SSH** | El parell de claus amb què l'aplicació es connecta a git, i els amfitrions coneguts. A **Connexions** fins a la 7.13. Consulta [SSH](../repositories/authentication.html#ssh-with-the-generated-key). |
| **Seguretat** | Des de la 7.14.0, les regles que protegeixen la instància, en pestanyes: **Inici de sessió**, **Tokens**, **HTTPS**, **Capçaleres** i **Expressions**. Fins a la 7.13 aquests ajustos eren a **General**. Consulta [Variables de seguretat](../customization/security.html). |
| **Assistent de xat** | El proveïdor d'IA de l'assistent de xat. A **Connexions** fins a la 7.13. Consulta [Assistent de xat](../chat/). |
| **MCP** | El servidor MCP per a agents d'IA. A **Connexions** fins a la 7.13. Consulta [MCP](../mcp/). |

![Configuració > General](../assets/screenshots/settings.jpg)

### Còpies de seguretat

La llista de còpies de seguretat, nocturnes i manuals: **Crea una còpia de seguretat** en fa una en aquell moment, i el menú d'una fila té **Obre**, **Baixa**, **Restaura** i **Suprimeix**. Des de la 7.11.0 **Importa una còpia de seguretat** hi afegeix una còpia baixada, d'aquest amfitrió o d'un altre.

![Configuració > Còpies de seguretat](../assets/screenshots/backups.jpg)

### Restaurar

**Restaura** mostra el que conté la còpia de seguretat i després la restaura; **Crea una còpia de seguretat nova abans de restaurar (recomanat)** està marcada per defecte.

![Restaurar una còpia de seguretat](../assets/screenshots/restore.jpg)

---

## Aparença

Com es veu la instància per a tothom, i els missatges que mostra.

| Pàgina | Per a què serveix |
|---|---|
| **Valors predeterminats** | El tema, l'idioma, la vista de formularis, la zona horària, el format de data i l'amplada del menú dels usuaris que no n'han triat cap. Consulta [Valors predeterminats](../appearance.html#defaults). |
| **Marca** | Des de la 7.12.0, una pàgina amb tres pestanyes: el [nom](../appearance.html#name) de l'aplicació, el [logotip](../appearance.html#logo) de la capçalera i la [icona](../appearance.html#icon) de la pestanya del navegador. |
| **Enllaços** | L'enllaç al Dissenyador i, des de la 7.14.0, el d'Observabilitat, i els teus propis enllaços i menús a la capçalera. Consulta [Enllaços](../appearance.html#links). |
| **Etiquetes** | Etiquetes al costat del logotip, com ara PRODUCTION i EU. Consulta [Etiquetes](../appearance.html#labels). |
| **Anuncis** | Missatges sota la capçalera, cadascun des del seu inici fins al seu final. Consulta [Anuncis](../announcements.html). |

---

## Accés

Qui pot iniciar sessió, i què pot fer un cop dins.

| Pàgina | Per a què serveix |
|---|---|
| **Avís legal** | Condicions que cada usuari accepta una vegada, i qui ha acceptat quina versió. Consulta [Avís legal](../disclaimer.html). |
| **Credencials** | Els comptes i els secrets que fan servir els formularis, els playbooks i les connexions. A **Connexions** fins a la 7.14. Consulta [Credencials](../credentials.html). |
| **Usuaris** | Els usuaris locals, i els de LDAP i d'inici de sessió únic. Consulta [Usuaris i grups](../users-and-groups.html). |
| **Grups** | Els grups locals, i els de LDAP i d'inici de sessió únic. Consulta [Usuaris i grups](../users-and-groups/local-group.html). |
| **Rols** | Els rols: qui els té i què permeten. Consulta [Rols](../repositories/roles.html). |
| **Delegacions** | Qui aprova en nom de qui mentre és fora, des de la 7.12.0. Consulta [Gestionar les delegacions](../profile/approvals/managing.html). |
| **LDAP** | Inici de sessió amb un directori LDAP o Active Directory. Consulta [LDAP](../authentication/ldap.html). |
| **SSO** | Inici de sessió únic amb proveïdors d'Entra ID o OpenID Connect. Consulta [Autenticació](../authentication/). |

![Accés > LDAP, el directori principal](../assets/screenshots/ldap.jpg)

![Accés > Credencials, la pestanya Accés d'una credencial](../assets/screenshots/credentials.jpg)

---

## Connexions

Els sistemes als quals accedeix AnsibleForms, i amb què hi inicia sessió.

| Pàgina | Per a què serveix |
|---|---|
| **Repositoris** | Els repositoris git d'on venen els formularis i els playbooks. Consulta [Repositoris git](../repositories/). |
| **Registres** | Els registres de contenidors als quals es pugen els entorns d'execució, des de la 7.9.0. Consulta [Registres](../registries.html). |
| **Magatzems de secrets** | HashiCorp Vault i CyberArk, d'on es poden llegir les credencials. Consulta [Magatzems de secrets](../secret-stores/). |
| **Bases de dades** | Les bases de dades que consulten els formularis, cadascuna amb la seva credencial. Consulta [Bases de dades](../databases.html). |
| **Runners** | On s'executen les tasques: runners d'AnsibleForms per als playbooks, i AWX i similars per a les plantilles. Consulta [runners](../runners.html). |
| **Builders** | Els builders que compilen les imatges dels entorns d'execució, des de la 7.9.0. Consulta [Builder d'AnsibleForms](../rte/builder.html). La pestanya **Configuració** de cada builder en defineix el **Màxim de compilacions simultànies**. |
| **Notificacions** | Servidors SMTP, Slack, Microsoft Teams, Telegram i webhooks. Consulta [Canals de notificació](../notification-channels.html). |
| **Syslog** | Servidors syslog que reben el registre del servidor, el registre d'auditoria o tots dos. Consulta [Syslog](../production/logs.html#syslog). |
| **Traces** | Els col·lectors als quals s'envia la traça d'OpenTelemetry de cada job, des de la 7.13.0. Consulta [Traces](../production/tracing.html). |

---

## Observabilitat

Com va la instància i què hi ha passat, a **Observabilitat** a la capçalera des de la 7.13.0. Les pàgines de sota són les de la 7.14.0; consulta [Les pàgines d'observabilitat](../observability/).

| Pàgina | Què mostra |
|---|---|
| [**Resum**](../observability/summary.html) | Què requereix atenció, les tasques d'un període i el sistema d'un cop d'ull |
| [**Tasques**](../observability/jobs.html) | Les tasques programades, en execució i en espera ara, i les que han acabat en un període |
| [**Topologia**](../observability/topology.html) | Els nodes controladors, els runners i els builders, i com està connectat cadascun |
| [**Estat**](../observability/status.html) | La salut de la instància i dels sistemes dels quals depèn |
| [**Anàlisi**](../observability/insights.html) | **Execucions de formularis**, **Canvis als hosts**, **Errors als hosts** i **Aprovacions**: com han anat els últims dies |
| [**Recursos**](../observability/resources.html) | **Còmput**, **Memòria**, **Xarxa** i **Emmagatzematge**: què fa servir el servidor |
| [**Connexions**](../observability/connections.html) | **Repositoris**, **Runners**, **Builders** i **Notificacions**: si funcionen i si donen l'abast |
| [**Registre d'auditoria**](../observability/audit-log.html) | Qui ha canviat què, i si estava permès |
| [**Registre del servidor**](../production/logs.html) | El registre propi del servidor, per resoldre problemes |

### Registre del servidor

Les línies del registre del període triat al costat del títol, avui quan s'obre, les més noves primer i seguides a mesura que s'escriuen. Unes targetes i un gràfic compten els errors i les advertències, i un clic en un dia del gràfic mostra només aquell dia. El quadre de cerca troba un text a les línies, i **Exporta a CSV** desa les que troba. Consulta [La pàgina Registre del servidor](../production/logs.html#the-server-log-page).

![Observabilitat > Registre del servidor](../assets/screenshots/logs.jpg)

---

## Documentació de l'API

**Documentació de l'API** al menú d'ajuda (el signe d'interrogació de la capçalera) enllaça a la interfície Swagger de l'API REST a `/api/v2/docs`. Consulta [API](../api/).

![Interfície Swagger](../assets/screenshots/swagger.jpg)
