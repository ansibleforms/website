---
layout: default
title: "Responder a uma aprovação"
parent: "Aprovações"
nav_order: 1
translated_from: 16ac16af03f0b2145e691a5a13d33168d1b54aef
---

# Responder a uma aprovação
{: .no_toc }

Aprovar ou rejeitar uma tarefa na aplicação, no Slack, ou a partir de uma mensagem no Teams, no Telegram ou no seu email
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos os que aprovam tarefas: onde lhe chegam os pedidos, como responder, e o que faz a sua resposta.

---

## As tarefas que aguardam por si

Um formulário pode ter um [ponto de aprovação](../../forms/approval.html): a sua tarefa para aí, no estado `approve`, até as pessoas que ele indica responderem. Fica a saber em vários sítios:

- **O sino** no cabeçalho conta as tarefas a aguardar uma aprovação que pode dar (consulte [Na aplicação](../../notifications/in-the-app.html)).
- **Tarefas > À espera de aprovação** lista-as.
- **Uma notificação no ambiente de trabalho**, quando as ligou (consulte [Notificações](../notifications.html)).
- **Uma mensagem** no Slack, no Microsoft Teams, no Telegram ou no seu email, quando o formulário a envia para lá.

---

## Onde pode responder

A partir da 7.12.0 uma mensagem também traz **Aprovar** e **Rejeitar**, para que possa começar onde quer que a leia:

| Onde | O que fazem Aprovar e Rejeitar |
|---|---|
| **A aplicação** | Decidir na revisão da tarefa, com um comentário se quiser |
| **Slack**, através de uma aplicação do Slack | Votar no próprio Slack, depois de o Slack lhe pedir que confirme |
| **Slack**, através de um webhook | Abrir a revisão da tarefa no AnsibleForms, onde confirma |
| **Microsoft Teams** | Abrir a revisão da tarefa no AnsibleForms, onde confirma |
| **Telegram** | Abrir a revisão da tarefa no AnsibleForms, onde confirma; são ligações no texto |
| **Email** | Abrir a revisão da tarefa no AnsibleForms, onde confirma |
| **Uma notificação no ambiente de trabalho**, no Chrome e no Edge | Votar de imediato, sem abrir a aplicação |

Se não tiver sessão iniciada, uma ligação leva-o primeiro pelo início de sessão, e depois à revisão. Uma ligação cuja aprovação já está decidida di-lo e não altera nada.

Um administrador escolhe como funciona o Slack ao adicionar o canal (consulte [Votar a partir do Slack](../../notification-channels/slack.html#voting-from-slack)). Para votar no Slack, a sua conta do Slack precisa do mesmo endereço de email que o seu utilizador do AnsibleForms. Se inicia sessão através de um diretório ou de início de sessão único, tem de já ter iniciado sessão no AnsibleForms antes. O aspeto de cada mensagem está em [Pedidos de aprovação](../../notifications/approvals.html).

---

## Aprovar ou rejeitar

**Rever aprovação**, na página da tarefa ou no seu menu da linha, mostra o que é pedido, o formulário, quem lançou a tarefa e quando. Mostra também quantas aprovações tem até ao momento e quando expira, se o formulário o definir ou, a partir da 7.14.0, se a instância tiver um [limite de tempo](../../forms/approval.html#a-time-limit).

| Resposta | O que acontece |
|---|---|
| **Aprovar** | A tarefa continua, ou espera pelos outros aprovadores ou pela sua etapa seguinte |
| **Rejeitar** | A tarefa termina como `rejected`, digam o que disserem os outros aprovadores. Num [workflow](../../workflows/running.html#approvals) só a aprovação falha, e o workflow continua pelas suas ligações *em caso de falha* |

A partir da 7.12.0 pode acrescentar um **Comentário**, como um número de ticket ou o motivo de uma rejeição. Fica guardado com o seu voto. Um voto a partir do Slack ou de uma notificação no ambiente de trabalho não tem comentário.

Vota uma vez em cada aprovação, e não pode mudar o seu voto depois.

---

## O que não pode aprovar

Um aprovador pode ser recusado em dois casos, para que mais de uma pessoa verifique uma tarefa:

- **Uma tarefa que lançou**, a menos que o seu formulário defina `allowSelf`. Se for um dos seus aprovadores, pode ainda assim rejeitá-la, para a retirar.
- **Uma segunda etapa da mesma tarefa** (a partir da 7.12.0), quando aprovou uma anterior, a menos que o seu formulário defina `allowSameApprover`.

Nenhum se aplica a um administrador, que pode aprovar qualquer tarefa.

---

## Vários aprovadores, etapas e limites de tempo

A partir da 7.12.0 um formulário pode pedir mais de uma resposta, ou uma resposta dentro de um prazo:

- **Vários aprovadores**: a tarefa espera até um número suficiente de pessoas diferentes a aprovar, como 2 de 3. Uma rejeição basta para a recusar.
- **Etapas**: um grupo aprova depois de outro, como um chefe de equipa e depois os DBAs. É consultado quando a sua etapa começa.
- **Um limite de tempo**: quando ninguém decide a tempo, a tarefa é rejeitada ou aprovada automaticamente, conforme diz o formulário.

Na sua ausência, outra pessoa pode responder por si: consulte [Delegar as suas aprovações](delegating.html). A forma como um formulário define o resto está em [Pontos de aprovação](../../forms/approval.html#approvers-and-stages).

---

## Quem votou

A partir da 7.12.0 a página da tarefa lista os **Votos**: quem aprovou ou rejeitou, quando, por quem se era um delegado, e o seu comentário. Com etapas, mostra cada etapa e em que ponto está.

A saída da tarefa também o diz, como `approved by maria, 1 of 2`, e `in Slack` para um voto dado lá. O Telegram, e o Slack quando funciona através da sua aplicação, editam a sua mensagem a cada voto; o Teams e um webhook do Slack recebem uma mensagem curta quando uma etapa é decidida.

Os votos sobrevivem à tarefa: são mantidos quando ela é limpa. Um administrador, ou quem possa ver o registo de auditoria, lê-os todos na API com `GET /api/v2/approval-votes`.
