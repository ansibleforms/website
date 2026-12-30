---
layout: default
title: "Tracciamento"
nav_order: 12
translated_from: 23f51c3889f160e768d4a396ac55525fe8eb3eb4
---

# Tracciamento
{: .no_toc }

Seguire ogni job in Jaeger, Grafana Tempo o un altro strumento OpenTelemetry
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Cosa mostra una traccia

Dalla 7.13.0 AnsibleForms può inviare una traccia [OpenTelemetry](https://opentelemetry.io) di ogni job avviato a uno o più collettori. Mostra dove è andato il tempo di un job:

| Parte | Che cos'è |
|---|---|
| La richiesta | La richiesta API che ha avviato il job. La traccia di un job pianificato inizia con il job |
| `approval` | Il tempo in cui il job ha atteso un'approvazione |
| `wait for runner` | Il tempo fino a quando un runner lo ha preso |
| `run` | L'esecuzione stessa, con i task del playbook al suo interno |
| `paused` | Il tempo in cui un job è rimasto in pausa |

I passi di un modulo multistep e i nodi di un workflow sono dentro il loro job padre. Un job su AWX, Jenkins, Semaphore o Rundeck mostra una sola esecuzione, coda di quel sistema compresa.

La traccia viene inviata pochi secondi dopo la fine del job, o 10 minuti dopo per un job abbandonato. La pagina del job mostra il suo id di traccia, e così l'API (`trace_id`) e le [righe di log JSON](logs.html) del suo avvio (`traceId`).

---

## Aggiungere un collettore

Aggiungi i collettori in **Impostazioni > Connessioni > Tracciamento**. Una modifica vale su ogni nodo senza riavvio, e la traccia di un job va a tutti con lo stesso id:

| Campo | Significato |
|---|---|
| URL del collettore | Il suo indirizzo OTLP/HTTP, di solito la porta `4318`, per esempio `http://tempo:4318`. Vi viene aggiunto `/v1/traces` |
| Nome del servizio | Il nome con cui sono elencate le sue tracce, `ansibleforms` se vuoto |
| Job tracciati (%) | La quota di job di cui riceve la traccia, da 1 a 100 |
| Credenziale | Una credenziale di tipo [Collettore di tracce](../credentials/types.html), solo per un collettore che chiede un token |

**Testa connessione** gli invia una traccia di prova. Un collettore che non risponde non ritarda mai un job: quella traccia va persa, e il log lo dice.

---

## Il token

Il token della credenziale viene inviato nell'header `Authorization`, nella forma che risulta dalla credenziale:

| Credenziale | Cosa viene inviato |
|---|---|
| Un token | `Authorization: Bearer <token>` |
| Un utente e un token | `Authorization: Basic ...` |
| Un token con un proprio schema, come `Api-Token <token>` | `Authorization: Api-Token <token>` |
| Un **Header del token** e un token | Il solo token, in quell'header |

---

## Un collettore nell'ambiente

[`OTEL_EXPORTER_OTLP_ENDPOINT`](../customization/features.html#env_OTEL_EXPORTER_OTLP_ENDPOINT) imposta invece un collettore nell'ambiente, e le altre variabili `OTEL_*` riguardano solo quello:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4318
OTEL_SERVICE_NAME=ansibleforms-prod
```

Impostale su ogni nodo controller, sul worker e su un runner in modalità database. Si applicano al riavvio, e il collettore compare in **Impostazioni > Connessioni > Tracciamento**, in sola lettura.

---

## Come codice

Il [config seed](../seed/) dichiara i collettori nella sua sezione `tracing`, e un [repository git](../repositories/config-as-code.html) con `use_for_tracing` in una lista `controller_tracing:` con gli stessi campi:

```yaml
credentials:
  items:
    - name: tempo-token
      credential_type: tracing
      password: ${TEMPO_TOKEN}

tracing:
  items:
    - name: tempo
      url: https://tempo.example.com:4318
      credential: tempo-token
      service_name: ansibleforms-prod
      sample_percent: 100
```

---

## Cosa viene inviato

Una traccia contiene l'id, il modulo, il tipo, lo stato e il runner del job, la sua pianificazione e se è girato in modalità di controllo, il metodo, la route e lo stato della richiesta che lo ha avviato, e i nomi dei suoi task. Non contiene mai l'utente, i valori dei campi, le credenziali, gli host o l'output: nel nome di un task, gli host e i valori del job di 3 o più caratteri sono sostituiti con `***`. Un nome intero diventa `***` quando ha 500 caratteri o più, o quando il job ha più di 5.000 valori e host da nascondere.

Un playbook lungo mostra solo i suoi primi task: i primi 1.000 eventi, play, task ed errori insieme.

Una richiesta di avvio con un header `traceparent` rende il job parte della traccia del chiamante: una pipeline che avvia un modulo lo mostra nella propria traccia.
