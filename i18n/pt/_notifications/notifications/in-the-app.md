---
layout: default
title: "Na aplicação"
nav_order: 4
translated_from: 51e4221fd12c360c915004f63f0edfad73fe34b9
---

# Na aplicação
{: .no_toc }

O sino do cabeçalho e as notificações do seu ambiente de trabalho
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## O sino

O sino do cabeçalho reúne o que está à sua espera, para ver de relance se algo precisa de si. A partir da 7.11.0 mostra uma contagem vermelha de tudo o que espera, e um clique abre um menu que só lista os tipos de coisas que esperam, cada um com a sua contagem laranja. Um clique numa linha abre a página onde o trata.

As linhas, pela ordem em que o menu as mostra:

- **Tarefas em pausa**: tarefas em pausa à espera de continuar. Abre **Tarefas > Em pausa**.
- **Tarefas a aguardar aprovação**: tarefas que aguardam uma aprovação que pode dar. Abre **Tarefas > À espera de aprovação**.
- **Runners a aguardar aprovação**: [runners](../runners/list.html#approving-a-runner) que pediram para se juntar. Abre **Ligações > Runners**.
- **Builders a aguardar aprovação**: [builders](../rte/builder/installing.html#joining-the-controller) que pediram para se juntar. Abre **Ligações > Builders**.
- **Repositórios com pull falhado**: [repositórios](../repositories/adding.html#the-repositories-page) cujo último pull falhou. Abre **Ligações > Repositórios**.
- **Repositórios com push falhado**: repositórios cujo último push falhou. Abre **Ligações > Repositórios**.

Nas tarefas em pausa, um administrador conta as de todos os utilizadores, tal como uma função com `showAllJobLogs` ou `manageAllJobs`; os restantes contam as suas. Nas aprovações, um administrador conta todas as tarefas em espera, os restantes as que podem aprovar, também em nome de um utilizador que substituem; uma tarefa em que já votou deixa de contar. Uma tarefa multistep conta uma vez, não cada um dos seus passos. As linhas de tarefas aparecem aos utilizadores que veem a página Tarefas; as de runners, builders e repositórios às funções com `showSettings` ou `showConnectionsSettings`. Um rótulo segue a sua contagem, **Tarefa em pausa** para uma e **Tarefas em pausa** para várias.

Uma linha sai do menu sozinha assim que a sua causa é tratada: a tarefa retomada ou interrompida, o runner aprovado, o pull seguinte bem-sucedido. As contagens atualizam-se em direto, sem recarregar. Sem nada à espera, o sino não mostra contagem e o seu menu diz **Nada pendente**.

Até à 7.10, o sino só contava as tarefas e os runners a aguardar aprovação.

---

## Notificações no ambiente de trabalho

As notificações no ambiente de trabalho surgem no seu computador, fora do navegador, para que saiba das suas tarefas enquanto trabalha noutro sítio: quando uma termina ou falha, quando um agendamento inicia uma, ou quando uma aguarda a sua aprovação.

Cada utilizador liga-as para o seu próprio navegador em **Perfil > Notificações**: consulte [Notificações](../profile/notifications.html) em O seu perfil.
