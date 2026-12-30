---
layout: default
title: "Traces"
nav_order: 12
translated_from: 23f51c3889f160e768d4a396ac55525fe8eb3eb4
---

# Traces
{: .no_toc }

Segueix cada job a Jaeger, Grafana Tempo o una altra eina d'OpenTelemetry
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Què mostra una traça

Des de la 7.13.0, AnsibleForms pot enviar una traça d'[OpenTelemetry](https://opentelemetry.io) de cada job llançat a un o més col·lectors. Mostra en què s'ha anat el temps d'un job:

| Part | Què és |
|---|---|
| La petició | La petició de l'API que va llançar el job. La traça d'un job programat comença amb el job |
| `approval` | El temps que el job va esperar una aprovació |
| `wait for runner` | El temps fins que un runner el va agafar |
| `run` | L'execució en si, amb les tasques del playbook a dins |
| `paused` | El temps que un job va estar en pausa |

Els passos d'un formulari multistep i els nodes d'un workflow són dins del seu job pare. Un job d'AWX, Jenkins, Semaphore o Rundeck mostra una sola execució, amb la cua d'aquell sistema inclosa.

La traça s'envia uns segons després d'acabar el job, o 10 minuts després si és un job abandonat. La pàgina del job en mostra l'id de traça, i també l'API (`trace_id`) i les [línies de registre JSON](logs.html) del seu llançament (`traceId`).

---

## Afegir un col·lector

Afegeix els col·lectors a **Configuració > Connexions > Traces**. Un canvi s'aplica a tots els nodes sense reiniciar, i la traça d'un job va a tots amb el mateix id:

| Camp | Significat |
|---|---|
| URL del col·lector | La seva adreça OTLP/HTTP, normalment el port `4318`, com ara `http://tempo:4318`. S'hi afegeix `/v1/traces` |
| Nom del servei | El nom amb què apareixen les seves traces, `ansibleforms` si és buit |
| Jobs traçats (%) | La part dels jobs dels quals rep la traça, d'1 a 100 |
| Credencial | Una credencial de tipus [Col·lector de traces](../credentials/types.html), només per a un col·lector que demani un token |

**Prova la connexió** li envia una traça de prova. Un col·lector que no respon mai no endarrereix un job: aquella traça es perd, i el registre ho diu.

---

## El token

El token de la credencial s'envia a la capçalera `Authorization`, en la forma que resulta de la credencial:

| Credencial | Què s'envia |
|---|---|
| Un token | `Authorization: Bearer <token>` |
| Un usuari i un token | `Authorization: Basic ...` |
| Un token amb el seu propi esquema, com ara `Api-Token <token>` | `Authorization: Api-Token <token>` |
| Una **Capçalera del token** i un token | Només el token, en aquella capçalera |

---

## Un col·lector a l'entorn

[`OTEL_EXPORTER_OTLP_ENDPOINT`](../customization/features.html#env_OTEL_EXPORTER_OTLP_ENDPOINT) defineix en canvi un col·lector a l'entorn, i les altres variables `OTEL_*` només es refereixen a aquest:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4318
OTEL_SERVICE_NAME=ansibleforms-prod
```

Defineix-les a cada node controlador, al worker i en un runner en mode base de dades. S'apliquen en reiniciar, i el col·lector apareix a **Configuració > Connexions > Traces**, només de lectura.

---

## Com a codi

El [config seed](../seed/) declara els col·lectors a la seva secció `tracing`, i un [repositori git](../repositories/config-as-code.html) amb `use_for_tracing`, en una llista `controller_tracing:` amb els mateixos camps:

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

## Què s'envia

Una traça conté l'id, el formulari, el tipus, l'estat i el runner del job, la seva programació i si s'ha executat en mode check, el mètode, la ruta i l'estat de la petició que el va llançar, i els noms de les seves tasques. Mai no conté l'usuari, els valors dels camps, les credencials, els hosts ni la sortida: al nom d'una tasca, els hosts i els valors del job de 3 caràcters o més se substitueixen per `***`. Un nom sencer es converteix en `***` quan té 500 caràcters o més, o quan el job té més de 5.000 valors i hosts per amagar.

Un playbook llarg només mostra les seves primeres tasques: els primers 1.000 esdeveniments, comptant-hi plays, tasques i errors.

Una petició de llançament amb una capçalera `traceparent` fa que el job formi part de la traça de qui crida: un pipeline que llança un formulari el mostra a la seva pròpia traça.
