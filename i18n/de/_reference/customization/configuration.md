---
layout: default
title: "Konfiguration"
parent: "Umgebungsvariablen"
nav_order: 5
translated_from: 9bc9a56287827f155bfa6ff2594b13ec09cc95f1
---

# Konfiguration
{: .no_toc }

Der Config-Seed, wo die Konfiguration gespeichert wird, Git und ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Ändern Sie diese, um festzulegen, woher die Konfiguration kommt: aus einem Config-Seed, der Datenbank, Git oder ytt-Templates.

---

## Beispiel

Einen eingehängten Config-Seed anwenden und ihn alle fünf Minuten prüfen. In `docker-compose.yml`:

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

Ein ungültiger Seed verhindert den Start des Servers. Das Dateiformat finden Sie unter [Config-Seed](../seed/).

---

## Wo Rollen, Kategorien und Konstanten gehalten werden

Die Rollen, die Kategorien und die Konstanten werden jeweils aus eigenen Dateien gelesen, in dieser Reihenfolge:

1. Das Repository mit dem Verwendungstyp **Rollen**, **Kategorien** oder **Konstanten**: seine Dateien mit `controller_roles:`, `controller_categories:` oder `controller_constants:`, sonst die kombinierte Datei von früher in seinem Stammverzeichnis (veraltet).
2. Andernfalls die Dateien seines lokalen Ordners mit diesem Schlüssel: [`ROLES_PATH`](paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](paths.html#env_CATEGORIES_PATH) oder [`CONSTANTS_PATH`](paths.html#env_CONSTANTS_PATH).
3. Andernfalls, was in `config.yaml` übrig ist (veraltet, siehe unten).

Siehe [Konfiguration in Git](../repositories/config-as-code.html#roles-categories-and-constants), [Rollen](../repositories/roles.html), [Kategorien](../repositories/categories.html) und [Konstanten](../repositories/constants.html).

### config.yaml ist veraltet
{: .no_toc }

Seit 7.11.0 ist `config.yaml` veraltet, und in 8.0 wird sie nicht mehr gelesen. Beim Start verschiebt die App nach einem Wiederherstellungspunkt ihre `roles:`, `categories:` und `constants:` nach `roles.yaml` von `ROLES_PATH`, `categories.yaml` von `CATEGORIES_PATH` und `constants.yaml` von `CONSTANTS_PATH`, mit ihren Kommentaren. Dasselbe tut sie mit der Kopie, die [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE) in der Datenbank hält. Ein Schlüssel wird nur verschoben, solange kein Repository ihn hält und sein Ordner noch keine Datei damit hat.

Was nicht verschoben werden kann, bleibt in `config.yaml` und wird bis 8.0 daraus gelesen, vermerkt im Serverprotokoll: eine ytt-Vorlage oder eine Datei, die die App nicht schreiben kann, etwa eine aus einer ConfigMap eingehängte. Verschieben Sie solche Schlüssel von Hand in eigene Dateien oder in ein Repository dafür.

`CONFIG_PATH` und `ENABLE_CONFIG_IN_DATABASE` protokollieren beim Start eine Warnung, solange sie gesetzt sind, ebenso jeder Aufruf von `PUT /api/v2/settings/importConfig` und `PUT /api/v2/settings/exportConfig`. **Einstellungen > System > Allgemein** hat keinen Tab **Konfiguration** mehr: Die **Config-Seed-Datei** steht auf dem Tab **Server**, mit dem die Seite öffnet.

---

## Variablen

Jede Variable dieser Gruppe, mit Typ, Standardwert und Beschreibung:

{% include env_vars_table.html group="configuration" %}
