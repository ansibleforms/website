---
layout: default
title: "Monitorização"
nav_order: 11
translated_from: eb4051fff9881653c2faae1c2c889e57a29a4add
---

# Monitorização
{: .no_toc }

Sondas de saúde para um balanceador de carga ou para o Kubernetes, e métricas do Prometheus
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Sondas de saúde

Dois endpoints dizem a um balanceador de carga, a um healthcheck de contentor ou ao Kubernetes se um processo pode receber tráfego. Nenhum precisa de início de sessão, e nenhum devolve nada sobre a configuração:

| Endpoint | Responde | Use-o para |
|----------|---------|------------|
| `/api/v2/live` | `200` com `{"status":"live"}` enquanto o processo estiver a correr | Uma sonda de liveness: reinicie o processo quando deixar de responder |
| `/api/v2/ready` | `200` com `{"status":"ready"}`, ou `503` com `{"status":"not ready","reason":"..."}` | Uma sonda de readiness: envie tráfego só para processos prontos |

Um processo está pronto quando se verifica tudo isto:

* não está a encerrar (`stopping`)
* a base de dados responde (`database unreachable`)
* o esquema existe (`schema not provisioned`) e está completo, com todas as tabelas, colunas e índices desta versão (`schema not upgraded`); esta última verificação fica em cache durante 30 segundos, por isso uma sonda a cada poucos segundos continua barata

Com um [`BASE_URL`](../customization/server.html#env_BASE_URL), os caminhos começam por ele, por exemplo `/ansibleforms/api/v2/ready`. Um [runner AnsibleForms](../rte/runner/), incluindo o runner Node, responde às mesmas sondas em `/live` e `/ready`, sem a verificação de esquema completo; não está pronto enquanto esvazia as suas tarefas no encerramento, para que não lhe seja enviada nenhuma tarefa nova. Um runner de saída também não está pronto (`not connected to the controller`) até o seu socket para o controlador estar aberto. Um processo iniciado com `AF_ROLE=worker` não tem interface web: responde só a `/api/v2/version` e `/health` para o healthcheck do seu contentor. Consulte [Escalabilidade](scaling.html) para as funções.

---

## Métricas do Prometheus

Defina [`METRICS_TOKEN`](../customization/features.html#env_METRICS_TOKEN) com uma string aleatória longa para servir métricas do Prometheus. Um processo que serve a aplicação web responde em `/api/v2/metrics`, um [runner Node](../rte/run.html) em `/metrics`; o runner AnsibleForms não serve métricas:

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

Sem `METRICS_TOKEN` os endpoints respondem `404`, como se não existissem, e um pedido sem o cabeçalho `Authorization: Bearer <token>` correto recebe `401`. Cada processo reporta os seus próprios valores, por isso recolha cada um:

| Métrica | O que mede |
|--------|------------------|
| `af_process_*`, `af_nodejs_*` | O processo: CPU, memória, atraso do event loop, recolha de lixo |
| `af_http_requests_total{route,method,status}` | Os pedidos servidos |
| `af_http_request_duration_seconds{route}` | Quanto tempo demoraram |
| `af_jobs{status}` | Tarefas em execução (`running`) ou a aguardar aprovação (`approve`) neste momento |
| `af_jobs_ended_24h{status}` | Tarefas que terminaram nas últimas 24 horas, por estado |
| `af_nodes{role,alive}` | Os processos registados na base de dados, por função, vivos ou não |
| `af_login_failures_total`, `af_login_lockouts_total` | Inícios de sessão falhados e bloqueios de conta |
| `af_rte_running_jobs`, `af_rte_max_jobs` | Num runner Node: os playbooks que corre agora, e quantos pode correr ao mesmo tempo |
| `af_rte_socket_connected` | Num runner Node num modo socket: `1` enquanto o seu socket está aberto, `0` quando não está |

Os valores das tarefas e dos nós são lidos da base de dados em cada recolha. Quando a base de dados não responde ficam de fora, e a recolha continua a ter sucesso com as outras métricas.
