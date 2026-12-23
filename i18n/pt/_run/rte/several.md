---
layout: default
title: "Vários runners"
parent: "Runner AnsibleForms"
nav_order: 5
translated_from: 3f3bb9bf35ea9a2d5c4eb67b812d6b73a94008de
---

# Vários runners
{: .no_toc }

Quantas tarefas corre um runner, mais runners, e quando um para ou morre
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Várias tarefas num runner

Um runner corre até [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbooks lado a lado, 10 por predefinição (`0` significa sem limite). Uma tarefa para um runner cheio não é reclamada. Num modo socket, o controlador não a envia enquanto o último relatório de saúde do runner não mostrar nenhuma vaga livre, e um runner que está cheio ou a parar responde `refused` por estar ocupado; em modo base de dados o runner responde `503`. Em ambos os casos, o controlador escreve `Waiting for a free slot on runner <name>` uma vez na saída e volta a oferecer a tarefa a cada 10 segundos, durante no máximo [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) (60 por predefinição). Depois a tarefa falha com *the runner '&lt;name&gt;' stayed busy for 60 minutes (RTE_QUEUE_MINUTES)*. Uma tarefa interrompida enquanto espera termina `aborted` sem nunca chegar ao runner.

---

## Vários runners

O controlador não distribui tarefas pelos runners por si só: cada tarefa vai para um runner, o que o formulário nomeia ou o predefinido. Mais contentores de runner ajudam de duas formas:

* **Como runners próprios** : cada um tem o seu próprio `RTE_NAME` e a sua própria entrada em **Ligações > Runners**: pede para aderir e um administrador aprova-o, ou apresenta um token de adesão (consulte [Pedir para aderir](../runners/list.html#asking-to-join)). Um formulário escolhe um com `runner: <name>`, por exemplo um runner com as coleções da VMware, ou um noutra zona de rede; os outros correm no runner predefinido
* **Como réplicas atrás de um endereço** (só em modo base de dados) : vários contentores de runner com o mesmo `RTE_URL` e o mesmo `RTE_TOKEN`, como os pods atrás de um Service do Kubernetes, partilham um runner, e o endereço distribui as chamadas por eles. Uma réplica cheia responde `503`, e a tentativa seguinte pode ir parar a outra. O controlador acompanha uma tarefa pela base de dados, por isso não importa que réplica responde às suas chamadas de estado

Num modo socket (consulte [Modos](modes.html)), uma entrada em **Ligações > Runners** tem um socket, para um runner: um segundo runner que inicia sessão com o mesmo `RTE_NAME` fica com o socket do primeiro. Dê a cada runner um nome próprio, e deixe os formulários escolher entre eles com `runner:`.

Cada runner em modo base de dados escreve um heartbeat na base de dados a cada 10 segundos, e um que se regista a si próprio verifica a sua linha de runner a cada 30 segundos. Para um runner num modo socket, o nó do controlador que tem o seu socket escreve o heartbeat por ele a cada 20 segundos, enquanto o socket está aberto. A página **Estado** lista todos os runners com a sua versão. O worker remove a entrada que um runner em modo base de dados registou ele próprio quando esse runner não escreveu nenhum heartbeat durante 10 minutos, e quando o predefinido é uma entrada dessas cujo runner parou, o runner seguinte que verifica fica com a predefinição. Um runner do config seed, adicionado à mão ou que aderiu por um socket nunca é removido dessa forma.

---

## Quando um runner para ou morre

O que acontece aos playbooks em execução depende do runner. **Quando um runner Node para.** Com `SIGTERM` (`docker stop`, uma atualização gradual, uma redução de escala) deixa de aceitar tarefas: `/ready` responde `503`, e uma tarefa nova é recusada por estar ocupado (`503` em modo base de dados), por isso o controlador espera, ou em modo base de dados o endereço envia-a para outra réplica. Os playbooks em execução têm [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) para terminar, 25 por predefinição, e depois o runner sai.

**Quando um runner Node morre.** Um runner morto (sem memória, um nó perdido, o fim do tempo de paragem) leva consigo os seus playbooks: nada os passa para outro runner, e nada os volta a correr. As suas tarefas terminam como `abandoned`, pelo próprio runner ou pelo controlador quando ele volta com o mesmo id, que um contentor reiniciado mantém (`rte-<hostname>-<port>`), ou pelo worker, quando o heartbeat do runner tem dois minutos em modo base de dados, ou [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) num modo socket (60 por predefinição). Um playbook que guardou [pontos de controlo](../jobs/pausing.html#resuming-after-a-runner-restart) é pausado em vez disso. Verifique nos hosts geridos o que o playbook fez antes de o lançar de novo.

**Quando um runner AnsibleForms para ou morre.** Um [runner AnsibleForms](runner/) executa as suas tarefas em contentores próprios, que continuam sem ele, por isso para de imediato, sem esperar por elas. Depois de reiniciado, encontra-as e continua a ler onde parou. Encontra-as pelo seu nome de host e pela sua porta: um contentor ou pod novo do runner precisa do mesmo nome de host que o anterior, senão as suas tarefas terminam como `abandoned`, ou ficam em pausa se tiverem pontos de controlo, como acima.

Um contentor de tarefa que é morto enquanto o seu runner está a correr termina a sua tarefa como `failed`, com *the job's container ended without the job's end*. Um que já não existe quando o seu runner volta termina a sua tarefa como `abandoned`, ou deixa-a em pausa se tiver pontos de controlo.

**Enquanto um runner está em baixo.** Num modo socket, uma tarefa nova para ele espera pelo seu socket, até `RTE_QUEUE_MINUTES` e mais um minuto, e depois falha com *no controller node holds a socket to runner '&lt;name&gt;' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?*. Em modo base de dados falha de imediato com *the runner at ... is unreachable*, a menos que outra réplica responda no seu endereço.
