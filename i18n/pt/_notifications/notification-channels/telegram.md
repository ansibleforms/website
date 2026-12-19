---
layout: default
title: Telegram
parent: Canais de notificação
nav_order: 3
translated_from: e5901e558d29fbb2fcd9d548dc4babcfe7c96fdd
---

# Telegram
{: .no_toc }

Uma mensagem de um bot num chat, grupo ou canal do Telegram
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Para que serve

Um canal do Telegram faz um bot seu publicar num chat, grupo ou canal do Telegram, por exemplo o grupo de piquete: uma execução noturna de patches que falhou, ou um pedido de aprovação com as suas ligações. O AnsibleForms chama a Bot API do Telegram; o Telegram nunca precisa de chegar ao AnsibleForms.

---

## O que precisa primeiro

Um bot e o id do chat onde publica:

1. No Telegram, fale com o **@BotFather**, envie `/newbot` e siga as suas perguntas. Responde com o token do bot, como `123456789:AAE...`.
2. Adicione o bot ao grupo ou canal onde deve publicar. Num canal, torne-o um admin que pode publicar mensagens.
3. Descubra o id do chat: envie uma mensagem no grupo, depois abra `https://api.telegram.org/bot<token>/getUpdates` num navegador e leia `chat.id` na resposta. O id de um grupo ou de um canal é um número negativo, como `-1001234567890`.

No AnsibleForms, guarde o token numa credencial: em [Ligações > Credenciais](../credentials.html), crie uma credencial **api** cuja palavra-passe é o token do bot.

---

## Adicioná-lo

Em **Ligações > Notificações**, **Adicionar canal de notificação**, dê-lhe um nome como `oncall-telegram`, e escolha o tipo **Telegram**. Seguem-se dois passos:

- **Credenciais**: o **Token do bot**, a credencial api que criou.
- **Bot**: o **Id do chat** onde o bot publica, e o **Endereço da Bot API**, que deixa vazio a menos que tenha um servidor Bot API próprio; vazio significa `api.telegram.org`.

---

## O que publica

Cada mensagem tem o seu título a negrito, o seu texto e ligações por baixo:

- Uma [notificação de tarefa](../notifications/jobs.html) tem uma ligação para a tarefa.
- Um [pedido de aprovação](../notifications/approvals.html) tem, a partir da 7.12.0, **Aprovar**, **Rejeitar** e **Abrir o job** como ligações no texto. Aprovar e Rejeitar abrem a revisão da tarefa no AnsibleForms com essa escolha pronta; o aprovador ainda confirma lá. São ligações e não botões porque o Telegram recusa botões para endereços que considera inválidos, como um nome de intranet, e deitaria fora a mensagem inteira.
- Ao contrário do Slack e do Teams, uma mensagem do Telegram pode ser editada: a partir da 7.12.0 o próprio pedido de aprovação é atualizado a cada voto, como "Approved by maria at 10:42. 1 of 2 approvals.", e perde as suas ligações Aprovar e Rejeitar quando a etapa fica decidida.

Sem um **URL raiz público** (**Sistema > Geral**, separador **Servidor**) as mensagens não têm ligações.

---

## Como código

Num repositório ou no config seed, o canal indica a sua credencial:

```yaml
controller_notifications:
  - name: oncall-telegram
    type: telegram
    token_credential: telegram-bot
    chat_id: "-1001234567890"
```

Ver [Como código](../notifications/as-code.html).

---

## Testar

**Enviar teste**, na página do canal ou no menu da sua linha, faz o bot publicar uma mensagem de teste no chat. O teste usa o canal tal como está guardado, por isso guarde primeiro as suas alterações, e funciona num canal desligado. Se falhar, a caixa de diálogo diz porquê.
