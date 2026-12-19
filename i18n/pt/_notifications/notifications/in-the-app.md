---
layout: default
title: Na aplicação
nav_order: 5
translated_from: 45f90308998e24f9f01e592208e67ae5d65511d7
---

# Na aplicação
{: .no_toc }

O sino do cabeçalho e as notificações do seu ambiente de trabalho
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## O sino

A partir da 7.12.0 o sino do cabeçalho reúne o que está à sua espera, com uma contagem vermelha do total.

Um clique abre sempre o seu menu, que só lista as linhas com algo à espera, cada uma com uma contagem laranja, por esta ordem:

| Linha | Conta | Mostrada a | Um clique abre |
|---|---|---|---|
| **Tarefas em pausa** | As tarefas em pausa que vê em **Em pausa**: todas para um administrador ou uma função com `showAllJobLogs` ou `manageAllJobs`, senão as suas. Uma tarefa multistep conta uma vez, não os seus passos | Os utilizadores que veem a página Tarefas | **Tarefas > Em pausa** |
| **Tarefas a aguardar aprovação** | As tarefas que aguardam uma aprovação que uma das suas funções pode dar, todas para um administrador | Os utilizadores que veem a página Tarefas | **Tarefas > À espera de aprovação** |
| **Runners a aguardar aprovação** | Os [runners que pediram para se juntar](../runners/list.html#approving-a-runner) | As funções com `showSettings` ou `showConnectionsSettings` | **Ligações > Runners** |
| **Builders a aguardar aprovação** | Os [builders que pediram para se juntar](../rte/builder.html#joining-the-controller) | As mesmas | **Ligações > Builders** |
| **Repositórios com pull falhado** | Os [repositórios](../repositories/adding.html#the-repositories-page) cujo último pull falhou | As mesmas | **Ligações > Repositórios** |
| **Repositórios com push falhado** | Os repositórios cujo último push falhou | As mesmas | **Ligações > Repositórios** |

O rótulo de uma linha segue a sua contagem: **Tarefa em pausa** para uma, **Tarefas em pausa** para várias, e assim em cada linha.

Uma linha sai do menu sozinha assim que a sua causa é tratada: a tarefa retomada ou abortada, a tarefa, o runner ou o builder aprovado ou rejeitado, o pull ou push seguinte bem-sucedido. As contagens atualizam-se em direto, sem recarregar.

Sem nada à espera, o sino não mostra contagem e o seu menu mostra uma só linha cinzenta com um visto, **Nada pendente**.

Até à 7.11 o sino só contava as tarefas e os runners a aguardar aprovação, e abria a sua lista quando só esperava um dos dois.

---

## Notificações no ambiente de trabalho

As notificações de ambiente de trabalho ligam-se em **Perfil > Preferências**.

A partir da 7.3.0, o separador **Notificações** liga as notificações no ambiente de trabalho neste navegador, para os utilizadores cuja função define `showJobs`.

O navegador pede a sua autorização da primeira vez. Quando bloqueia as notificações do site, o interruptor fica desligado e diz como as permitir, e um site em `http` simples não as pode mostrar de todo. Depois de ligadas, chega uma notificação:

| Quando | O que diz | Um clique nela |
|---|---|---|
| Uma tarefa que lançou termina | O formulário e o seu resultado, como *Patch Linux servers: Bem-sucedidas*, com o número e a duração da tarefa | Traz o separador para a frente nessa tarefa |
| Uma tarefa aguarda a sua aprovação | O formulário, o número da tarefa e quem a lançou, com os botões **Aprovar** e **Rejeitar** | Abre as tarefas à espera de aprovação |

Os botões **Aprovar** e **Rejeitar** aparecem no Chrome e no Edge; o Firefox e o Safari mostram a notificação sem eles, tal como um site com um certificado autoassinado, já que os botões precisam de um service worker. As notificações só chegam enquanto houver um separador do AnsibleForms aberto, mesmo em segundo plano: não é enviado nada depois de todos os separadores estarem fechados. Cada uma aparece uma vez, por muitos separadores que estejam abertos, e os passos de uma tarefa multistep e a tarefa que está a ver ficam em silêncio.
