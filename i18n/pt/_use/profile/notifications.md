---
layout: default
title: "Notificações"
parent: "O seu perfil"
nav_order: 3
translated_from: 0c0a78f481f285877b81ca554bc2f7f54db22cd4
---

# Notificações
{: .no_toc }

Notificações no ambiente de trabalho sobre as suas tarefas, e que tarefas fazem aparecer uma
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos os que acompanham tarefas: saber delas no ambiente de trabalho enquanto trabalham noutra janela.

A partir da 7.12.0 esta é uma vista própria, **Perfil > Notificações**. Antes era um separador em **Perfil > Preferências** (a partir da 7.3.0). Só aparece se a sua função lhe permitir ver tarefas (`showJobs`).

---

## Ligá-las

Ligue **Notificações no ambiente de trabalho**, escolha o que faz aparecer uma, e depois **Guardar**. As opções surgem sob o interruptor quando está ligado.

- O navegador pede autorização da primeira vez; permita-a.
- As opções ficam neste navegador, por isso defina-as de novo noutro. Uma escolha anterior à 7.12.0 é mantida.
- Se o navegador bloquear o site, o interruptor fica desligado e di-lo: permita as notificações nas definições do navegador para o site, e depois volte a ligá-lo.
- O site tem de estar em `https`: `http` simples não pode mostrar notificações.

---

## O que faz aparecer uma

Cada acontecimento tem a sua própria opção, e está **Desligado**, ligado para as suas tarefas, ou para as de todos:

| Evento | Quando | Opções | De início |
|---|---|---|---|
| **Fim das tarefas** | Termina uma tarefa que nenhum agendamento nem **Executar mais tarde** lançou, seja como for | **As minhas tarefas**, **Tarefas de todos** | **As minhas tarefas** |
| **Tarefas falhadas** | Uma tarefa, também uma agendada, falha, é interrompida, rejeitada ou abandonada, ou termina com um aviso | **As minhas tarefas**, **Tarefas de todos** | **Desligado** |
| **Início das tarefas agendadas** | Um agendamento ou **Executar mais tarde** lança uma tarefa | **Os meus agendamentos**, **Todos os agendamentos** | **Desligado** |
| **Fim das tarefas agendadas** | Termina uma tarefa lançada por um agendamento ou por **Executar mais tarde** | **Os meus agendamentos**, **Todos os agendamentos** | **Desligado** |
| **Tarefas à espera de aprovação** | Uma tarefa para à espera de uma aprovação | **Para eu aprovar**, **De todos** | **Para eu aprovar** |

- **Os meus agendamentos** são as tarefas que planeou com **Executar mais tarde**. Os agendamentos recorrentes não pertencem a ninguém, por isso só **Todos os agendamentos** os inclui.
- **Para eu aprovar** são as tarefas que pode aprovar.
- As opções **De todos** e semelhantes só aparecem se a sua função vir todas as tarefas (`showAllJobLogs` ou `manageAllJobs`).

Uma tarefa que corresponde a várias opções avisa uma só vez.

---

## Quando chegam

É a própria aplicação que as faz aparecer, por isso tem de estar aberta:

- Só enquanto houver um separador do AnsibleForms aberto, mesmo em segundo plano.
- Uma vez, por muitos separadores que estejam abertos.
- Não para os passos de uma tarefa multistep, só para a própria tarefa.
- Não para a tarefa que está a ver, nem para a aprovação de uma tarefa que lançou.

Um clique numa notificação abre a sua tarefa; um clique numa aprovação abre as tarefas à espera de aprovação.

---

## Aprovar e Rejeitar na notificação

No Chrome e no Edge, a notificação de uma aprovação tem **Aprovar** e **Rejeitar**, que votam de imediato, sem comentário.

- O Firefox e o Safari mostram a notificação sem eles.
- Um site com um certificado autoassinado também não mostra botões.
- A partir da 7.12.0 fecha-se sozinha quando a tarefa já não espera o seu voto.

As outras formas de responder estão em [Responder a uma aprovação](approvals/answering.html#where-you-can-answer).
