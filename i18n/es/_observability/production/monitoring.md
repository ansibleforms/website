---
layout: default
title: "Monitorización"
nav_order: 11
translated_from: eb4051fff9881653c2faae1c2c889e57a29a4add
---

# Monitorización
{: .no_toc }

Sondas de salud para un balanceador de carga o Kubernetes, y métricas de Prometheus
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Sondas de salud

Dos endpoints indican a un balanceador de carga, al healthcheck de un contenedor o a Kubernetes si un proceso puede recibir tráfico. Ninguno necesita inicio de sesión, y ninguno devuelve nada sobre la configuración:

| Endpoint | Responde | Úsalo para |
|----------|---------|------------|
| `/api/v2/live` | `200` con `{"status":"live"}` mientras el proceso esté en marcha | Una sonda de liveness: reinicia el proceso cuando deje de responder |
| `/api/v2/ready` | `200` con `{"status":"ready"}`, o `503` con `{"status":"not ready","reason":"..."}` | Una sonda de readiness: envía tráfico solo a los procesos listos |

Un proceso está listo cuando se cumple todo esto:

* no se está apagando (`stopping`)
* la base de datos responde (`database unreachable`)
* el esquema existe (`schema not provisioned`) y está completo, con todas las tablas, columnas e índices de esta versión (`schema not upgraded`); esta última comprobación se guarda en caché durante 30 segundos, así que una sonda cada pocos segundos sigue siendo barata

Bajo un [`BASE_URL`](../customization/server.html#env_BASE_URL) las rutas empiezan por él, por ejemplo `/ansibleforms/api/v2/ready`. Un [runner de AnsibleForms](../rte/runner/), incluido el runner de Node, responde a las mismas sondas en `/live` y `/ready`, sin la comprobación de que el esquema esté completo; no está listo mientras vacía sus trabajos al apagarse, así que no se le envía ningún trabajo nuevo. Un runner saliente tampoco está listo (`not connected to the controller`) hasta que su socket hacia el controlador está abierto. Un proceso arrancado con `AF_ROLE=worker` no tiene interfaz web: solo responde a `/api/v2/version` y a `/health` para el healthcheck de su contenedor. Consulta [Escalado](scaling.html) para los roles.

---

## Métricas de Prometheus

Define [`METRICS_TOKEN`](../customization/features.html#env_METRICS_TOKEN) como una cadena aleatoria larga para servir métricas de Prometheus. Un proceso que sirve la aplicación web responde en `/api/v2/metrics`, un [runner de Node](../rte/run.html) en `/metrics`; el runner de AnsibleForms no sirve métricas:

```yaml
scrape_configs:
  - job_name: ansibleforms
    metrics_path: /api/v2/metrics
    authorization:
      type: Bearer
      credentials: <METRICS_TOKEN>
    static_configs:
      - targets: ['forms01.example.com:8000']
```

Sin `METRICS_TOKEN` los endpoints responden `404`, como si no existieran, y una petición sin la cabecera `Authorization: Bearer <token>` correcta recibe `401`. Cada proceso informa de sus propias cifras, así que recoge las de todos:

| Métrica | Qué mide |
|--------|------------------|
| `af_process_*`, `af_nodejs_*` | El proceso: CPU, memoria, retardo del bucle de eventos, recolección de basura |
| `af_http_requests_total{route,method,status}` | Las peticiones atendidas |
| `af_http_request_duration_seconds{route}` | Cuánto tardaron |
| `af_jobs{status}` | Los trabajos en ejecución (`running`) o pendientes de aprobación (`approve`) en este momento |
| `af_jobs_ended_24h{status}` | Los trabajos que terminaron en las últimas 24 horas, por estado |
| `af_nodes{role,alive}` | Los procesos registrados en la base de datos, por rol, vivos o no |
| `af_login_failures_total`, `af_login_lockouts_total` | Los inicios de sesión fallidos y los bloqueos de cuenta |
| `af_rte_running_jobs`, `af_rte_max_jobs` | En un runner de Node: los playbooks que ejecuta ahora, y cuántos puede ejecutar a la vez |
| `af_rte_socket_connected` | En un runner de Node en un modo socket: `1` mientras su socket está abierto, `0` cuando no |

Las cifras de trabajos y de nodos se leen de la base de datos en cada recogida. Cuando la base de datos no responde se omiten, y la recogida se completa igualmente con las demás métricas.
