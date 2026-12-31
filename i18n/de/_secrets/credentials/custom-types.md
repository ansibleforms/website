---
layout: default
title: "Eigene Anmeldedatentypen"
parent: "Anmeldedaten"
nav_order: 4
translated_from: 103e21d81b6595f590e30e2c829ebd407d2ccf65
---

# Eigene Anmeldedatentypen
{: .no_toc }

Festlegen, was Ihre eigenen Anmeldedaten abfragen und was ein Job daraus erhält
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren und Formulardesigner: Ab 7.15.0 lässt sich ein Anmeldedatentyp für einen Dienst anlegen, den die [eingebauten Typen](types.html) nicht abdecken.

---

{% raw %}
## So funktioniert es

Ein Anmeldedatentyp legt fest, welche Felder seine Anmeldedaten abfragen und wie ein Job deren Werte erhält. Die Typen entstehen im Designer und liegen in git, im selben Format wie die eigenen Anmeldedatentypen von AWX.

1. Haken Sie auf dem Tab **Verwendung** eines [Repositorys](../repositories/config-as-code.html#the-usage-types) **Anmeldedatentypen** an. Das geht bei mehreren Repositorys.
2. Öffnen Sie **Designer &gt; Anmeldedatentypen**, wählen Sie **Neuer Anmeldedatentyp**, fügen Sie die Felder hinzu und was ein Job erhält, dann speichern und pushen Sie. Die Vorschau zeigt beides.
3. Auf der [Seite der Anmeldedaten](list.html) führt der Dialog zum Hinzufügen den Typ nun mit seinem Namen auf. Füllen Sie seine Felder aus.
4. Nennen Sie die Anmeldedaten in den `credentials` eines Formulars, wie alle anderen:

```yaml
- name: Open a ticket
  type: ansible
  playbook: ticket.yml
  credentials:
    snow: my-servicenow
```

---

## Einen Typ definieren

Der Designer schreibt das für Sie, und der YAML-Import nimmt einen aus AWX exportierten Typ an. Die Datei darf beliebig heißen und in jedem Ordner des Repositorys liegen:

```yaml
controller_credential_types:
  - name: ServiceNow
    description: The ServiceNow API
    inputs:
      fields:
        - { id: host, label: Instance }
        - { id: token, label: API token, secret: true }
        - { id: ca, label: CA certificate, multiline: true }
      required: [host, token]
    injectors:
      extra_vars:
        snow_url: "https://{{ host }}/api"
      env:
        SN_TOKEN: "{{ token }}"
        SN_CA_FILE: "{{ tower.filename.ca }}"
      file:
        template.ca: "{{ ca }}"
```

| Schlüssel | Bedeutung |
|---|---|
| `name`, `description` | Der Name, den der Dialog zum Hinzufügen zeigt, und eine optionale Beschreibung |
| `inputs.fields` | Was die Anmeldedaten abfragen. `type` ist `string` (Standard) oder `boolean`; `secret`, `multiline`, `choices`, `default` und `help_text` sind optional |
| `inputs.required` | Die Felder, die nicht leer bleiben dürfen |
| `injectors` | Was ein Job außer den Werten erhält, siehe [Was ein Job erhält](#what-a-job-gets) |

---

## Was ein Job erhält

Das Playbook erhält die Werte immer unter dem Namen, den das Formular den Anmeldedaten gibt: im Beispiel `{{ snow.host }}`. Der Typ kann drei weitere Dinge hinzufügen:

| Teil | Was er liefert | Runner |
|---|---|---|
| `extra_vars` | Variablen des Playbooks | Alle |
| `env` | Variablen der Umgebung des Playbooks | Nur AnsibleForms |
| `file` | Dateien, nur für den Job lesbar und an seinem Ende gelöscht | Nur AnsibleForms |

In ihren Texten steht `{{ host }}` für den Wert eines Feldes und `{{ tower.filename }}` für den Pfad der Datei, oder `{{ tower.filename.ca }}` für den der Datei `template.ca`. Eine Datei darf den Pfad einer anderen nennen. Auf einem AWX-, Semaphore-, Rundeck- oder Jenkins-Runner läuft der Job ohne die Umgebungsvariablen und Dateien, und seine Ausgabe sagt das.

---

## Gut zu wissen

Diese Regeln verhindern, dass ein Job mit der falschen Anmeldung läuft:

- **Geheimnisse**: Geheime Felder werden verschlüsselt gespeichert, nie wieder angezeigt und in der Ausgabe des Jobs maskiert, egal wie sie heißen.
- **Ein verwendeter Typ** kann weder umbenannt noch entfernt werden, und sein Repository weder gelöscht noch ausgeschaltet.
- **Ein Job stoppt** mit dem Grund, wenn der Typ fehlt, ein Pflichtfeld keinen Wert hat oder zwei seiner Anmeldedaten dieselbe Variable auf verschiedene Werte setzen.
- **Abgelehnte Variablen**: Ein Typ kann keine setzen, die den Lauf des Playbooks oder der App ändern, etwa `PATH`, `LD_*`, `PYTHON*`, `ANSIBLE_*` oder die der App selbst.
- **Typen aus AWX**: Filter und `{% if %}` werden nicht unterstützt; ein Typ damit wird mit einer Meldung abgelehnt.
- **Geheimnisspeicher**: Eigene Anmeldedaten behalten ihre Werte selbst und lesen sie nicht aus einem [Geheimnisspeicher](../secret-stores/).
- **Ein älterer Runner**, vor 7.15.0, lehnt nur die Jobs ab, die Umgebungsvariablen oder Dateien brauchen.
- **Ein verlorener Runner**: Setzen Sie ein Playbook fort, dessen Runner verloren ging, entstehen seine Dateien unter neuen Pfaden neu. Verwenden Sie jedes Mal die Variable des Typs, keine mit `set_fact` behaltene Kopie des Pfads.
{% endraw %}
