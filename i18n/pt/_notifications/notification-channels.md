---
layout: default
title: Canais de notificação
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /notification-channels/testing.html
permalink: /notification-channels.html
translated_from: a2689812e9677646aa2dec72f0703fc2077f2048
---

# Canais de notificação
{: .no_toc }

Para onde vão emails e mensagens: email, Slack, Teams, Telegram, webhooks
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## O que é um canal

Um canal de notificação é um sítio para onde o AnsibleForms pode enviar uma mensagem: um servidor de email, um canal do Slack, um canal do Microsoft Teams, um chat do Telegram ou qualquer endereço web que aceite JSON. Um admin adiciona os canais uma vez, e os formulários indicam-nos depois nas suas `notifications` e na sua `approval` com `channels:`. Um formulário de patches noturnos pode indicar `ops-teams` e, quando o webhook do Teams muda, altera-o nesse único canal, não em cada formulário.

Uma mensagem que não pode ser enviada é escrita no registo. Nunca faz falhar a tarefa nem a aprovação a que se referia.

---

## Os tipos

Cada canal tem um tipo, escolhido quando o cria. Cada tipo tem aqui a sua própria página:

- [Email](notification-channels/mail.html): email através de um servidor SMTP, a escolha mais comum para os pedidos de aprovação.
- [Microsoft 365](notification-channels/microsoft-365.html): email através do Microsoft 365 com um registo de aplicação em vez de uma palavra-passe, a partir da 7.6.0.
- [Slack](notification-channels/slack.html): uma mensagem num canal do Slack, através de um webhook de entrada.
- [Microsoft Teams](notification-channels/teams.html): um cartão num canal do Teams, através de um webhook do Workflows.
- [Telegram](notification-channels/telegram.html): uma mensagem de um bot num chat do Telegram.
- [Webhook](notification-channels/webhook.html): um pedido JSON para qualquer endpoint HTTP, como uma ferramenta de tickets, construído a partir de um template.

A partir da 7.12.0, um pedido de aprovação enviado para o Slack, o Teams, o Telegram ou por email traz **Aprovar** e **Rejeitar** além da ligação para a tarefa. Ver [Pedidos de aprovação](notifications/approvals.html).

---

## Adicionar um canal

Os canais ficam em **Ligações > Notificações**. A lista mostra o nome de cada canal, o seu tipo e a sua descrição; o servidor de email predefinido tem uma pílula **Predefinido** depois do seu tipo.

**Adicionar canal de notificação** abre uma caixa de diálogo por passos. Primeiro o **Canal**: o seu nome, que é o que os formulários escrevem em `channels:`, e uma descrição opcional. Depois o **Tipo**, que não pode ser alterado mais tarde. Os passos seguintes dependem do tipo e são explicados na sua página: um canal de email pede a sua credencial e o seu remetente, um canal do Slack ou do Teams o seu webhook, um canal do Telegram o seu bot, um webhook o seu endpoint e o seu conteúdo.

Depois de criado, uma linha abre a página própria do canal, com os mesmos passos como separadores depois de **Detalhes**, e **Enviar teste**, **Eliminar** e **Guardar** no canto superior direito. Em **Detalhes**, o interruptor **Ativado** liga ou desliga o canal; um canal desligado é ignorado e o registo di-lo. Um canal de email tem lá também o interruptor **Predefinido**. Ambos são guardados com **Guardar**. O menu da linha oferece as mesmas ações: **Editar**, **Ativar** ou **Desativar**, **Tornar predefinido** para o email, **Enviar teste** e **Eliminar**.

---

## Quem pode alterar os canais

Os admins, e os utilizadores com a opção de função `showConnectionsSettings`. Um utilizador destes não pode escolher uma credencial que só um admin pode indicar (ver [Quem pode alterar uma credencial](credentials.html#who-may-change-a-credential)). Quando altera para onde um canal envia, como o endereço de um webhook ou o endereço da Bot API do Telegram, o canal perde a credencial que indicava, a menos que escolha uma na mesma alteração, para que um token nunca seja enviado para um sítio novo sem que alguém o escolha.

Um canal declarado no [config seed](seed/) é só de leitura nesta página, e continua a poder ser testado. Os canais também podem estar num repositório; ver [Como código](notifications/as-code.html).
