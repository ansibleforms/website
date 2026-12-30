---
layout: default
title: "Trazas"
nav_order: 12
translated_from: 23f51c3889f160e768d4a396ac55525fe8eb3eb4
---

# Trazas
{: .no_toc }

Sigue cada job en Jaeger, Grafana Tempo u otra herramienta de OpenTelemetry
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Qué muestra una traza

Desde la 7.13.0, AnsibleForms puede enviar una traza de [OpenTelemetry](https://opentelemetry.io) de cada job lanzado a uno o varios colectores. Muestra en qué se fue el tiempo de un job:

| Parte | Qué es |
|---|---|
| La petición | La petición de la API que lanzó el job. La traza de un job programado empieza con el job |
| `approval` | El tiempo que el job esperó una aprobación |
| `wait for runner` | El tiempo hasta que un runner lo tomó |
| `run` | La ejecución en sí, con las tareas del playbook dentro |
| `paused` | El tiempo que un job estuvo en pausa |

Los pasos de un formulario multistep y los nodos de un workflow van dentro de su job padre. Un job de AWX, Jenkins, Semaphore o Rundeck muestra una sola ejecución, con la cola de ese sistema incluida.

La traza se envía unos segundos después de terminar el job, o 10 minutos después si es un job abandonado. La página del job muestra su id de traza, y también la API (`trace_id`) y las [líneas de registro JSON](logs.html) de su lanzamiento (`traceId`).

---

## Añadir un colector

Añade los colectores en **Configuración > Conexiones > Trazas**. Un cambio se aplica en todos los nodos sin reiniciar, y la traza de un job va a todos ellos con el mismo id:

| Campo | Significado |
|---|---|
| URL del colector | Su dirección OTLP/HTTP, normalmente el puerto `4318`, como `http://tempo:4318`. Se le añade `/v1/traces` |
| Nombre del servicio | El nombre con el que aparecen sus trazas, `ansibleforms` si está vacío |
| Jobs trazados (%) | La parte de los jobs cuya traza recibe, de 1 a 100 |
| Credencial | Una credencial de tipo [Colector de trazas](../credentials/types.html), solo para un colector que pida un token |

**Probar conexión** le envía una traza de prueba. Un colector que no responde nunca retrasa un job: esa traza se pierde, y el registro lo dice.

---

## El token

El token de la credencial se envía en la cabecera `Authorization`, en la forma que resulta de la credencial:

| Credencial | Qué se envía |
|---|---|
| Un token | `Authorization: Bearer <token>` |
| Un usuario y un token | `Authorization: Basic ...` |
| Un token con su propio esquema, como `Api-Token <token>` | `Authorization: Api-Token <token>` |
| Una **Cabecera del token** y un token | Solo el token, en esa cabecera |

---

## Un colector en el entorno

[`OTEL_EXPORTER_OTLP_ENDPOINT`](../customization/features.html#env_OTEL_EXPORTER_OTLP_ENDPOINT) define en su lugar un colector en el entorno, y las demás variables `OTEL_*` se refieren solo a ese:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4318
OTEL_SERVICE_NAME=ansibleforms-prod
```

Defínelas en cada nodo controlador, en el worker y en un runner en modo base de datos. Se aplican al reiniciar, y el colector aparece en **Configuración > Conexiones > Trazas**, de solo lectura.

---

## Como código

El [config seed](../seed/) declara los colectores en su sección `tracing`, y un [repositorio git](../repositories/config-as-code.html) con `use_for_tracing`, en una lista `controller_tracing:` con los mismos campos:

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

## Qué se envía

Una traza contiene el id, el formulario, el tipo, el estado y el runner del job, su programación y si se ejecutó en modo de comprobación, el método, la ruta y el estado de la petición que lo lanzó, y los nombres de sus tareas. Nunca contiene el usuario, los valores de los campos, las credenciales, los hosts ni la salida: en el nombre de una tarea, los hosts y los valores del job de 3 caracteres o más se sustituyen por `***`. Un nombre entero se convierte en `***` cuando tiene 500 caracteres o más, o cuando el job tiene más de 5000 valores y hosts que ocultar.

Un playbook largo muestra solo sus primeras tareas: los primeros 1000 eventos, contando juntos sus plays, tareas y fallos.

Una petición de lanzamiento con una cabecera `traceparent` hace que el job forme parte de la traza de quien llama: un pipeline que lanza un formulario lo muestra en su propia traza.
