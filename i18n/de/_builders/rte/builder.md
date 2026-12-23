---
layout: default
title: "AnsibleForms-Builder"
nav_order: 1
has_children: true
has_toc: false
translated_from: 684ff8237c7efdac3c9cbbac6a0586f60816a259
---

# AnsibleForms-Builder
{: .no_toc }

Den Builder betreiben, der die Ausführungsumgebungen des Designers baut
{: .fs-6 .fw-300 }

---

## Was er ist

Der AnsibleForms-Builder ist ein kleines eigenes Produkt, [ansibleforms/builder](https://github.com/ansibleforms/builder), mit jedem AnsibleForms-Release in derselben Version veröffentlicht. Er wird wie ein Runner unter **Einstellungen > Verbindungen > Builder** hinzugefügt und verbindet sich mit Name und Token zum Controller. Wenn jemand eine Ausführungsumgebung baut, schreibt der Controller ihr Dockerfile und übergibt den Build einem Builder, der online ist, mit dem Registry-Login und dem Signaturschlüssel für diesen Builder versiegelt. Der Builder baut sein Image mit BuildKit, pusht es, signiert es auf Wunsch und streamt das Log des Builds als Job auf die Seite **Jobs** zurück.

Er pusht in die Registry, die die Ausführungsumgebung nennt, eine aus [Verbindungen > Registries](../registries.html), mit der Adresse dieser Registry und dem Login ihrer Anmeldedaten. Mit ausgeschalteter **TLS-Prüfung** der Registry pusht und signiert er, ohne das Zertifikat der Registry zu prüfen, für ein selbstsigniertes.

Ein Builder braucht einen Controller mit Ausführungsumgebungen, AnsibleForms 7.9.0 oder neuer. Er liest weder die Datenbank noch die Repositories des Controllers und führt kein Playbook aus.

---

## In diesem Abschnitt

Jedes Thema hat eine eigene Seite:

| Seite | Inhalt |
|---|---|
| <span id="installing-it"></span><span id="joining-the-controller"></span>[Installieren und beitreten](builder/installing.html) | Drei Wege, einen Builder zu installieren, und drei Wege, ihn zuzulassen |
| <span id="docker"></span><span id="docker-compose"></span><span id="podman"></span>[Docker und Podman](builder/docker.html) | Den Builder mit Docker, Docker Compose oder Podman betreiben |
| <span id="kubernetes"></span>[Kubernetes](builder/kubernetes.html) | Den Builder in einem Cluster betreiben, mit dem Helm-Chart |
| <span id="amd64-and-arm64"></span>[amd64 und arm64](builder/architectures.html) | Images für beide Architekturen von einem Host aus bauen |
| <span id="settings"></span>[Einstellungen](builder/settings.html) | Die Umgebungsvariablen des Builders und parallele Builds |
| <span id="troubleshooting"></span>[Fehlerbehebung](builder/troubleshooting.html) | Was die Meldungen des Builders bedeuten und was Sie prüfen sollten |
