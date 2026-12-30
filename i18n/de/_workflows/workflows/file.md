---
layout: default
title: "Die Workflow-Datei"
nav_order: 2
translated_from: b5663bdfc3255e414cf79ae523ba86f8c6d33d9b
---

# Die Workflow-Datei
{: .no_toc }

Die Workflow-Syntax, die Knotentypen und die Ausführungseinstellungen jedes Knotens
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wo Workflow-Dateien liegen

Workflow-Dateien sind YAML-Dateien im lokalen Workflow-Ordner und in jedem Repository, das für Workflows verwendet wird.

- **Der lokale Ordner** ist [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), standardmäßig `workflows` unter dem persistenten Ordner.
- **Ein Repository**, bei dem **Für Workflows verwenden?** eingeschaltet ist, wird als Ganzes gelesen, sodass seine Workflow-Dateien in jedem Ordner liegen können. Der Designer speichert sie zurück ins Repository, und **Push** sendet sie an das Remote.

Jede YAML-Datei, die `controller_workflows` oder `workflow_job_templates` enthält, wird gelesen, bis zu sechs Ordnerebenen tief, und eine Datei kann mehrere Workflows enthalten. Eine Datei gibt einen der beiden Schlüssel an: Eine mit beiden wird nicht gelesen. Ein Formular nennt einen Workflow über seinen `name`, halten Sie die Namen also eindeutig: Wenn zwei Workflows denselben Namen haben, schlägt ein Job, der ihn ausführt, fehl und fordert auf, einen davon umzubenennen.

---

## Die Syntax

Eine Workflow-Datei wird in der Syntax eines AWX-Exports geschrieben, mit den Workflows unter `controller_workflows:` und ihren Knoten unter `related.workflow_nodes`. Eine aus AWX exportierte Datei unter `workflow_job_templates:` wird unverändert gelesen:

```yaml
controller_workflows:
  - name: deploy-app
    description: Builds, approves and deploys the application
    extra_vars:
      app_name: orders-api
    related:
      workflow_nodes:
        - identifier: build
          unified_job_template:
            name: build.yaml
            type: job_template
          inventory:
            name: staging
          related:
            credentials:
              - name: deploy-ssh
            success_nodes:
              - identifier: approve
            failure_nodes:
              - identifier: notify
        - identifier: approve
          unified_job_template:
            name: Approve the deploy
            type: workflow_approval_template
            timeout: 3600
          related:
            success_nodes:
              - identifier: deploy
        - identifier: deploy
          unified_job_template:
            name: deploy.yaml
            type: job_template
          inventory:
            name: production
          limit: web
          job_tags: deploy
        - identifier: notify
          unified_job_template:
            name: notify.yaml
            type: job_template
```

Die Struktur der Collection `awx.awx` wird ebenfalls gelesen: `workflow_nodes` direkt unter dem Workflow, und Namen als einfache Zeichenketten (`inventory: staging`) statt als Maps (`inventory: {name: staging}`).

### Der Workflow

Ein Workflow-Eintrag hat neben seinen Knoten einige eigene Schlüssel:

| Schlüssel | Was er ist |
|---|---|
| `name` | Der Name des Workflows, den das `workflow:` eines Formulars nennt |
| `description` | Wofür er gedacht ist, im Designer angezeigt |
| `extra_vars` | Variablen, die jeder Knoten erhält; die Werte des Formulars haben Vorrang |
| `related.workflow_nodes` | Die Knoten |

### Ein Knoten

Jeder Knoten hat einen Bezeichner, das, was er ausführt, und seine Verbindungen:

| Schlüssel | Was er ist |
|---|---|
| `identifier` | Die ID des Knotens: Buchstaben, Ziffern, Punkte, Bindestriche, Doppelpunkte und Unterstriche, eindeutig im Workflow |
| `unified_job_template.type` | Was der Knoten ausführt: siehe [Knotentypen](#node-types) |
| `unified_job_template.name` | Das Playbook, der Workflow, die Genehmigung oder das Repository, das er ausführt |
| `related.success_nodes` | Die Knoten, die laufen, wenn dieser erfolgreich ist |
| `related.failure_nodes` | Die Knoten, die laufen, wenn dieser fehlschlägt |
| `related.always_nodes` | Die Knoten, die laufen, wenn dieser beendet ist, egal wie |
| `related.condition_nodes` | Die Knoten, die laufen, wenn ein von diesem weitergegebener Wert zutrifft: siehe [bedingte Verbindungen](#conditional-links) |
| `all_parents_must_converge` | `true`: Der Knoten wartet, bis jede Verbindung in ihn hinein ausgelöst hat, nicht nur eine |

Verbindungen müssen vorwärts führen: Ein Workflow, dessen Verbindungen eine Schleife bilden, läuft nicht.

### Bedingte Verbindungen

Ab 7.12.0 kann eine Verbindung auch davon abhängen, was ihr Knoten mit `set_stats` weitergegeben hat, wie die bedingten Verbindungen von Ascender:

```yaml
- identifier: build
  unified_job_template:
    name: build.yaml
    type: job_template
  related:
    condition_nodes:
      - identifier: deploy-prod      # läuft, wenn build target_env: prod weitergegeben hat
        trigger: success
        artifact_key: target_env
        operator: eq
        expected_value: prod
      - identifier: deploy-test      # läuft, wenn er einen anderen Wert weitergegeben hat
        artifact_key: target_env
        operator: ne
        expected_value: prod
```

Jeder Eintrag nennt den Knoten, zu dem er führt, und seine Bedingung:

| Schlüssel | Was er ist |
|---|---|
| `identifier` | Der Knoten, zu dem die Verbindung führt; ein Knoten hat höchstens eine Verbindung zu einem anderen, bedingt oder nicht |
| `trigger` | Das Ergebnis, auf das sie wartet: `success` (der Standard), `failure` oder `always` |
| `artifact_key` | Der Schlüssel, den der Knoten weitergegeben hat, erforderlich. Einer, den er nicht weitergegeben hat, trifft nie zu, auch nicht bei `ne` |
| `operator` | `eq`, gleich (der Standard), oder `ne`, ungleich |
| `expected_value` | Der Wert, zuerst als JSON gelesen, sodass `true`, `3` oder `["a"]` mit ihrem Typ verglichen werden, sonst als Text |

Eine Verbindung, deren Bedingung nicht erfüllt ist, sagt den Grund in der Ausgabe unter ihrem Knoten, etwa `skipping: [deploy-prod] target_env ≠ prod`. Ein Knoten, den keine Verbindung erreicht, läuft nicht.

---

## Knotentypen

Ein Knoten führt eines von vier Dingen aus, benannt wie in AWX:

| Typ | Was der Knoten ausführt |
|---|---|
| `job_template` | Eines der Playbooks des Designers, als eigenen Job auf einem AnsibleForms-Runner; oder, mit `runner:`, die Vorlage oder den Job dieses Runners |
| `workflow_job_template` | Einen anderen Workflow, als untergeordneten Workflow-Job; Workflows lassen sich bis zu fünf Ebenen tief verschachteln |
| `workflow_approval_template` | Eine Genehmigung: Der Workflow-Job wartet, bis jemand genehmigt oder ablehnt |
| `project` | Einen Pull des genannten Repositorys (das Projekt-Update von AWX) |

Ein Genehmigungsknoten nimmt einige weitere Schlüssel, unter seinem `unified_job_template`:

| Schlüssel | Was er ist |
|---|---|
| `description` | Die Nachricht der Genehmigung |
| `timeout` | Wie lange er wartet, in Sekunden; `0` oder nicht gesetzt: das `timeout` der Genehmigung des Formulars, und ohne dieses wartet er, so lange es dauert, oder, ab 7.14.0, bis zum [Zeitlimit](../forms/approval.html#a-time-limit) der Instanz |
| `required_approvals` | Wie viele verschiedene Benutzer genehmigen müssen (ab 7.12.0); nicht gesetzt: das `required` der Genehmigung des Formulars, sonst einer |
| `on_timeout` | Was bei Ablauf der Frist geschieht (ab 7.12.0): `approve` oder `deny`, das den Knoten fehlschlagen lässt; nicht gesetzt: das `onTimeout` der Genehmigung des Formulars |

Eine einzige Ablehnung lässt den Knoten fehlschlagen, und der Workflow läuft über seine Verbindungen weiter. Hat die Genehmigung des Formulars Stufen, entscheiden diese statt dieser Schlüssel (siehe [Genehmigungen](running.html#approvals)).

---

## Ausführungseinstellungen

Ein `job_template`-Knoten übernimmt die Einstellungen eines AWX-Knotens, direkt am Knoten:

| Schlüssel | Was er bewirkt |
|---|---|
| `inventory` | Das Inventar, gegen das das Playbook läuft, über seinen Namen, wie das `inventory:` eines Formulars |
| `related.credentials` | Die Anmeldedaten: Jeder Eintrag erreicht das Playbook unter seinem eigenen Namen, und der erste vom Typ *SSH* ist auch der Login, mit dem sich Ansible verbindet. Ein Vault-Eintrag öffnet nur die Vaults |
| `limit` | Läuft nur auf diesen Hosts (`--limit`) |
| `job_tags` | Führt nur die Tasks mit diesen Tags aus (`--tags`) |
| `skip_tags` | Überspringt die Tasks mit diesen Tags (`--skip-tags`) |
| `verbosity` | `0` bis `5`: die Anzahl der `-v` |
| `diff_mode` | `true`: zeigt die Änderungen (`--diff`) |
| `job_type` | `check`: ein Probelauf (`--check`); `run` oder nichts: ein echter Lauf |
| `extra_data` | Variablen, die dieser Knoten erhält, unter den `extra_vars` des Workflows und den Werten des Formulars |

Der Job des Knotens erhält die Werte des Formulars als Extra-Vars. Die Werte des Formulars haben Vorrang vor den `extra_vars` des Workflows, die wiederum Vorrang vor dem `extra_data` des Knotens haben, so wie die Antworten eines Surveys in AWX.

---

## Eigene Schlüssel von AnsibleForms

Vier Schlüssel eines Knotens gehören AnsibleForms selbst, und AWX ignoriert sie, sodass ein Workflow das kann, was ein Multistep-Formular kann:

| Schlüssel | Was er bewirkt |
|---|---|
| `runner` | Führt auf einem `job_template`-Knoten die Vorlage oder den Job dieses Runners statt eines Playbooks des Designers aus: AWX, AAP, Ascender, Semaphore, Rundeck oder Jenkins. Ein AnsibleForms-Runner führt das Playbook des Knotens dort aus. Ein Workflow kann sie mischen. |
| `playbook_repository` | Auf einem Playbook-Knoten das Repository, aus dessen Stammverzeichnis sein Playbook läuft, wie `playbookRepository` eines Formulars (seit 7.8.0): Das Playbook des Knotens wird dann ab diesem Stammverzeichnis benannt (`playbooks/site.yml`). `__self__` ist das Repository, in dem die Workflow-Datei liegt. Siehe [Ein Repository im Aufbau von Ansible](../repositories/ansible-layout.html) |
| `if_extra_var` | Der Knoten läuft nur, wenn diese Extra-Var des Jobs, etwa ein Formularfeld, `true` ist, wie `ifExtraVar` eines Multistep-Schritts. Ist sie nicht erfüllt, wird der Knoten übersprungen, und was ihm folgt, läuft wie nach einem Erfolg. Nicht auf einem Genehmigungsknoten, der immer läuft. |
| `extra_vars_key` | Der Knoten erhält nur diesen Schlüssel der Extra-Vars, mit dem Benutzer hineinkopiert, wie der `key` eines Multistep-Schritts |

Auf einem Vorlagen-Runner ist `unified_job_template.name` die auszuführende Vorlage bzw. der Job, und `limit`, `job_tags`, Check-Modus und Diff-Modus des Knotens werden so übergeben, wie ein Formular vom Typ dieses Runners sie übergeben würde. Eine `verbosity` über `0` schaltet das `verbose` des Formulars ein, und `skip_tags` wird nicht übergeben. Nur ein AWX-Runner (AWX, AAP oder Ascender) erhält das Inventar des Knotens und die Anmeldedaten als seine AWX-Anmeldedaten; Semaphore, Rundeck und Jenkins erhalten die Anmeldedaten als `credentials` eines Formulars.
