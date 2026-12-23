---
layout: default
title: "Installieren und beitreten"
parent: "AnsibleForms-Builder"
nav_order: 1
translated_from: 191ae315b00f9db3a2974023d2f024902171a685
---

# Installieren und beitreten
{: .no_toc }

Drei Wege, einen Builder zu installieren, und drei Wege, ihn zuzulassen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: einen Builder auf einen Host bringen und mit dem Controller verbinden.

---

## Installation

Ein Builder verbindet sich zum Controller und zu den Registries, in die er pusht; nichts muss ihn erreichen. Es gibt drei Wege:

| Wie | Wo es beschrieben ist |
|---|---|
| Der Installer | [Ein Builder](../../installation/installer.html#a-builder): `--role builder`, auf Docker, Podman, Kubernetes oder direkt auf dem Server, mit BuildKit als Root-Dienst |
| Das Helm-Chart | [Ein Builder auf Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes): der Builder-Modus des Charts, `builder.enabled` |
| Von Hand | [Docker](docker.html#docker), [Docker Compose](docker.html#docker-compose) oder [Podman](docker.html#podman) |

Der Installer und das Chart geben dem Builder ein eigenes Token und lassen ihn um Beitritt bitten oder mit einem Beitritts-Token beitreten: siehe [Dem Controller beitreten](#joining-the-controller).

---

## Dem Controller beitreten

Der Controller lässt einen Builder auf einem von drei Wegen zu, wie einen [Runner](../../runners/list.html#asking-to-join).

| Weg | Wie |
|---|---|
| Zuerst hinzugefügt | Öffnen Sie **Einstellungen > Verbindungen > Builder** und klicken Sie auf **Builder hinzufügen**: Geben Sie einen Namen und AnsibleForms-Anmeldedaten an (**Anmeldedaten hinzufügen** unter der Liste legt sie an, mit einem Token von mindestens 16 Zeichen). Starten Sie den Builder mit diesem Namen als `RTE_NAME` und dem Token der Anmeldedaten als `RTE_TOKEN`: Er verbindet sich sofort |
| Von einem Admin freigegeben | Mit einem Namen und einem eigenen Token gestartet, bittet der Builder um Beitritt und wartet. Ein Admin gibt ihn im Hinweis über der Liste unter **Builder** frei, nachdem er geprüft hat, dass der angezeigte Fingerabdruck der vom Installer ausgegebene ist |
| Mit einem Beitritts-Token | Ein [Beitritts-Token](../../runners/list.html#join-tokens), erstellt mit `POST /api/v2/runner/jointoken` (`maxUses: 1` für einen Builder), als `RTE_JOIN_TOKEN` übergeben: Es gibt den Builder beim ersten Mal frei. Danach meldet er sich mit seinem eigenen `RTE_TOKEN` an |

Ab 7.12.0 zählen die Builder, die auf Freigabe warten, auch in der [Glocke](../../notifications/in-the-app.html#the-bell) im Kopfbereich, für die Benutzer, die sie sehen können. Einen Builder hinzufügen, freigeben und entfernen kann nur ein Admin.

Einmal freigegeben, meldet sich der Builder mit seinem eigenen `RTE_TOKEN` an, das der Controller in seinen Anmeldedaten aufbewahrt: Bewahren Sie dieses Token beim Builder auf.
