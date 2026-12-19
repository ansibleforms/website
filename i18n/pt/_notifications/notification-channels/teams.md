---
layout: default
title: Microsoft Teams
parent: Canais de notificação
nav_order: 2.5
translated_from: 0f83cd0fc204c88de9b0a7708e9d1100ff8966c2
---

# Microsoft Teams
{: .no_toc }

Um cartão num canal do Teams, através de um webhook do Workflows
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Criar o webhook

O Teams publica através de um webhook do Workflows do canal:

1. No Teams, no canal, abra **...** > **Workflows**.
2. Escolha **Post to a channel when a webhook request is received**, dê-lhe um nome e confirme a equipa e o canal.
3. Copie o URL que o workflow mostra depois de criado.

---

## O canal

Em **Ligações > Notificações**, **Adicionar canal de notificação** com o tipo **Microsoft Teams**. O seu passo **Webhook** tem um campo:

| Campo | Significado |
|---|---|
| Webhook | O URL do webhook do Workflows. |

O endereço é o segredo que permite a qualquer pessoa publicar no canal: é guardado cifrado e nunca mais mostrado depois de guardado.

Num repositório ou no config seed, o canal é `type: teams` com `webhook_url: ${TEAMS_WEBHOOK}`; ver [Como código](../notifications/as-code.html).

---

## O que publica

Um Adaptive Card com o título a negrito, o texto e botões:

| O quê | Botões |
|---|---|
| Uma [notificação de job](../notifications/jobs.html) | Um para o job |
| Um [pedido de aprovação](../notifications/approvals.html) | **Aprovar**, **Rejeitar** e **Abrir o job** (desde 7.12.0) |
| Uma etapa decidida | Um breve seguimento, "Job 42: approved by maria at 10:42", com um botão para o job (desde 7.12.0) |

**Aprovar** e **Rejeitar** abrem a caixa de revisão do job no AnsibleForms com essa escolha; o voto continua a ser um clique lá. Sem **URL raiz público** as mensagens não têm botões.

Um cartão publicado já não pode mudar: o que aconteceu a uma aprovação chega como seguimento.

---

## Testar

**Enviar teste**, na página do canal ou no menu da linha, publica uma mensagem de teste no canal: ver [Testar um canal](testing.html).
