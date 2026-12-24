---
layout: default
title: "Instellingen"
parent: "AnsibleForms-runner"
nav_order: 2
translated_from: 87210c374add844c2550d3474bb1d9a0bda82437
---

# De instellingen van de runner
{: .no_toc }

Elke omgevingsvariabele die de runner leest, en haar standaardwaarde
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De controller

Deze bepalen hoe de runner de controller ontmoet; alleen `RTE_TOKEN` is altijd verplicht.

| Variabele | Wat ze instelt |
|---|---|
| `RTE_MODE` | `outbound` (standaard): hij maakt verbinding met de controller. `inbound`: de controller maakt verbinding met hem |
| `CONTROLLER_URL` | Het adres van de controller zoals mensen het openen: het adres waarmee hij verbinding maakt (uitgaand) of waar hij zich registreert (inkomend) |
| `CONTROLLER_TLS_VERIFY` | `1` (standaard) controleert het certificaat van de controller. `0` accepteert een zelfondertekend, alleen in één vertrouwd netwerk |
| `RTE_TOKEN` | Zijn eigen token, minstens 16 tekens: de controller bewaart het voor hem zodra hij lid is |
| `RTE_JOIN_TOKEN` | Een [jointoken](../../runners/list.html#join-tokens) (`afj_...`) dat hem de eerste keer meteen goedkeurt; anders keurt een admin hem goed |
| `RTE_NAME` | Zijn naam bij de runners van de controller (standaard `rte-<hostname>-<port>`) |
| `RTE_URL` | Inkomend: zijn eigen adres, het adres waarmee de controller verbinding maakt |
| `HTTPS_PROXY`, `NO_PROXY` | De proxy waarlangs hij de controller bereikt, en de hosts waarmee hij rechtstreeks verbinding maakt (gescheiden door komma's, `.example.com` voor een domein) |
| `NODE_EXTRA_CA_CERTS` | Een bestand met het certificaat van een private CA, vertrouwd voor het certificaat van de controller |

Een uitgaande runner heeft `CONTROLLER_URL` nodig. Een inkomende met `CONTROLLER_URL` vraagt om aan te sluiten en heeft ook `RTE_URL` nodig; zonder `CONTROLLER_URL` wacht hij tot de controller verbinding met hem maakt. `APP_URL` en `APP_TLS_VERIFY`, de namen van vóór 7.8.0, worden nog gelezen als de nieuwe niet zijn ingesteld.

---

## De jobs

Deze bepalen waar en hoe zijn jobs draaien.

| Variabele | Wat ze instelt |
|---|---|
| `RTE_MAX_JOBS` | Hoeveel jobs hij tegelijk draait, standaard `10` (`0`: geen limiet) |
| `RTE_FILES` | `transfer` (standaard): de controller stuurt de bestanden van elke job. `local`: ze zijn gekoppeld op de runner |
| `ANSIBLE_PATH`, `INVENTORY_PATH`, `REPO_PATH` | Met `RTE_FILES=local`: zijn mappen met playbooks, inventarissen en repositories (standaard `playbooks`, `inventories` en `repositories` onder `/app/dist/persistent`) |
| `RTE_CACHE_MB` | Hoeveel zijn cache van jobbestanden maximaal op schijf inneemt, in MB, standaard `1024` (`0`: geen cache) |
| `RTE_DRAIN_SECONDS` | Standaard `25`. Aangenomen omdat de runnerpagina het instelt, en ongebruikt: de container van een job loopt door een herstart heen door |
| `RTE_IMAGE` | Het image dat de container van elke job draait, met python en ansible-core erin (standaard `ghcr.io/ansibleforms/ansibleforms-rte-core:7`) |
| `RTE_ENGINE` | `docker`, `podman` of `kubernetes`: wat de containers van de jobs draait (standaard `kubernetes` in een pod, anders `docker`) |
| `RTE_ENGINE_SOCKET` | De unix-socket van de engine (standaard `DOCKER_HOST` of `CONTAINER_HOST` als dat een `unix://`-adres is, elk ander wordt genegeerd, anders `/var/run/docker.sock` of `/run/podman/podman.sock`) |
| `RTE_IMAGES_ALLOWED` | De images die een job mag noemen, patronen gescheiden door komma's, `*` voor elke tekst (leeg: elk image dat de controller stuurt; zie [Een image per job](../job-image.html)) |
| `RTE_JOB_MOUNTS` | Mappen of bestanden die de container van elke job krijgt, `source:container[:ro\|rw]` gescheiden door komma's, alleen-lezen tenzij `rw`. De bron is het eigen pad van de runner: zie [Hostmappen in de jobs](docker.html#host-folders-in-the-jobs), en op Kubernetes [De volumes van de runner in de jobs](kubernetes.html#the-runners-volumes-in-the-jobs) |
| `PROCESS_MAX_BUFFER` | De maximale uitvoer van een job die hij per stream verstuurt, in bytes, standaard `52428800` (50 MB) |
| `MASK_EXTRAVARS_REGEX` | De sleutels waarvan de waarden in de events van een job worden gemaskeerd, een reguliere expressie, standaard `password\|secret\|token` |
| `PYTHONPATH` | Ingesteld op de runner bereikt het ook elke job: voor python-bibliotheken die met `RTE_JOB_MOUNTS` gekoppeld zijn |
| `TZ` | De tijdzone, die ook elke job bereikt |

`RTE_MAX_JOBS`, `RTE_FILES`, `RTE_CACHE_MB` en `RTE_DRAIN_SECONDS` kunnen ook op de runnerpagina ingesteld worden, op het tabblad Instellingen, zoals voor de Node-runner: een waarde daar wint van de variabele (zie [Het tabblad Instellingen](../../runners/runner-page.html#the-settings-tab)). Een variabele buiten [hun grenzen](../../runners/runner-page.html#the-settings-tab), of die geen geheel getal is, wordt niet gebruikt: de standaardwaarde wel, met een waarschuwing in het log.

---

## Kubernetes

Deze worden alleen gelezen op de engine `kubernetes`.

| Variabele | Wat ze instelt |
|---|---|
| `RTE_NAMESPACE` | De namespace van de pods van de jobs (standaard: die van de runner zelf) |
| `RTE_RUNNER_IMAGE` | Het eigen image van de runner, waarvan de binary in de pod van elke job gekopieerd wordt (standaard: het image van zijn versie) |
| `RTE_IMAGE_PULL_SECRETS` | De image pull secrets van de pods van de jobs, gescheiden door komma's |
| `POD_NAME` | De eigen pod van de runner, waarvan `RTE_JOB_MOUNTS` de volumes leest, ingesteld via de downward API (standaard: zijn hostnaam) |
| `RTE_JOB_NODE_SELECTOR` | De `nodeSelector` van de pods van de jobs, een JSON-object van strings (zie [De pods van de jobs plaatsen](kubernetes.html#placing-the-jobs-pods)) |
| `RTE_JOB_TOLERATIONS` | De `tolerations` van de pods van de jobs, een JSON-array van objecten |
| `RTE_JOB_AFFINITY` | De `affinity` van de pods van de jobs, een JSON-object; een claim ReadWriteOnce van `RTE_JOB_MOUNTS` pint ze nog steeds vast op de node van de runner |
| `RTE_JOB_PRIORITY_CLASS_NAME` | De priority class van de pods van de jobs |
| `RTE_JOB_RESOURCES` | De `resources` van de container van een job en van zijn init container `agent`, een JSON-object van `requests` en `limits` (standaard: geen, zodat een LimitRange zijn standaardwaarden geeft) |
| `RTE_JOB_ATTACH_RETRY_SECONDS` | Hoe lang de attach van de pod van een job opnieuw geprobeerd wordt zolang de API er 5xx op antwoordt, zoals op een net toegevoegde node (zie [Een job op een net toegevoegde node](kubernetes.html#a-job-on-a-node-just-added)), hele seconden van 0 tot 3600, 0 voor geen nieuwe poging (standaard: 120) |
| `RTE_JOB_ATTACH_BACKOFF_SECONDS` | De langste wachttijd tussen twee pogingen van die attach, hele seconden van 1 tot 60 (standaard: 2) |

---

## De runner zelf

Deze stellen zijn mappen, zijn poort en zijn log in.

| Variabele | Wat ze instelt |
|---|---|
| `RTE_SPOOL_PATH` | Waar de regels van elke job wachten tot de controller ze opgeslagen heeft (standaard `/app/dist/persistent/rte-spool`) |
| `RTE_CACHE_PATH` | Waar de bestanden die de controller stuurde, bewaard worden (standaard `/app/dist/persistent/rte-files`) |
| `PORT` | Zijn `/live` en `/ready`, en de socket van de controller in inkomende modus (standaard `8000`) |
| `LISTEN_HOST` | Het adres waarop hij luistert, standaard elke interface |
| `HTTPS` | `1` bedient zijn poort via TLS, voor een inkomende runner (standaard: gewoon `http`) |
| `HTTPS_CERT`, `HTTPS_KEY` | Het certificaat en de sleutel die hij dan gebruikt (standaard `cert.pem` en `key.pem` in `/app/dist/persistent/certificates`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (standaard), `warning` of `error` |

De [.env.example](https://github.com/ansibleforms/runner/blob/main/.env.example) van de runner somt de meeste van deze instellingen op met een voorbeeldwaarde.
