---
layout: default
title: Na aplicação
nav_order: 5
translated_from: 460abec2df77506e99752d3f166aab2216ec6bdd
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
- **Builders a aguardar aprovação**: [builders](../rte/builder.html#joining-the-controller) que pediram para se juntar. Abre **Ligações > Builders**.
- **Repositórios com pull falhado**: [repositórios](../repositories/adding.html#the-repositories-page) cujo último pull falhou. Abre **Ligações > Repositórios**.
- **Repositórios com push falhado**: repositórios cujo último push falhou. Abre **Ligações > Repositórios**.

Um admin conta as tarefas de todos os utilizadores, tal como uma função com `showAllJobLogs` ou `manageAllJobs`; os restantes contam as suas. Uma tarefa multistep conta uma vez, não cada um dos seus passos. As linhas de tarefas aparecem aos utilizadores que veem a página Tarefas; as de runners, builders e repositórios às funções com `showSettings` ou `showConnectionsSettings`. Um rótulo segue a sua contagem, **Tarefa em pausa** para uma e **Tarefas em pausa** para várias.

Uma linha sai do menu sozinha assim que a sua causa é tratada: a tarefa retomada ou abortada, o runner aprovado, o pull seguinte bem-sucedido. As contagens atualizam-se em direto, sem recarregar. Sem nada à espera, o sino não mostra contagem e o seu menu diz **Nada pendente**.

Até à 7.10, o sino só contava as tarefas e os runners a aguardar aprovação.

---

## Notificações no ambiente de trabalho

As notificações no ambiente de trabalho aparecem no seu computador, fora do navegador, para que saiba das suas tarefas enquanto trabalha noutra coisa. A partir da 7.12.0 têm a sua própria vista, **Perfil > Notificações**; antes eram o separador **Notificações** de **Perfil > Preferências** (a partir da 7.3.0).

Ligue **Notificações no ambiente de trabalho** para este navegador e escolha o que faz aparecer uma. As opções surgem sob o interruptor quando está ligado, e esperam por **Guardar**.

### O que faz aparecer uma

- **Fim das tarefas**: quando uma tarefa termina, seja como for. As agendadas têm a sua própria opção.
- **Tarefas falhadas**: quando uma tarefa falha, é abortada ou rejeitada, ou termina com um aviso.
- **Tarefas à espera de aprovação**: quando uma tarefa para à espera de aprovação.
- **Início das tarefas agendadas**: quando um agendamento ou Executar mais tarde lança uma tarefa.
- **Fim das tarefas agendadas**: quando termina uma tarefa lançada por um agendamento ou Executar mais tarde.

Cada opção é **Desligado**, as suas, ou as de todos:

- **As minhas tarefas**: as tarefas que lançou. É a opção por omissão de **Fim das tarefas**.
- **Para eu aprovar**: as tarefas que pode aprovar, a opção por omissão para aprovações.
- **Os meus agendamentos**: as tarefas que agendou com Executar mais tarde.
- **Tarefas de todos**, **Todos os agendamentos** e **De todos**: as de qualquer utilizador, agendamentos recorrentes incluídos.

Uma tarefa que corresponde a várias opções avisa uma só vez. Um clique numa notificação abre essa tarefa; um clique numa aprovação abre as tarefas à espera de aprovação.

### Antes de começar

- A sua função tem de lhe permitir ver tarefas (`showJobs`).
- As opções **Tarefas de todos** e semelhantes precisam de uma função que veja todas as tarefas (`showAllJobLogs` ou `manageAllJobs`).
- O navegador pede autorização da primeira vez; permita-a.
- As opções ficam neste navegador; uma escolha anterior à 7.12.0 é mantida.
- Se o navegador bloquear o site, o interruptor fica desligado e diz como o permitir.
- O site tem de estar em `https`: `http` simples não pode mostrar notificações.

### Aprovar e Rejeitar na notificação

- O Chrome e o Edge mostram os botões **Aprovar** e **Rejeitar** numa notificação de aprovação.
- O Firefox e o Safari mostram a notificação sem eles.
- Um site com um certificado autoassinado também não mostra botões.

### Quando chegam

- Só enquanto houver um separador do AnsibleForms aberto, mesmo em segundo plano.
- Uma vez, por muitos separadores que estejam abertos.
- Não para os passos de uma tarefa multistep, só para a própria tarefa.
- Não para a tarefa que está a ver.
- Uma notificação de aprovação fecha-se sozinha quando o job já não espera o seu voto (a partir da 7.12.0).
