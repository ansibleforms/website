---
layout: default
title: "Einstellungen"
parent: "AnsibleForms-Builder"
nav_order: 5
translated_from: 48742da6fd1ff62030af7363fa4c8a296e0b99aa
---

# Einstellungen
{: .no_toc }

Die Umgebungsvariablen des Builders und parallele Builds
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: was ein Builder beim Start liest und wie viele Builds er gleichzeitig ausführt.

---

## Einstellungen

Jede Einstellung ist eine Umgebungsvariable des Builder-Containers; nur `CONTROLLER_URL` und `RTE_TOKEN` sind Pflicht.

| Variable | Was sie festlegt |
|---|---|
| `CONTROLLER_URL` | Die Adresse des Controllers, wie die Benutzer ihn öffnen |
| `RTE_NAME` | Sein Name unter **Builder** (Standard `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | Das Token seiner Anmeldedaten, mindestens 16 Zeichen |
| `RTE_JOIN_TOKEN` | Nur für einen Builder, der nicht zuerst unter **Builder** hinzugefügt wurde: ein Beitritts-Token, das ihn beim ersten Mal freigibt |
| `CONTROLLER_TLS_VERIFY` | `0` akzeptiert das selbstsignierte Zertifikat des Controllers, nur in einem vertrauenswürdigen Netz |
| `NODE_EXTRA_CA_CERTS` | Eine PEM-Datei mit der CA, die das Zertifikat des Controllers signiert hat, bei einer privaten CA |
| `BUILDKIT_HOST` | Ein anderes BuildKit zum Bauen; leer: sein eigenes rootless BuildKit |
| `BUILDKIT_SNAPSHOTTER` | Nur unter rootless Podman: der Snapshotter seines buildkitd (`overlayfs`), `native` oder `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | Sein Spool, die Dateien seiner Builds und der Cache von BuildKit (`/home/node/work`) |
| `BUILDER_MAX_JOBS` | Wie viele Builds er gleichzeitig ausführt (1), solange **Max. gleichzeitige Builds** auf seiner Seite unverändert bleibt |
| `HTTPS_PROXY`, `NO_PROXY` | Der Proxy, über den er sich zum Controller verbindet. Die Schritte eines Builds (`apt-get`, `pip`, `ansible-galaxy`) erhalten ihn nicht: Sie brauchen einen eigenen Weg nach außen |
| `PORT` | Sein `/live` und `/ready` (8000) |
| `LISTEN_HOST` | Die Adresse, auf der `/live` und `/ready` lauschen (jede, `0.0.0.0`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (Standard), `warning` oder `error` |

---

## Parallele Builds

Standardmäßig führt ein Builder einen Build nach dem anderen aus; die übrigen warten als laufende Jobs auf einen freien Platz und schlagen nach `RTE_QUEUE_MINUTES` (standardmäßig 60) fehl. Für parallele Builds fügen Sie Builder hinzu, oder erhöhen Sie **Max. gleichzeitige Builds** im Tab **Einstellungen** des Builders (Verbindungen > Builder > der Builder), auf einem Host mit genug CPU, Speicher und Platte: Jeder Build lädt seine Basis-Images und installiert seine Collections und Pakete, und die andere Architektur läuft unter QEMU, viel langsamer. Das Feld zeigt 1, oder das eigene `BUILDER_MAX_JOBS` des Builders, wenn er eines setzt; eine dort gespeicherte Zahl hat Vorrang vor `BUILDER_MAX_JOBS` und erreicht den Builder sofort, ohne Neustart.

---

## Die Seite des Builders

Ein Builder aus **Einstellungen > Verbindungen > Builder** öffnet sich auf einer eigenen Seite, mit **Verbindung testen**, **Löschen** und **Speichern** oben:

| Tab | Was er enthält |
|---|---|
| Details | Sein Name, seine Beschreibung, seine Verbindung und seine Version, dann **Aktiviert**: Ausgeschaltet bekommt er keine Builds, bleibt aber verbunden |
| Einstellungen | **Max. gleichzeitige Builds** |
| Anmeldedaten | Die AnsibleForms-Anmeldedaten, mit deren Token er sich anmeldet |
| Builds | Die Builds, die er ausgeführt hat, jeder mit seinem Image, der Referenz, unter der es gepusht wurde, und seinem Status; eine Zeile öffnet den Job des Builds |

Ein Build geht an den Builder, der online ist und die wenigsten laufenden Builds hat, und wird abgelehnt, wenn keiner online ist.
