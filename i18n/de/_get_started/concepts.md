---
layout: default
title: "Konzepte"
nav_order: 3
translated_from: 47a680671c91cc1711e72bcf90416e2d6573f5e9
---

# Konzepte
{: .no_toc }

Die in dieser Dokumentation verwendeten Begriffe, jeweils mit ihrer Seite verlinkt
{: .fs-6 .fw-300 }

---

## Glossar

Die Begriffe in alphabetischer Reihenfolge:

| Begriff | Bedeutung |
|---|---|
| **[AnsibleForms-Runner](rte/runner/)** | Der Runner, der die Playbooks und die Workflows ausführt, in der App vom Typ **AnsibleForms**; er führt jeden Job in einem eigenen Container oder Pod aus |
| **[Genehmigungspunkt](forms/approval.html)** | Eine Pause in einem Job, bis genügend seiner Genehmiger ihn genehmigen oder einer von ihnen ihn ablehnt |
| **[Builder](rte/builder.html)** | Ein Dienst, der die im Designer definierten Ausführungsumgebungen baut und ihre Images in eine Registry pusht; er führt keine Jobs aus |
| **[Kategorie](repositories/categories.html)** | Eine Gruppe im Baum der Formulare auf der Seite Formulare, gehalten unter `controller_categories:` |
| **[Config-Seed](seed/)** | Eine YAML-Datei (`CONFIG_SEED_PATH`), die die Admin-Objekte deklariert, etwa Runner und Anmeldedaten |
| **[Konfiguration in Git](repositories/config-as-code.html)** | Konfiguration als Code: die Einstellungen, der Zugriff und die Verbindungen, in einem Git-Repository aufbewahrt, in beide Richtungen gelesen und geschrieben |
| **[Konstante](repositories/constants.html)** | Ein Wert, den jedes Formular in einem Platzhalter nennen kann, `$(NAME)`, gehalten unter `controller_constants:` |
| **[Controller](how-it-works.html#architecture)** | Der AnsibleForms-Server: die Weboberfläche, die API und die Datenbank dahinter; er übergibt jeden Job an einen Runner und führt selbst kein Playbook aus |
| **[Anmeldedaten](credentials.html)** | Ein gespeicherter Login, verschlüsselt mit `ENCRYPTION_SECRET`: ein Benutzer und ein Passwort (und Host, Port, Datenbank), oder seit 7.3.0 die Adresse und Secrets eines Dienstes, etwa eines LDAP-Verzeichnisses, eines SSO-Anbieters, eines Runners oder eines HashiCorp Vault |
| **[Designer](designer/)** | Der Browser-Editor für Kategorien, Konstanten, Formulare, Playbooks, Inventare, Variablendateien, Workflows und Ausführungsumgebungen, den jeweils eine Person gleichzeitig verwendet |
| **[Ausführungsumgebung](runtime-environments.html)** | Kurz EE: das Image, in dem ein Job läuft, mit python, ansible-core und den Collections (`ansibleforms-rte-full` oder ein eigenes) |
| **[Ausdruck](expressions/)** | JavaScript, das einen Feldwert berechnet, im Browser (`runLocal: true`) oder auf dem Server |
| **[Extravars](formfields/)** | Die Variablen, die an das Playbook oder die Vorlage gesendet werden, aufgebaut aus den Feldwerten |
| **[Formular](forms/)** | Eine YAML-Definition, die Eingaben sammelt und ein Playbook, eine Vorlage oder einen Workflow ausführt |
| **[Formularfeld](formfields/)** | Eine Eingabe eines Formulars, etwa `text`, `enum` oder `checkbox`; ihr Wert wird zu einer Extravar |
| **[Job](jobs/)** | Ein Lauf eines Formulars, mit seinem Status, seinen Extravars und seiner Ausgabe, im Jobverlauf aufbewahrt |
| **[Beitritts-Token](runners/list.html#join-tokens)** | Ein Token (`afj_...`), das einen neuen Runner oder Builder sofort freigibt, ohne auf einen Admin zu warten |
| **[Start-Validierung](launch-validation/)** | Die eigene Prüfung eines Starts durch den Server, seiner Regeln und seiner Extravars, egal wer ihn sendet |
| **[Node-Runner](rte/run.html)** | Der erste AnsibleForms-Runner, der mit `AF_ROLE=rte` gestartete Server, der jedes Playbook in seinem eigenen Container ausführt; veraltet, in 8.0 entfernt |
| **[Benachrichtigungskanal](notification-channels.html)** | Ein Mailserver, ein Slack- oder Teams-Kanal, ein Telegram-Chat oder ein Webhook, an den Benachrichtigungen und Genehmigungsanfragen gehen |
| **[Persistenter Ordner](customization/paths.html)** | Der Ordner mit den Dateien, die AnsibleForms über Neustarts und Aktualisierungen hinweg behalten muss |
| **[Platzhalter](expressions/placeholders.html)** | Ein Verweis in der Form `$(name)`, ersetzt durch den Wert eines anderen Felds, eine Konstante oder den aktuellen Benutzer |
| **[Registry](registries.html)** | Die Container-Registry, in die die Images der Ausführungsumgebungen gepusht und aus der sie gezogen werden |
| **[Repository](repositories/)** | Ein Git-Remote, das AnsibleForms klont und aktuell hält, für die Formulare, die Playbooks oder die Einstellungen, die seine Verwendungstypen nennen |
| **[Rolle](repositories/roles.html)** | Eine Menge von Benutzern und Gruppen; ein Formular listet die Rollen auf, die es sehen und ausführen dürfen, `default` für alle |
| **[Rollenoption](repositories/role-options.html)** | Ein Schalter einer Rolle, der ihren Mitgliedern eine Funktion erlaubt, etwa `showDesigner` oder `allowJobRelaunch` |
| **[Runner](runners.html)** | Wo ein Job läuft, hinzugefügt unter **Verbindungen > Runner**: ein AnsibleForms-Runner für Playbooks oder AWX, AAP, Ascender, Semaphore, Rundeck oder Jenkins für Vorlagen und Jobs. Ein Formular wählt einen mit `runner:` oder läuft auf dem Standard-Runner seines Typs |
| **[Zeitplan](jobs/schedules.html)** | Ein Formular, das später laufen soll, einmal zu einem gewählten Zeitpunkt oder immer wieder |
| **[Secret Store](secret-stores/)** | Eine Verbindung zu HashiCorp Vault oder CyberArk, die Benutzer und Passwort von Anmeldedaten liefert |
| **[Unterformular](forms/subform.html)** | Eine wiederverwendbare Gruppe von Feldern, die die Zeilen eines Felds `list` oder das Objekt eines Felds `yaml` beschreibt |
| **[Worker](production/scaling.html#roles)** | Die Hintergrundarbeit des Controllers, etwa die Zeitpläne, die Backups und die Repository-Synchronisierungen; ein eigener Prozess, wenn es mehrere Controller-Knoten gibt |
| **[Workflow](workflows/)** | Ein Graph aus Playbooks, Genehmigungen und anderen Workflows, verknüpft bei Erfolg, bei Fehler oder immer, in der Syntax von AWX |
{: .terms }
