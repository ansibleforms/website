---
layout: default
title: "Aprovações"
nav_order: 5
has_children: true
has_toc: false
translated_from: ba18c917823bc7a7112f5147e4a48d3883fd4a74
---

# Aprovações
{: .no_toc }

Aprovar ou rejeitar as tarefas que aguardam por si, e passar as suas aprovações a outros na sua ausência
{: .fs-6 .fw-300 }

---

Para todos os que aprovam tarefas: o que aguarda por si, e quem responde na sua ausência.

---

## Como funcionam as aprovações

Um formulário pode pedir uma aprovação antes de correr, ou entre dois dos seus passos. A sua tarefa espera então até as pessoas que o formulário indica responderem, e continua ou termina conforme a resposta.

Pode responder na aplicação, ou começar a partir de uma mensagem: a partir da 7.12.0 um pedido no Slack, no Microsoft Teams, no Telegram ou no seu email tem **Aprovar** e **Rejeitar**. Com uma [aplicação do Slack](../notification-channels/slack.html#voting-from-slack) vota no próprio Slack; os outros abrem a tarefa no AnsibleForms, onde confirma (consulte [Onde pode responder](approvals/answering.html#where-you-can-answer)).

Na sua ausência, uma delegação permite que outra pessoa responda por si. A forma como um formulário pede uma aprovação está em [Pontos de aprovação](../forms/approval.html), para quem constrói os formulários.

---

## O que uma aprovação pode fazer

A versão 7.12.0 trouxe tudo isto. O formulário define os aprovadores, as etapas e o limite de tempo; o resto existe em todas as aprovações:

| O quê | O que significa para si | Saiba mais |
|---|---|---|
| **Vários aprovadores (quórum)** | A tarefa espera até um número suficiente de pessoas diferentes a aprovar, como 2 de 3 | [Vários aprovadores](../forms/approval.html#several-approvers) |
| **Etapas** | Um grupo aprova depois de outro, cada etapa com os seus próprios aprovadores e quórum | [Aprovadores e etapas](../forms/approval.html#approvers-and-stages) |
| **Grupos e utilizadores** | Os aprovadores indicam-se por grupo ou por utilizador, além de por função | [Aprovadores e etapas](../forms/approval.html#approvers-and-stages) |
| **Limite de tempo** | Quando ninguém decide a tempo, a tarefa é rejeitada, ou aprovada, automaticamente | [Um limite de tempo](../forms/approval.html#a-time-limit) |
| **Delegação** | Um utilizador, um grupo ou uma função responde por si na sua ausência | [Delegar as suas aprovações](approvals/delegating.html) |
| **Responder a partir de uma mensagem** | O Slack, o Teams, o Telegram e o email trazem **Aprovar** e **Rejeitar** | [Onde pode responder](approvals/answering.html#where-you-can-answer) |
| **Comentários e votos** | Diz porquê, e a tarefa mostra quem votou, quando e por quem | [Quem votou](approvals/answering.html#who-voted) |

Duas regras garantem que uma segunda pessoa verifica: a partir da 7.3.0 não aprova uma tarefa que lançou, e a partir da 7.12.0 não aprova duas etapas da mesma tarefa. Um formulário pode levantar qualquer uma delas.

---

## Nesta secção

Cada tema tem a sua própria página:

| Página | O que abrange |
|---|---|
| [Responder a uma aprovação](approvals/answering.html) | Aprovar ou rejeitar uma tarefa na aplicação, no Slack, ou a partir de uma mensagem no Teams, no Telegram ou no seu email |
| [Delegar as suas aprovações](approvals/delegating.html) | Deixar outra pessoa aprovar por si na sua ausência |
| [Gerir delegações](approvals/managing.html) | Quem pode delegar, e as delegações de todos os utilizadores |
