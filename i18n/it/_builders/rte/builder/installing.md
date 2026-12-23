---
layout: default
title: "Installare e unirsi"
parent: "Builder AnsibleForms"
nav_order: 1
translated_from: 191ae315b00f9db3a2974023d2f024902171a685
---

# Installare e unirsi
{: .no_toc }

Tre modi per installare un builder, e tre modi per farlo entrare
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: mettere un builder su un host, e collegarlo al controller.

---

## Installarlo

Un builder chiama il controller e i registri su cui invia le immagini; nulla deve raggiungerlo. Installalo in uno di tre modi:

| Come | Dove è descritto |
|---|---|
| L'installer | [Un builder](../../installation/installer.html#a-builder): `--role builder`, su Docker, Podman, Kubernetes o direttamente sul server, con BuildKit come servizio di root |
| Il chart Helm | [Un builder su Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes): la modalità builder del chart, `builder.enabled` |
| A mano | [Docker](docker.html#docker), [Docker Compose](docker.html#docker-compose) o [Podman](docker.html#podman) |

L'installer e il chart danno al builder un token proprio e lo lasciano chiedere di unirsi, o unirsi con un token di adesione: vedi [Unirsi al controller](#joining-the-controller).

---

## Unirsi al controller

Il controller accetta un builder in uno di tre modi, come fa con un [runner](../../runners/list.html#asking-to-join).

| Modo | Come |
|---|---|
| Aggiunto prima | Apri **Impostazioni > Connessioni > Builder** e fai clic su **Aggiungi builder**: dagli un nome e una credenziale AnsibleForms (**Aggiungi credenziale** sotto l'elenco ne crea una, con un token di almeno 16 caratteri). Avvia il builder con quel nome come `RTE_NAME` e il token della credenziale come `RTE_TOKEN`: si connette subito |
| Approvato da un admin | Avviato con un nome e un token propri, il builder chiede di unirsi e attende. Un admin lo approva nell'avviso sopra l'elenco in **Builder**, dopo aver verificato che l'impronta mostrata sia quella stampata dall'installer |
| Con un token di adesione | Un [token di adesione](../../runners/list.html#join-tokens), creato con `POST /api/v2/runner/jointoken` (`maxUses: 1` per un solo builder), passato come `RTE_JOIN_TOKEN`: approva il builder la prima volta. Poi si autentica con il suo `RTE_TOKEN` |

Dalla 7.12.0 i builder in attesa di approvazione contano anche nella [campanella](../../notifications/in-the-app.html#the-bell) dell'intestazione, per gli utenti che possono vederli. Aggiungere, approvare e rimuovere un builder spetta a un admin.

Una volta approvato, il builder si autentica con il suo `RTE_TOKEN`, che il controller conserva nella sua credenziale: tieni quel token con il builder.
