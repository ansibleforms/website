---
layout: default
title: Konfiguration
parent: Umgebungsvariablen
nav_order: 5
translated_from: 764eecd198486ecf90c20c13cf5df2062957cd53
---

# Konfiguration
{: .no_toc }

Der Config-Seed, wo der Inhalt des Designers gehalten wird, Git und ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Ändern Sie diese, um die Konfiguration in einem Config-Seed zu deklarieren und Git oder ytt-Templates zu verwenden.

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

## Wo der Inhalt des Designers gehalten wird

Seit 7.11.0 wird der Inhalt des Designers in der Datenbank gehalten: die Formulare, die Rollen, die Kategorien, die Konstanten, die Workflows, die Variablendateien, die Inventare und die Ausführungsumgebungen. Die Playbooks bleiben Dateien, in [`ANSIBLE_PATH`](paths.html#env_ANSIBLE_PATH) oder in der Arbeitskopie eines Repositorys.

| Inhalt | Woher er kommt |
|---|---|
| Die Dateien eines Repositorys | Seine Arbeitskopie, nach jedem Klonen, Pull und Push in die Datenbank eingelesen. Ein Speichern im Designer schreibt die Datei auch in die Arbeitskopie, sodass **Push** sie committet |
| Lokale Dateien | Nur die Datenbank. Jede behält ihre letzten zehn Versionen, und **Wiederherstellen** im Designer legt sie aus einem Backup zurück |

Die lokalen Inventare und Variablendateien werden bei jeder Änderung auch nach [`INVENTORY_PATH`](paths.html#env_INVENTORY_PATH) und [`VARS_FILES_PATH`](paths.html#env_VARS_FILES_PATH) geschrieben, für einen Runner, der die Dateien der App teilt, und ein Playbook, das eine über ihren Pfad liest.

### Auf 7.11.0 aktualisieren
{: .no_toc }

Der erste Start von 7.11.0 importiert den Inhalt von früher einmal, nach dem Backup des Upgrades:

1. Die Basiskonfiguration, ihre Kopie in der Datenbank, wenn sie dort gehalten wurde, sonst die `config.yaml` eines Formular-Repositorys, sonst die Datei unter `CONFIG_PATH`: Ihre Rollen, Kategorien und Konstanten werden zu den lokalen Dateien `roles.yaml`, `categories.yaml` und `constants.yaml`, es sei denn, ein Repository liefert diesen Schlüssel bereits.
2. Die lokalen Ordner: `FORMS_FOLDER_PATH` (wenn kein Repository für Formulare verwendet wird), `VARS_FILES_PATH`, `INVENTORY_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH` und `CONSTANTS_PATH`.
3. Die Formulare, die in `FORMS_STAGING_PATH` warten, in das erste Formular-Repository verschoben.

Auf der Platte wird nichts gelöscht, und der Import läuft nicht erneut. `CONFIG_PATH`, `ENABLE_CONFIG_IN_DATABASE`, `FORMS_FOLDER_PATH`, `FORMS_STAGING_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH`, `CONSTANTS_PATH` und `OLD_BACKUP_DAYS` sind veraltet: Der Server protokolliert beim Start eine Warnung, solange eine gesetzt ist, und in 8.0 entfallen sie. Einstellungen > Allgemein hat keinen Tab **Konfiguration** mehr; die **Config-Seed-Datei** steht in seinem Tab **Server**.

`GET /api/v2/settings/config` gibt die Rollen weiterhin als `config_yaml` zurück, für Einstellungen > Rollen; `PUT /api/v2/settings/importConfig`, `PUT /api/v2/settings/exportConfig` und `GET /api/v2/config/mode` antworten mit `410 Gone`.

---

## Variablen

Jede Variable dieser Gruppe, mit Typ, Standardwert und Beschreibung:

{% include env_vars_table.html group="configuration" %}
