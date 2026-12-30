---
layout: default
title: "Registo do servidor"
nav_order: 10
translated_from: 5a21053e013038afa1d7b7b60663d9c86a2ee0c2
---

# Registo do servidor
{: .no_toc }

Ficheiros de registo, syslog, e durante quanto tempo se mantêm as tarefas e as entradas de auditoria
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Ficheiros de registo

O AnsibleForms escreve dois registos com rotação diária em [`LOG_PATH`](../customization/logging.html#env_LOG_PATH) (`%PERSISTENT_FOLDER%/logs`), comprime os dias anteriores e mantém-nos durante [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS) (90 por predefinição desde a 7.6.0, 30 antes; `0` mantém todos os ficheiros; uma alteração na página de definições aplica-se de imediato):

* `ansibleforms.<date>.log` : tudo a partir de [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL)
* `ansibleforms.errors.<date>.log` : só erros

A consola, lida com `docker logs` ou `kubectl logs`, segue também `LOG_LEVEL` a partir da 7.14.0; até à 7.13 tinha um nível próprio, `LOG_CONSOLE_LEVEL`. A predefinição, `notice`, é a adequada para produção; use `info` ou `debug` só enquanto investiga um problema, e deixe [`ENABLE_DB_QUERY_LOGGING`](../customization/features.html#env_ENABLE_DB_QUERY_LOGGING) desligada. O nível pode ser alterado nas páginas de definições sem reiniciar.

A partir da 7.14.0 o que ainda funciona mas é removido numa versão posterior, como uma definição ou variável antiga, é registado com um nível próprio, `deprecated`, em vez de `warning`. Todos os `LOG_LEVEL` que mantêm os avisos também o mantêm. Uma variável que o AnsibleForms já não lê, como `LOG_CONSOLE_LEVEL`, é ali indicada no arranque enquanto ainda estiver definida.

---

## A página Registo do servidor

A página, em **Observabilidade > Registos**, mostra o registo aos utilizadores com a opção de função `showLogs`. A partir da 7.14.0 é uma tabela com todas as linhas do [período](../observability/#the-period) escolhido ao lado do título, hoje quando se abre, a mais recente primeiro. Os seus cartões comparam o período com o anterior:

| Cartão | O que conta |
|---|---|
| **Entradas** | Todas as linhas do período |
| **Erros** | As linhas de nível `error` e as mais graves |
| **Avisos** | As linhas de nível `warning` |
| **Obsoleto** | As linhas de nível `deprecated` |

O gráfico mostra o mesmo por dia, e um clique num dia mostra só esse dia. A tabela é lida de novo a cada 2 segundos enquanto contém o dia de hoje. As linhas novas esperam enquanto lê as mais antigas, e **Linhas novas** leva-o até elas.

A pesquisa encontra um texto na hora, no nível ou na mensagem, sem distinguir maiúsculas de minúsculas. Uma parte do id de um pedido dá todas as linhas desse pedido. Um clique no cabeçalho de **Hora** filtra por um primeiro e um último dia, que substituem então o período, e no de **Nível** pelos níveis.

**Colunas** esconde colunas, e **Exportar CSV** guarda todas as linhas que a pesquisa e os filtros mantêm, não só a página mostrada. As horas estão no fuso horário das suas [preferências](../profile/preferences.html), mas os dias e as horas do período e do gráfico são os do registo, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

Até à 7.13 a página mostrava um dia de cada vez como texto, as suas últimas `LOG_VIEW_LINES` linhas, com uma pesquisa por expressão regular e um **Transferir** do dia inteiro. Um script continua a obter o ficheiro de um dia de `/api/v2/log/download?date=2026-12-24`, o de hoje sem uma data.

---

## Linhas JSON

Para um coletor de registos como Loki, ELK ou Splunk, defina [`LOG_FORMAT`](../customization/logging.html#env_LOG_FORMAT) como `json`. Cada linha, na consola e nos ficheiros, passa então a ser um objeto JSON em vez de `<time> <level>: <message>`:

```json
{"time":"2026-10-12T08:15:02.113Z","level":"notice","message":"App running on port 8000!","role":"all","host":"forms01"}
```

| Campo | Conteúdo |
|-------|---------|
| `time` | A hora, em ISO 8601 UTC |
| `level` | O nível de registo, `deprecated` incluído (a partir da 7.14.0) |
| `message` | A mensagem |
| `requestId` | O pedido a que a linha pertence, quando foi escrita enquanto servia um |
| `traceId` | O [rastreio](tracing.html) da tarefa a que a linha pertence, nas linhas do lançamento de uma tarefa rastreada (a partir da 7.13.0) |
| `role` | A função do processo, [`AF_ROLE`](scaling.html), ou `all` quando não está definida |
| `host` | O nome do host da máquina ou do contentor onde o processo corre |

Cada pedido recebe um id: o cabeçalho `X-Request-Id` que um reverse proxy enviou, ou um novo. É devolvido no cabeçalho `X-Request-Id` da resposta e incluído em cada linha escrita enquanto o pedido é servido (como `[req <id>]` nas linhas de texto), para que um pedido possa ser seguido pelo registo e associado ao do proxy. Uma alteração na página de definições aplica-se de imediato.

---

## Syslog

Os servidores syslog gerem-se em **Definições > Ligações > Syslog**, para que um servidor syslog ou um SIEM receba o registo à medida que é escrito. Pode adicionar vários servidores, e cada um tem as suas próprias definições:

| Definição | O que faz |
|---------|--------------|
| Ativado | Só os servidores ativados recebem algo, por isso um servidor pode ser pausado sem o eliminar; **Ativar** e **Desativar** no menu da sua linha também o alternam |
| Protocolo | `udp4` (predefinição), `udp6`, `tcp4`, `tcp6`, `tls4`, `tls6`, `unix` ou `unix-connect` |
| Host e porta | O servidor para onde enviar, porta `514` por predefinição; um protocolo `unix` recebe em vez disso um caminho de socket |
| Recebe | O registo do servidor, as entradas de auditoria, ou ambos (a predefinição para um servidor novo) |
| Nível | O nível mais baixo do registo do servidor que recebe, `info` por predefinição; as entradas de auditoria são sempre enviadas. Uma linha `deprecated` é enviada como um aviso |
| Formato | `BSD` (RFC 3164, a predefinição) ou `RFC 5424` |
| Nome da aplicação | O nome que as linhas levam, `AnsibleForms` por predefinição |
| Host de origem | O nome do host que as linhas levam, `localhost` por predefinição |

Uma alteração aplica-se em todos os nós sem reiniciar, e a página do servidor tem um botão **Enviar mensagem de teste** que lhe envia uma mensagem de teste. Um servidor que não está acessível nunca para a aplicação: o erro é escrito na consola.

A partir da 7.3.0, os servidores syslog precisam dos direitos completos de definições, a opção de função [`showSettings`](../repositories/role-options.html): o acesso só às definições de ligações não chega, já que um servidor syslog recebe o registo do servidor e as entradas de auditoria.

As variáveis `LOG_SYSLOG_*` de versões anteriores estão obsoletas desde a 7. O primeiro arranque que encontra [`LOG_SYSLOG_HOST`](../customization/logging.html#env_LOG_SYSLOG_HOST) definida importa-as uma vez como o servidor `syslog`, que recebe o registo do servidor como antes, e a partir daí ignora-as. Remova-as do ambiente depois desse primeiro arranque, e gira o servidor na página de definições.

---

## Retenção

Duas tarefas diárias com uma definição impedem a base de dados de crescer sem limite:

| Variável | Predefinição | Corre às | Remove |
|----------|---------|---------|---------|
| [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS) | `365` | 3:30 | As entradas de auditoria mais antigas do que isto |
| [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS) | `90` | 2:30 | As tarefas terminadas mais antigas do que isto, com a sua saída |

`0` mantém tudo em ambos. Mais dois processos diários fazem limpeza: às 3:00 são removidos os refresh tokens guardados com mais de 30 dias, as revogações de tokens expiradas e os tokens de API expirados, e às 4:00 as [tarefas guardadas](../jobs/stored-jobs.html) cuja validade já passou, ou que ninguém usou durante [`STORED_JOB_UNUSED_DAYS`](../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) (a partir da 7.7.0, `0` por predefinição: nunca). As horas estão no fuso horário de [`LOG_TZ`](../customization/logging.html#env_LOG_TZ), e é o worker que os executa.

Estas são as horas predefinidas. Desde a 7.8.0, cada um deles é um [processo do sistema](../jobs/system-tasks.html) em **Tarefas > Sistema**, onde um administrador altera quando corre, o desliga (a partir da 7.9.0) e vê cada execução com o seu resultado.

A saída das tarefas é normalmente a tabela que mais cresce: a página **Estado** indica o seu tamanho e avisa quando passa de 1 GB sem retenção definida. As tarefas em execução e as que aguardam aprovação nunca são removidas. Escolha uma retenção de tarefas que corresponda aos seus requisitos de auditoria, e mantenha o registo de auditoria pelo menos durante o mesmo tempo.
