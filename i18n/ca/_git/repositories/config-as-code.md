---
layout: default
title: "Configuració a git"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /config/
translated_from: 862f2f12fa5c02788878f9cc8411e025cfd0ee3b
---

# Configuració a git
{: .no_toc }

Cada ajust guardat en un repositori git, llegit i escrit en tots dos sentits
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per als administradors que volen els ajustos, els usuaris i les connexions d'AnsibleForms revisats i versionats a git, des de la 7.8.0.

---

## Els tipus d'ús

El pas **Ús** d'un repositori, al seu assistent i a la pestanya **Ús** de la seva pàgina, indica què n'agafa l'aplicació. Els tipus s'agrupen sota sis encapçalaments, cadascun amb el nombre de tipus que conté, per exemple **Dissenyador (8)**. Cada tipus té la seva pròpia casella i una línia curta que diu què hi conté el repositori; la casella d'un encapçalament marca o desmarca tots els tipus d'aquest encapçalament que es poden marcar.

| Encapçalament | Tipus d'ús (indicador) |
|---|---|
| **Dissenyador** | **Categories** (`use_for_categories`), **Constants** (`use_for_constants`), **Formularis** (`use_for_forms`), **Inventaris** (`use_for_inventories`), **Playbooks** (`use_for_playbooks`), **Workflows** (`use_for_workflows`), **Entorns d'execució** (`use_for_rte`, des de la 7.9.0), **Tipus de credencial** (`use_for_credential_types`, des de la 7.15.0) |
| **Tasques** | **Programacions** (`use_for_schedules`) |
| **Sistema** | **General** (`use_for_general`, que inclou també els ajustos de les pàgines **Tasques** i **Seguretat**) i, a **Connexions** fins a la 7.13, **SSH** (`use_for_ssh`), **Assistent de xat** (`use_for_chat_assistant`) i **MCP** (`use_for_mcp`) |
| **Aparença** | **Valors predeterminats** (`use_for_defaults`), **Logotip** (`use_for_logo`), **Icona** (`use_for_icon`), **Nom** (`use_for_name`), **Enllaços** (`use_for_links`), **Etiquetes** (`use_for_labels`), **Anuncis** (`use_for_announcements`) |
| **Accés** | **Avís legal** (`use_for_disclaimer`), **Usuaris** (`use_for_users`), **Grups** (`use_for_groups`), **Rols** (`use_for_roles`), **Delegacions** (`use_for_delegations`, des de la 7.12.0), **LDAP** (`use_for_ldap`), **SSO** (`use_for_sso`) |
| **Connexions** | **Repositoris** (`use_for_repositories`), **Credencials** (`use_for_credentials`), **Magatzems de secrets** (`use_for_secret_stores`), **Registres** (`use_for_registries`, des de la 7.9.0), **Bases de dades** (`use_for_databases`), **Runners** (`use_for_runners`), **Notificacions** (`use_for_notifications`), **Syslog** (`use_for_syslog`), **Traces** (`use_for_tracing`, des de la 7.13.0) |

**Formularis**, **Tipus de credencial**, **Inventaris**, **Playbooks**, **Workflows** i **Entorns d'execució** es poden marcar en diversos repositoris. Un formulari executa els playbooks del primer repositori de **Playbooks**, tret que n'anomeni un de propi amb `playbookRepository`. Cadascun dels altres tipus pertany a un repositori com a màxim, i l'API i el config seed en rebutgen un segon. Un tipus que té un altre repositori es mostra marcat en gris i desactivat, amb un tooltip que anomena aquest repositori: `Already managed by the "platform" repository`.

Activar o desactivar un tipus d'ús és un canvi només per a administradors, com ho són l'**URI** i la **Branca** (vegeu [Qui pot canviar un repositori](adding.html#who-may-change-a-repository)).

---

## On els guarda un repositori

Un repositori conté un tipus en qualsevol fitxer YAML, amb qualsevol nom i a qualsevol carpeta: la clau de nivell superior del fitxer diu quin tipus conté. Aquesta clau és `controller_` i la clau del tipus: `controller_credentials:`, `controller_roles:`, `controller_defaults:`. Només els entorns d'execució en tenen una altra, `runner_execution_environments:`. S'examinen tots els fitxers `.yaml` o `.yml` del repositori, a qualsevol profunditat, excepte els fitxers i les carpetes ocults. Un fitxer pot contenir diversos tipus, i un tipus es pot repartir en molts fitxers.

| Clau | Conté |
|---|---|
| `controller_general:`, `controller_mcp:`, `controller_ssh:`, `controller_chat_assistant:`, `controller_defaults:`, `controller_logo:`, `controller_icon:`, `controller_name:`, `controller_links:` | un mapa, per al que l'aplicació només en té un; el dona un fitxer com a màxim |
| `controller_users:` | una llista d'usuaris, cadascun identificat pel seu `type` (local si s'omet) i el seu `username` |
| `controller_disclaimer:` | una llista de versions, cadascuna identificada per la seva `version` |
| `controller_approval_delegations:` | una llista de delegacions, cadascuna identificada pel seu `user` i el seu `start` |
| `controller_roles:`, `controller_categories:`, `controller_constants:` | els rols i les categories com a llistes, les constants com un sol mapa: vegeu [Rols](roles.html), [Categories](categories.html), [Constants](constants.html) |
| `runner_execution_environments:` | una llista d'[entorns d'execució](../rte/designer.html), cadascun identificat pel seu `name`, únic entre tots els repositoris (`runner_rte:` abans de la 7.10.0, que encara es llegeix) |
| `controller_credential_types:` | una llista de [tipus de credencial personalitzats](../credentials/custom-types.html), cadascun trobat pel seu `name`, únic entre els repositoris; des de la 7.15.0 |
| qualsevol altra clau `controller_` | una llista d'entrades, cadascuna identificada pel seu `name` |

Un objecte s'identifica pel seu nom dins del seu tipus, mai pel seu fitxer: una entrada moguda a un altre fitxer conserva el seu objecte. Una clau simple (`credentials:`, el `roles:` d'un fitxer de requisits de Galaxy, el `labels:` d'un fitxer de variables) no és de cap tipus, i l'aplicació mai no la llegeix ni l'escriu. Un formulari mai no és el fitxer d'un tipus, i una clau d'un tipus per al qual no es fa servir el repositori es deixa tal com és, amb una indicació a la sortida del pull.

### Rols, categories i constants

Cadascun dels tres és un tipus d'ús propi, que té com a màxim un repositori, i té la seva pròpia pàgina: [Rols](roles.html), [Categories](categories.html) i [Constants](constants.html).

Cadascun es llegeix dels fitxers del seu repositori que donen la seva clau al nivell superior, amb qualsevol nom i a qualsevol carpeta; un fitxer pot donar-ne tots tres. Cadascun pot repartir-se en diversos fitxers, amb cada rol, categoria o constant donat una sola vegada: el Dissenyador mostra els fitxers de les categories i de les constants al costat dels seus editors, on pots afegir una carpeta o un fitxer i suprimir-ne un. Una clau que no conté cap repositori es queda en local, en fitxers de la seva carpeta local: [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) o [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH). Les que `config.yaml` encara conté, obsolet des de la 7.11.0, s'hi mouen en arrencar.

{: .note }
> El fitxer combinat d'abans d'un repositori, amb claus simples `roles:`, `categories:` i `constants:`, encara es llegeix a la 7.x per a una clau que cap fitxer no dona: obsolet des de la 7.8.0 i ja no es llegeix a la 8.0, com indiquen el registre del servidor, la sortida del pull i la pàgina del repositori. Mou cada clau a un fitxer propi, per exemple `roles.yaml` amb `controller_roles:`. Des de la 7.9.0 la configuració base passa les seves categories i constants a les seves carpetes locals en arrencar, i conserva els rols que cap repositori no conté.

L'interruptor **Utilitzar per a la configuració ?** d'abans ha desaparegut: una instància actualitzada dona **Rols**, **Categories** i **Constants** al repositori que el tenia. El config seed, les entrades `controller_repositories:` d'un repositori i l'API encara accepten `use_for_config` com a àlies obsolet dels tres, amb un avís.

---

## En tots dos sentits: git i l'aplicació

Un repositori que es fa servir per a un tipus es manté sincronitzat amb l'aplicació en tots dos sentits, i la base de dades de l'aplicació continua sent el que s'executa.

| Sentit | Què passa |
|---|---|
| De git a l'aplicació | Després de cada pull, clonatge o restabliment del repositori, i quan el servidor arrenca, se'n llegeixen els fitxers: un nom nou crea un objecte, una entrada canviada el canvia, una entrada eliminada l'elimina. Després d'un restabliment, en canvi, un objecte sense entrada es conserva a l'aplicació, desvinculat del repositori |
| De l'aplicació a git | Un desament a l'aplicació s'escriu de tornada al fitxer de l'entrada: només els camps que ha canviat, conservant els comentaris del fitxer, les altres claus i les altres entrades. Un objecte nou va al final del primer fitxer que dona la clau del tipus, o si no a un fitxer amb el nom del tipus a l'arrel (`credentials.yaml`, `delegations.yaml`), que es crea; una supressió n'elimina l'entrada. Queda a l'espera del **Push** del repositori |

El que una entrada omet, o elimina expressament, segueix dues regles, a banda dels rols, les categories i els entorns d'execució:

- **Una clau eliminada** d'una entrada d'una llista torna al valor que rep un objecte nou; només es conserva un secret. En un tipus que és un sol mapa, com ara `controller_defaults:`, el que el fitxer omet es queda com ho té l'aplicació.
- **`state: absent`** en una entrada d'una llista n'elimina l'objecte, com ho fa eliminar l'entrada, també després d'un restabliment. El config seed no l'accepta.

Algunes entrades no s'apliquen tal com són, i la sortida del pull ho diu:

| Entrada | Què passa |
|---|---|
| No és vàlida | Només es rebutja aquesta, amb el seu lloc i el motiu; l'objecte del seu nom queda com estava, i les altres entrades s'apliquen |
| Dues amb el mateix nom | Es rebutgen totes dues, i s'indiquen tots dos llocs |
| Anomena un objecte que encara no hi és, com un runner la seva credencial | Espera, i es torna a llegir quan es fa el pull següent d'aquell tipus |
| S'ha eliminat, mentre alguna cosa encara fa servir el seu objecte | Es rebutja: l'objecte es conserva fins que res no el fa servir |
| S'ha reanomenat a git | Se segueix quan un nom desapareix d'un fitxer i hi apareix un sol nom nou, amb la resta sense canvis: l'objecte conserva els seus secrets i el que el fa servir |
| També la declara el [config seed](../seed/) | No s'aplica: l'objecte del seed, o el camp de la pàgina que declara, continua sent del seed |

### Activar o desactivar un ús

Desar un repositori amb un tipus activat o desactivat pregunta primer què cal fer, i mostra què farà el canvi.

| Canvi | Pregunta | Què fa |
|---|---|---|
| Activar | **Activar Credencials**: `Fer servir platform per a Credencials?` | Es fa pull del repositori i se'n llegeixen les entrades; git guanya en un nom que tenen tots dos; els altres objectes de l'aplicació s'escriuen al repositori, a l'espera del **Push**, sense els seus secrets |
| Desactivar | **Desactivar Credencials**: `Deixar de fer servir platform per a Credencials?` | Es fa pull del repositori una vegada més i després se'n desvinculen els objectes: es queden a l'aplicació tal com són, i els fitxers de git no es toquen |
| Diversos | **Canviar l'ús**: `Canviar per a què es fa servir platform?` | Una sola pregunta, amb una secció per tipus, confirmada amb **Desar l'ús** |

La pregunta també llista el que es queda a l'aplicació: els objectes del config seed, els runners que [s'han registrat ells mateixos](../runners/list.html#registration-in-database-mode) en mode database i els que esperen aprovació. Després, un missatge diu què ha agafat cada tipus, per exemple `Credencials: 2 llegits dels seus fitxers, 3 escrits al repositori (a l'espera del Push), 1 substituïts per git, 0 conservats en aquesta aplicació.`

### Què diu la sortida del pull

El **Mostra la sortida de l'últim pull** del repositori conté una línia per tipus després de la sortida de git mateix.

```
Credentials: 1 created, 2 updated, 0 deleted, 5 unchanged, 1 refused
Refused connections.yaml#ops-api: password must be an ${ENV} reference: a secret is never written plain in git
Renamed prod-db to main-db (its secrets kept)
Not in git, their secrets kept from the database: smtp-login
Waiting runners.yaml#rte-lab: waits for the credential 'rte-lab' (credential), not there yet (read again when it is pulled)
```

Un objecte guardat en un repositori mostra **Repositori: platform** a la seva pàgina (el nom del seu repositori), amb el fitxer de la seva entrada al tooltip. Desar-lo escriu aquest fitxer, i el **Push** del repositori l'envia a git.

---

## Secrets

Git mai no conté un secret en clar: un camp secret d'una entrada és només una referència `${ENV}`, resolta des de l'entorn. Les contrasenyes, els tokens, els client secrets i les claus s'escriuen com a `${SEED_RTE_TOKEN}`, igual que al [config seed](../seed/). Una entrada amb un secret en clar, o que anomena una variable no definida, es rebutja i s'anomena a la sortida del pull; el mateix passa amb una variable del servidor mateix (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …). Un secret omès en una entrada conserva el de la base de dades de l'aplicació, i l'aplicació escriu els seus propis objectes a git sense els seus secrets.

Un secret escrit a l'aplicació per a un objecte l'entrada del qual el dona com a referència `${ENV}` es rebutja: canvia la variable, o l'entrada a git. Com es defineixen les variables a cada plataforma s'explica a [Secrets des de l'entorn](../secrets-from-the-environment.html).

---

## El dissenyador i aquests fitxers

El dissenyador es manté fora dels fitxers dels tipus d'ús, així que editar un formulari mai no canvia un ajust. Mai no llista, llegeix, escriu ni suprimeix un fitxer que dona la clau d'un tipus que conté el seu repositori, ni les imatges que anomena aquest fitxer. També es nega a escriure un fitxer el contingut del qual donaria la clau d'un tipus, i la càrrega de formularis mai no llegeix aquest fitxer com a formulari.

---

## Cada tipus, amb un exemple

Les entrades de cada tipus són en el format del config seed, així que un element del seed i una entrada de repositori són intercanviables. [Tots els tipus, amb un exemple](config-types.html) mostra el YAML de cadascun:

- [Categories, constants i rols](config-types.html#categories-constants-and-roles){: #categories-constants-and-roles}
- [Entorns d'execució](config-types.html#execution-environments){: #execution-environments}
- [Programacions](config-types.html#schedules){: #schedules}
- [General](config-types.html#general){: #general}
- [Valors predeterminats, logotip, icona, nom i enllaços](config-types.html#defaults-logo-icon-name-and-links){: #defaults-logo-icon-name-and-links}
- [Etiquetes i anuncis](config-types.html#labels-and-announcements){: #labels-and-announcements}
- [Avís legal](config-types.html#disclaimer){: #disclaimer}
- [Usuaris i grups](config-types.html#users-and-groups){: #users-and-groups}
- [Delegacions d'aprovació](config-types.html#approval-delegations){: #approval-delegations}
- [LDAP i SSO](config-types.html#ldap-and-sso){: #ldap-and-sso}
- [Repositoris](config-types.html#repositories){: #repositories}
- [Credencials, magatzems de secrets i bases de dades](config-types.html#credentials-secret-stores-and-databases){: #credentials-secret-stores-and-databases}
- [Registres d'imatges](config-types.html#registries){: #registries}
- [Runners](config-types.html#runners){: #runners}
- [Desactivats](config-types.html#turned-off){: #turned-off}
- [SSH](config-types.html#ssh){: #ssh}
- [Notificacions i syslog](config-types.html#notifications-and-syslog){: #notifications-and-syslog}
- [Assistent de xat i MCP](config-types.html#chat-assistant-and-mcp){: #chat-assistant-and-mcp}
