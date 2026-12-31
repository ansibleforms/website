---
layout: default
title: "Konfiguration in Git"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /config/
translated_from: 862f2f12fa5c02788878f9cc8411e025cfd0ee3b
---

# Konfiguration in Git
{: .no_toc }

Jede Einstellung in einem git-Repository, in beide Richtungen gelesen und geschrieben
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Admins, die die Einstellungen, die Benutzer und die Verbindungen von AnsibleForms in Git geprüft und versioniert haben möchten, seit 7.8.0.

---

## Die Verwendungstypen

Der Schritt **Verwendung** eines Repositorys, in seinem Assistenten und auf dem Tab **Verwendung** seiner Seite, sagt, was die App daraus übernimmt. Die Typen sind unter sechs Überschriften gruppiert, jede mit der Zahl der Typen, die sie enthält, zum Beispiel **Designer (8)**. Jeder Typ hat sein eigenes Kontrollkästchen und eine kurze Zeile, die sagt, was das Repository dafür enthält; das Kästchen einer Überschrift hakt jeden Typ dieser Überschrift an oder ab, der angehakt werden kann.

| Überschrift | Verwendungstypen (Flag) |
|---|---|
| **Designer** | **Kategorien** (`use_for_categories`), **Konstanten** (`use_for_constants`), **Formulare** (`use_for_forms`), **Inventare** (`use_for_inventories`), **Playbooks** (`use_for_playbooks`), **Workflows** (`use_for_workflows`), **Ausführungsumgebungen** (`use_for_rte`, ab 7.9.0), **Anmeldedatentypen** (`use_for_credential_types`, ab 7.15.0) |
| **Jobs** | **Zeitpläne** (`use_for_schedules`) |
| **System** | **Allgemein** (`use_for_general`, wozu auch die Einstellungen der Seiten **Jobs** und **Sicherheit** gehören) und, bis 7.13 unter **Verbindungen**, **SSH** (`use_for_ssh`), **Chat-Assistent** (`use_for_chat_assistant`) und **MCP** (`use_for_mcp`) |
| **Erscheinungsbild** | **Standardwerte** (`use_for_defaults`), **Logo** (`use_for_logo`), **Symbol** (`use_for_icon`), **Name** (`use_for_name`), **Links** (`use_for_links`), **Labels** (`use_for_labels`), **Ankündigungen** (`use_for_announcements`) |
| **Zugriff** | **Haftungsausschluss** (`use_for_disclaimer`), **Benutzer** (`use_for_users`), **Gruppen** (`use_for_groups`), **Rollen** (`use_for_roles`), **Vertretungen** (`use_for_delegations`, ab 7.12.0), **LDAP** (`use_for_ldap`), **SSO** (`use_for_sso`) |
| **Verbindungen** | **Repositories** (`use_for_repositories`), **Anmeldedaten** (`use_for_credentials`), **Secret Stores** (`use_for_secret_stores`), **Registries** (`use_for_registries`, ab 7.9.0), **Datenbanken** (`use_for_databases`), **Runner** (`use_for_runners`), **Benachrichtigungen** (`use_for_notifications`), **Syslog** (`use_for_syslog`), **Tracing** (`use_for_tracing`, ab 7.13.0) |

**Formulare**, **Anmeldedatentypen**, **Inventare**, **Playbooks**, **Workflows** und **Ausführungsumgebungen** dürfen bei mehreren Repositories angehakt sein. Ein Formular führt die Playbooks des ersten **Playbooks**-Repositorys aus, außer es nennt mit `playbookRepository` sein eigenes. Jeder andere Typ gehört höchstens einem Repository, und ein zweites wird von der API und vom Config-Seed abgelehnt. Ein Typ, den ein anderes Repository hält, erscheint grau angehakt und deaktiviert, mit einem Tooltip, der dieses Repository nennt: `Already managed by the "platform" repository`.

Einen Verwendungstyp ein- oder auszuschalten ist allein eine Änderung für Admins, wie die **URI** und der **Branch** (siehe [Wer ein Repository ändern darf](adding.html#who-may-change-a-repository)).

---

## Wo ein Repository sie aufbewahrt

Ein Repository hält einen Typ in einer beliebigen YAML-Datei, mit beliebigem Namen in beliebigem Ordner: Der Schlüssel der obersten Ebene sagt, welchen Typ sie hält. Dieser Schlüssel ist `controller_` und der Schlüssel des Typs: `controller_credentials:`, `controller_roles:`, `controller_defaults:`. Nur die Ausführungsumgebungen haben einen anderen, `runner_execution_environments:`. Jede `.yaml`- oder `.yml`-Datei des Repositorys wird betrachtet, in jeder Tiefe, versteckte Dateien und Ordner ausgenommen. Eine Datei kann mehrere Typen enthalten, und ein Typ kann über viele Dateien verteilt sein.

| Schlüssel | Enthält |
|---|---|
| `controller_general:`, `controller_mcp:`, `controller_ssh:`, `controller_chat_assistant:`, `controller_defaults:`, `controller_logo:`, `controller_icon:`, `controller_name:`, `controller_links:` | eine Map, für das, wovon die App eines hat; höchstens eine Datei liefert sie |
| `controller_users:` | eine Liste von Benutzern, jeder an seinem `type` (lokal, wenn weggelassen) und seinem `username` erkannt |
| `controller_disclaimer:` | eine Liste von Versionen, jede an ihrer `version` erkannt |
| `controller_approval_delegations:` | eine Liste von Vertretungen, jede an ihrem `user` und ihrem `start` erkannt |
| `controller_roles:`, `controller_categories:`, `controller_constants:` | die Rollen und die Kategorien als Listen, die Konstanten als eine Map: siehe [Rollen](roles.html), [Kategorien](categories.html), [Konstanten](constants.html) |
| `runner_execution_environments:` | eine Liste von [Ausführungsumgebungen](../rte/designer.html), jede über ihren `name` gefunden, der über alle Repositories eindeutig ist (`runner_rte:` vor 7.10.0, weiterhin gelesen) |
| `controller_credential_types:` | eine Liste [eigener Anmeldedatentypen](../credentials/custom-types.html), jeder über seinen `name` gefunden, eindeutig über die Repositorys; ab 7.15.0 |
| jeder andere `controller_`-Schlüssel | eine Liste von Einträgen, jeder an seinem `name` erkannt |

Ein Objekt wird an seinem Namen innerhalb seines Typs erkannt, nie an seiner Datei: Ein in eine andere Datei verschobener Eintrag behält sein Objekt. Ein einfacher Schlüssel (`credentials:`, das `roles:` einer Galaxy-Requirements-Datei, das `labels:` einer Variablendatei) gehört keinem Typ, und die App liest oder schreibt ihn nie. Ein Formular ist nie die Datei eines Typs, und der Schlüssel eines Typs, für den das Repository nicht verwendet wird, bleibt unberührt, mit einem Hinweis in der Pull-Ausgabe.

### Rollen, Kategorien und Konstanten

Jeder der drei ist ein eigener Verwendungstyp, den höchstens ein Repository hält, und hat eine eigene Seite: [Rollen](roles.html), [Kategorien](categories.html) und [Konstanten](constants.html).

Jeder wird aus den Dateien seines Repositorys gelesen, die seinen Schlüssel auf oberster Ebene liefern, mit beliebigem Namen in beliebigem Ordner; eine Datei kann alle drei liefern. Jeder kann auf mehrere Dateien verteilt sein, wobei jede Rolle, Kategorie oder Konstante einmal vorkommt: Der Designer zeigt die Dateien der Kategorien und der Konstanten neben ihren Editoren, wo Sie einen Ordner oder eine Datei hinzufügen und eine löschen. Ein Schlüssel, den kein Repository hält, bleibt lokal, in Dateien seines lokalen Ordners: [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) oder [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH). Die, die `config.yaml` noch hält, veraltet seit 7.11.0, ziehen beim Start dorthin um.

{: .note }
> Die kombinierte Datei von früher eines Repositorys, mit einfachen Schlüsseln `roles:`, `categories:` und `constants:`, wird in 7.x noch für einen Schlüssel gelesen, den keine Datei liefert: seit 7.8.0 veraltet und ab 8.0 nicht mehr gelesen, wie das Serverprotokoll, die Pull-Ausgabe und die Seite des Repositorys sagen. Verschieben Sie jeden Schlüssel in eine eigene Datei, zum Beispiel `roles.yaml` mit `controller_roles:`. Ab 7.9.0 gibt die Basiskonfiguration ihre Kategorien und Konstanten beim Start an ihre lokalen Ordner ab und behält die Rollen, die kein Repository hält.

Den früheren Schalter **Für Konfiguration verwenden** gibt es nicht mehr: Eine aktualisierte Instanz gibt **Rollen**, **Kategorien** und **Konstanten** dem Repository, das ihn hatte. Der Config-Seed, die Einträge `controller_repositories:` eines Repositorys und die API nehmen `use_for_config` noch als veralteten Alias der drei an, mit einer Warnung.

---

## In beide Richtungen: Git und die App

Ein Repository, das für einen Typ verwendet wird, wird in beide Richtungen mit der App abgeglichen; was läuft, bleibt die Datenbank der App.

| Richtung | Was passiert |
|---|---|
| Von Git zur App | Nach jedem Pull, Clone oder Reset des Repositorys und beim Start des Servers werden seine Dateien eingelesen: Ein neuer Name legt ein Objekt an, ein geänderter Eintrag ändert es, ein entfernter Eintrag entfernt es. Nach einem Reset bleibt ein Objekt ohne Eintrag stattdessen in der App, nicht mehr mit dem Repository verknüpft |
| Von der App zu Git | Ein Speichern in der App schreibt in die Datei des Eintrags zurück: nur die geänderten Felder, wobei Kommentare, andere Schlüssel und andere Einträge der Datei erhalten bleiben. Ein neues Objekt kommt ans Ende der ersten Datei mit dem Schlüssel des Typs, sonst in eine neu angelegte, nach dem Typ benannte Datei im Stammverzeichnis (`credentials.yaml`, `delegations.yaml`); ein Löschen entfernt seinen Eintrag. Es wartet auf den **Push** des Repositorys |

Für das, was ein Eintrag weglässt oder absichtlich entfernt, gelten zwei Regeln, abgesehen von den Rollen, Kategorien und Ausführungsumgebungen:

- **Ein entfernter Schlüssel** in einem Eintrag einer Liste fällt auf den Wert zurück, den ein neues Objekt erhält; nur ein Geheimnis bleibt erhalten. Bei einem Typ, der eine einzige Map ist, etwa `controller_defaults:`, bleibt das, was die Datei weglässt, wie es in der App ist.
- **`state: absent`** in einem Eintrag einer Liste entfernt sein Objekt, wie das Entfernen des Eintrags, auch nach einem Reset. Der Config-Seed nimmt es nicht an.

Einige Einträge werden nicht einfach angewendet, und die Pull-Ausgabe sagt es:

| Eintrag | Was passiert |
|---|---|
| Nicht gültig | Nur dieser Eintrag wird abgelehnt, mit Angabe von Stelle und Grund; das Objekt dieses Namens bleibt, wie es war, und die anderen Einträge werden angewendet |
| Zwei mit demselben Namen | Beide abgelehnt, mit Angabe beider Stellen |
| Nennt ein noch nicht vorhandenes Objekt, etwa ein Runner seine Anmeldedaten | Wartet und wird erneut gelesen, wenn dieser Typ das nächste Mal gepullt wird |
| Entfernt, während noch etwas sein Objekt verwendet | Abgelehnt: Das Objekt bleibt, bis nichts es mehr verwendet |
| In Git umbenannt | Wird verfolgt, wenn ein Name aus einer Datei verschwindet und ein neuer Name in ihr erscheint, der Rest unverändert: Das Objekt behält seine Geheimnisse und alles, was darauf verweist |
| Auch vom [Config-Seed](../seed/) deklariert | Nicht angewendet: Das Objekt des Seeds oder das Feld der Seite, das er deklariert, bleibt das des Seeds |

### Eine Verwendung ein- oder ausschalten

Wird ein Repository mit einem ein- oder ausgeschalteten Typ gespeichert, fragt es zuerst nach und zeigt, was die Änderung bewirkt.

| Änderung | Frage | Was sie bewirkt |
|---|---|---|
| Ein | **Anmeldedaten einschalten**: `platform für Anmeldedaten verwenden?` | Das Repository wird gepullt und seine Einträge eingelesen; bei einem Namen, den beide haben, gewinnt Git; die anderen Objekte der App werden ins Repository geschrieben, ohne ihre Geheimnisse, und warten auf **Push** |
| Aus | **Anmeldedaten ausschalten**: `platform nicht mehr für Anmeldedaten verwenden?` | Das Repository wird noch einmal gepullt, dann werden seine Objekte gelöst: Sie bleiben unverändert in der App, und die Dateien in Git bleiben, wie sie sind |
| Mehrere | **Verwendung ändern**: `Ändern, wofür platform verwendet wird?` | Eine Frage, ein Abschnitt pro Typ, bestätigt mit **Verwendung speichern** |

Die Frage listet auch auf, was in der App bleibt: die Objekte des Config-Seeds, Runner, die sich im Datenbankmodus [selbst registriert](../runners/list.html#registration-in-database-mode) haben, und solche, die auf Genehmigung warten. Eine Meldung sagt dann, was jeder Typ übernommen hat, zum Beispiel `Anmeldedaten: 2 aus seinen Dateien gelesen, 3 ins Repository geschrieben (warten auf Push), 1 durch git ersetzt, 0 in dieser App behalten.`

### Was die Pull-Ausgabe sagt

**Ausgabe des letzten Pulls anzeigen** des Repositorys enthält nach der eigenen Ausgabe von Git eine Zeile pro Typ.

```
Credentials: 1 created, 2 updated, 0 deleted, 5 unchanged, 1 refused
Refused connections.yaml#ops-api: password must be an ${ENV} reference: a secret is never written plain in git
Renamed prod-db to main-db (its secrets kept)
Not in git, their secrets kept from the database: smtp-login
Waiting runners.yaml#rte-lab: waits for the credential 'rte-lab' (credential), not there yet (read again when it is pulled)
```

Ein in einem Repository aufbewahrtes Objekt zeigt auf seiner Seite **Repository: platform** (den Namen seines Repositorys), mit der Datei seines Eintrags im Tooltip. Ein Speichern schreibt diese Datei, und der **Push** des Repositorys sendet sie an git.

---

## Geheimnisse

Git enthält nie ein Geheimnis im Klartext: Ein geheimes Feld eines Eintrags ist nur ein `${ENV}`-Verweis, aus der Umgebung aufgelöst. Passwörter, Tokens, Client-Secrets und Schlüssel werden als `${SEED_RTE_TOKEN}` geschrieben, wie im [Config-Seed](../seed/). Ein Eintrag mit einem Geheimnis im Klartext oder mit einer Variablen, die nicht gesetzt ist, wird abgelehnt und in der Pull-Ausgabe genannt; ebenso eine Variable des Servers selbst (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …). Ein in einem Eintrag weggelassenes Geheimnis behält das aus der Datenbank der App, und die App schreibt ihre eigenen Objekte ohne ihre Geheimnisse nach Git.

Ein in der App eingegebenes Geheimnis für ein Objekt, dessen Eintrag es als `${ENV}`-Verweis liefert, wird abgelehnt: Ändern Sie die Variable oder den Eintrag in Git. Wie Sie die Variablen auf jeder Plattform setzen, steht unter [Secrets aus der Umgebung](../secrets-from-the-environment.html).

---

## Der Designer und diese Dateien

Der Designer hält sich aus den Dateien heraus, die den Verwendungstypen gehören, damit eine Formularänderung nie eine Einstellung ändert. Er listet, liest, schreibt und löscht nie eine Datei, die den Schlüssel eines Typs liefert, den sein Repository hält, noch die Bilder, die eine solche Datei nennt. Er lehnt es auch ab, eine Datei zu schreiben, deren Inhalt den Schlüssel eines Typs liefern würde, und das Laden der Formulare liest eine solche Datei nie als Formular.

---

## Jeder Typ, mit einem Beispiel

Die Einträge jedes Typs haben das Format des Config-Seeds, sodass ein Seed-Element und ein Repository-Eintrag austauschbar sind. [Jeder Typ, mit einem Beispiel](config-types.html) zeigt das YAML von jedem:

- [Kategorien, Konstanten und Rollen](config-types.html#categories-constants-and-roles){: #categories-constants-and-roles}
- [Ausführungsumgebungen](config-types.html#execution-environments){: #execution-environments}
- [Zeitpläne](config-types.html#schedules){: #schedules}
- [Allgemein](config-types.html#general){: #general}
- [Standardwerte, Logo, Symbol, Name und Links](config-types.html#defaults-logo-icon-name-and-links){: #defaults-logo-icon-name-and-links}
- [Labels und Ankündigungen](config-types.html#labels-and-announcements){: #labels-and-announcements}
- [Haftungsausschluss](config-types.html#disclaimer){: #disclaimer}
- [Benutzer und Gruppen](config-types.html#users-and-groups){: #users-and-groups}
- [Genehmigungsvertretungen](config-types.html#approval-delegations){: #approval-delegations}
- [LDAP und SSO](config-types.html#ldap-and-sso){: #ldap-and-sso}
- [Repositories](config-types.html#repositories){: #repositories}
- [Anmeldedaten, Secret Stores und Datenbanken](config-types.html#credentials-secret-stores-and-databases){: #credentials-secret-stores-and-databases}
- [Registries](config-types.html#registries){: #registries}
- [Runner](config-types.html#runners){: #runners}
- [Ausgeschaltet](config-types.html#turned-off){: #turned-off}
- [SSH](config-types.html#ssh){: #ssh}
- [Benachrichtigungen und Syslog](config-types.html#notifications-and-syslog){: #notifications-and-syslog}
- [Chat-Assistent und MCP](config-types.html#chat-assistant-and-mcp){: #chat-assistant-and-mcp}
