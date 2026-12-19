---
layout: default
title: Slack
parent: Canais de notificação
nav_order: 2
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: 41aa8bc5d95db8de29026e874fa6765770713ee5
---

# Slack
{: .no_toc }

Uma mensagem num canal do Slack, através de um webhook de entrada
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Criar o webhook

O Slack publica através de um webhook de entrada de uma app do Slack:

1. Em [api.slack.com/apps](https://api.slack.com/apps), **Create New App** (from scratch) no seu espaço de trabalho.
2. Em **Incoming Webhooks**, ligue **Activate Incoming Webhooks**.
3. **Add New Webhook to Workspace**, escolha o canal e autorize-o.
4. Copie o URL do webhook, `https://hooks.slack.com/services/...`.

---

## O canal

Em **Ligações > Notificações**, **Adicionar canal de notificação** com o tipo **Slack**. O seu passo **Webhook** tem um campo:

| Campo | Significado |
|---|---|
| Webhook | O URL do webhook de entrada. |

O endereço é o segredo que permite a qualquer pessoa publicar no canal: é guardado cifrado e nunca mais mostrado depois de guardado.

Num repositório ou no config seed, o canal é `type: slack` com `webhook_url: ${SLACK_WEBHOOK}`; ver [Como código](../notifications/as-code.html).

---

## O que publica

Uma mensagem com o título a negrito, o texto e botões:

| O quê | Botões |
|---|---|
| Uma [notificação de job](../notifications/jobs.html) | Um para o job |
| Um [pedido de aprovação](../notifications/approvals.html) | **Aprovar**, **Rejeitar** e **Abrir o job** (desde 7.12.0) |
| Uma etapa decidida | Um breve seguimento, "Job 42: approved by maria at 10:42", com um botão para o job (desde 7.12.0) |

**Aprovar** e **Rejeitar** abrem a caixa de revisão do job no AnsibleForms com essa escolha; o voto continua a ser um clique lá. Sem **URL raiz público** as mensagens não têm botões.

Uma mensagem publicada através de um webhook de entrada também não pode mudar: o que aconteceu a uma aprovação chega como seguimento.

---

## Testar

**Enviar teste**, na página do canal ou no menu da linha, publica uma mensagem de teste no canal: ver [Testar um canal](testing.html).
