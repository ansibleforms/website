---
layout: default
title: "Runner-Typen"
parent: "Einen Runner verbinden"
nav_order: 1
translated_from: a51f0cf8caa776f4ccfff84e89d4aef90d0bd6fb
---

# Runner-Typen
{: .no_toc }

Die Produkte, die ein Runner sein kann, ihre Adresse und Anmeldung
{: .fs-6 .fw-300 }

Der Schritt **Typ** bietet eine Auswahl pro Produkt, jede mit einem Hinweis; der von AnsibleForms lautet *Der eigene Runner von AnsibleForms, für Playbooks und Workflows*. AAP und Ascender werden als Runner vom Typ `awx` mit einer Variante (`aap` oder `ascender`) gespeichert, was auch der Config-Seed verwendet:

| Typ | Beispiel für die URI | Projekt | Authentifizierung |
|---|---|---|---|
| AnsibleForms | `https://rte-vmware:8000` | | Das `RTE_TOKEN` des Runners |
| AAP | `https://aap.example.com/api/controller/v2` | | Ein API-Token oder ein Benutzer und ein Passwort |
| Ascender | `https://ascender.example.com/api/v2` | | Ein API-Token oder ein Benutzer und ein Passwort |
| AWX | `https://awx.example.com/api/v2` | | Ein API-Token oder ein Benutzer und ein Passwort |
| Jenkins | `https://jenkins.example.com` | Der Ordner, in dem die Jobs liegen (optional) | Ein Benutzer und das API-Token dieses Benutzers |
| Rundeck | `https://rundeck.example.com` | Der Projektname | Das API-Token eines Benutzers |
| Semaphore | `https://semaphore.example.com` | Die Projekt-ID, die Zahl in `/project/<id>` | Das API-Token eines Benutzers |

Eine Adresse von AWX, AAP oder Ascender trägt ihren API-Pfad: `/api/v2` oder `/api/controller/v2` für AAP 2.5 und neuer. Ein [AnsibleForms-Runner](../rte/runner/) führt jeden Job in einem eigenen Container aus; der veraltete [Node-Runner](../rte/run.html), das AnsibleForms-Image, gestartet mit `AF_ROLE=rte`, führt sie alle in seinem eigenen aus.
