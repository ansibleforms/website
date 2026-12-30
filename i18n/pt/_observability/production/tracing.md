---
layout: default
title: "Rastreio"
nav_order: 12
translated_from: 23f51c3889f160e768d4a396ac55525fe8eb3eb4
---

# Rastreio
{: .no_toc }

Acompanhar cada job no Jaeger, no Grafana Tempo ou noutra ferramenta OpenTelemetry
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## O que mostra um rastreio

A partir da 7.13.0, o AnsibleForms pode enviar um rastreio [OpenTelemetry](https://opentelemetry.io) de cada job lançado para um ou mais coletores. Mostra em que se gastou o tempo de um job:

| Parte | O que é |
|---|---|
| O pedido | O pedido da API que lançou o job. O rastreio de um job agendado começa com o job |
| `approval` | O tempo que o job esperou por uma aprovação |
| `wait for runner` | O tempo até um runner o receber |
| `run` | A própria execução, com as tarefas do playbook dentro |
| `paused` | O tempo que um job esteve em pausa |

Os passos de um formulário multistep e os nós de um workflow ficam dentro do seu job pai. Um job no AWX, Jenkins, Semaphore ou Rundeck mostra uma única execução, com a fila desse sistema incluída.

O rastreio é enviado alguns segundos depois de o job terminar, ou 10 minutos depois no caso de um job abandonado. A página do job mostra o seu id de rastreio, tal como a API (`trace_id`) e as [linhas de registo JSON](logs.html) do seu lançamento (`traceId`).

---

## Adicionar um coletor

Adicione os coletores em **Definições > Ligações > Rastreio**. Uma alteração aplica-se em todos os nós sem reiniciar, e o rastreio de um job vai para todos com o mesmo id:

| Campo | Significado |
|---|---|
| URL do coletor | O seu endereço OTLP/HTTP, normalmente a porta `4318`, como `http://tempo:4318`. É-lhe acrescentado `/v1/traces` |
| Nome do serviço | O nome com que aparecem os seus rastreios, `ansibleforms` se estiver vazio |
| Jobs rastreados (%) | A parte dos jobs cujo rastreio recebe, de 1 a 100 |
| Credencial | Uma credencial do tipo [Coletor de rastreios](../credentials/types.html), só para um coletor que peça um token |

**Testar ligação** envia-lhe um rastreio de teste. Um coletor que não responde nunca atrasa um job: esse rastreio perde-se, e o registo di-lo.

---

## O token

O token da credencial é enviado no cabeçalho `Authorization`, na forma que resulta da credencial:

| Credencial | O que é enviado |
|---|---|
| Um token | `Authorization: Bearer <token>` |
| Um utilizador e um token | `Authorization: Basic ...` |
| Um token com o seu próprio esquema, como `Api-Token <token>` | `Authorization: Api-Token <token>` |
| Um **Cabeçalho do token** e um token | Só o token, nesse cabeçalho |

---

## Um coletor no ambiente

[`OTEL_EXPORTER_OTLP_ENDPOINT`](../customization/features.html#env_OTEL_EXPORTER_OTLP_ENDPOINT) define antes um coletor no ambiente, e as outras variáveis `OTEL_*` dizem respeito só a esse:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4318
OTEL_SERVICE_NAME=ansibleforms-prod
```

Defina-as em cada nó controlador, no worker e num runner em modo base de dados. Aplicam-se ao reiniciar, e o coletor aparece em **Definições > Ligações > Rastreio**, só de leitura.

---

## Como código

O [config seed](../seed/) declara os coletores na sua secção `tracing`, e um [repositório git](../repositories/config-as-code.html) com `use_for_tracing` numa lista `controller_tracing:` com os mesmos campos:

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

## O que é enviado

Um rastreio contém o id, o formulário, o tipo, o estado e o runner do job, o seu agendamento e se correu em modo de verificação, o método, a rota e o estado do pedido que o lançou, e os nomes das suas tarefas. Nunca contém o utilizador, os valores dos campos, as credenciais, os hosts nem a saída: no nome de uma tarefa, os hosts e os valores do job com 3 ou mais caracteres são substituídos por `***`. Um nome inteiro passa a `***` quando tem 500 caracteres ou mais, ou quando o job tem mais de 5000 valores e hosts a ocultar.

Um playbook longo mostra só as suas primeiras tarefas: os primeiros 1000 eventos, contando em conjunto os seus plays, tarefas e falhas.

Um pedido de lançamento com um cabeçalho `traceparent` torna o job parte do rastreio de quem o chamou: um pipeline que lança um formulário mostra-o no seu próprio rastreio.
