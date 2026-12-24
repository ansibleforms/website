---
layout: default
title: "Instellingen"
parent: "AnsibleForms-builder"
nav_order: 5
translated_from: 48742da6fd1ff62030af7363fa4c8a296e0b99aa
---

# Instellingen
{: .no_toc }

De omgevingsvariabelen van de builder, en parallelle builds
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: wat een builder leest wanneer hij start, en hoeveel builds hij tegelijk draait.

---

## Instellingen

Elke instelling is een omgevingsvariabele van de container van de builder; alleen `CONTROLLER_URL` en `RTE_TOKEN` zijn verplicht.

| Variabele | Wat ze instelt |
|---|---|
| `CONTROLLER_URL` | Het adres van de controller, zoals mensen het openen |
| `RTE_NAME` | Zijn naam onder **Builders** (standaard `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | Het token van zijn referentie, minstens 16 tekens |
| `RTE_JOIN_TOKEN` | Alleen voor een builder die niet eerst onder **Builders** is toegevoegd: een jointoken dat hem de eerste keer goedkeurt |
| `CONTROLLER_TLS_VERIFY` | `0` accepteert het zelfondertekende certificaat van de controller, alleen in één vertrouwd netwerk |
| `NODE_EXTRA_CA_CERTS` | Een PEM-bestand met de CA die het certificaat van de controller heeft ondertekend, voor een privé-CA |
| `BUILDKIT_HOST` | Een andere BuildKit om mee te bouwen; leeg: zijn eigen rootless BuildKit |
| `BUILDKIT_SNAPSHOTTER` | Alleen onder rootless Podman: de snapshotter van zijn buildkitd (`overlayfs`), `native` of `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | Zijn spool, de bestanden van zijn builds en de cache van BuildKit (`/home/node/work`) |
| `BUILDER_MAX_JOBS` | Hoeveel builds hij tegelijk draait (1), zolang **Max. gelijktijdige builds** op zijn pagina ongewijzigd blijft |
| `HTTPS_PROXY`, `NO_PROXY` | De proxy waarlangs hij verbinding maakt met de controller. De stappen van een build (`apt-get`, `pip`, `ansible-galaxy`) krijgen hem niet: die hebben een eigen uitweg nodig |
| `PORT` | Zijn `/live` en `/ready` (8000) |
| `LISTEN_HOST` | Het adres waarop `/live` en `/ready` luisteren (alle adressen, `0.0.0.0`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (standaard), `warning` of `error` |

---

## Parallelle builds

Een builder draait standaard één build tegelijk; de andere wachten als lopende jobs op een vrije plek, en mislukken na `RTE_QUEUE_MINUTES` (standaard 60). Om parallel te bouwen, voeg builders toe, of verhoog **Max. gelijktijdige builds** op het tabblad **Instellingen** van de builder (Verbindingen > Builders > de builder), op een host met genoeg CPU, geheugen en schijf: elke build haalt zijn basisimages op en installeert zijn collections en pakketten, en de andere architectuur draait onder QEMU, veel trager. Het veld toont 1, of de eigen `BUILDER_MAX_JOBS` van de builder als hij er een zet; een daar opgeslagen getal gaat voor `BUILDER_MAX_JOBS` en bereikt de builder meteen, zonder herstart.

---

## De pagina van de builder

Een builder van **Instellingen > Verbindingen > Builders** opent op een eigen pagina, met **Verbinding testen**, **Verwijderen** en **Opslaan** bovenaan:

| Tabblad | Wat het bevat |
|---|---|
| Details | Zijn naam, zijn beschrijving, zijn verbinding en zijn versie, en dan **Ingeschakeld**: uitgeschakeld krijgt hij geen builds, en blijft hij verbonden |
| Instellingen | **Max. gelijktijdige builds** |
| Referenties | De AnsibleForms-referentie met het token waarmee hij zich aanmeldt |
| Builds | De builds die hij draaide, elk met zijn image, de referentie waaronder het is gepusht en zijn status; een rij opent de job van de build |

Een build gaat naar de builder die online is en de minste lopende builds heeft, en wordt geweigerd als er geen online is.
