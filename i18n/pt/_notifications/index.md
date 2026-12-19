---
layout: default
title: Notificações
nav_order: 1
permalink: /notifications/
translated_from: b22a59a5bace18204c53c26d766d1b09035f1166
---

# Notificações
{: .no_toc }

O que o AnsibleForms diz a quem, quando, e por onde o envia
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## O que é enviado

O AnsibleForms informa sobre os jobs de três formas: um e-mail ou mensagem de canal pedido por um formulário, um pedido de aprovação, e o que aparece na própria aplicação.

| O quê | Quando | A quem | Definido em |
|---|---|---|---|
| [Notificações de jobs](notifications/jobs.html) | Um job termina, ou algo lhe acontece (lançado, aprovado, eliminado...) | Os `recipients` e `channels` do formulário | As `notifications` do formulário |
| [Pedidos de aprovação](notifications/approvals.html) | Um job espera uma aprovação, em cada etapa; um breve seguimento quando a etapa é decidida | As `notifications` e `channels` da aprovação | A `approval` do formulário |
| [O sino](notifications/in-the-app.html#the-bell) | Algo espera por si: um job em pausa, uma aprovação, um runner, um pull falhado | O utilizador, no cabeçalho | Nada: segue as suas funções |
| [Notificações de ambiente de trabalho](notifications/in-the-app.html#desktop-notifications) | Um job que lançou termina, um job espera a sua aprovação | O utilizador, neste navegador | **Perfil > Preferências** |

---

## Por onde é enviado

Os e-mails e mensagens de canal saem pelos [canais de notificação](notification-channels.html) que um admin adiciona em **Ligações > Notificações**: servidores de e-mail, Microsoft 365, Slack, Microsoft Teams, Telegram e webhooks. Um formulário nomeia-os pelo nome. Também podem estar num repositório ou no config seed: ver [Como código](notifications/as-code.html).

Uma notificação que não pode ser enviada é escrita no registo; nunca faz falhar um job nem uma aprovação.

---

## Nesta secção

| Página | O que cobre |
|---|---|
| [Canais de notificação](notification-channels.html) | Os servidores de e-mail e canais de chat, uma página por tipo |
| [Notificações de jobs](notifications/jobs.html) | As `notifications` de um formulário: quem sabe dos seus jobs, e quando |
| [Pedidos de aprovação](notifications/approvals.html) | Pedir uma aprovação, Aprovar e Rejeitar a partir da mensagem, o seguimento |
| [Na aplicação](notifications/in-the-app.html) | O sino e as notificações de ambiente de trabalho |
| [Como código](notifications/as-code.html) | Os canais num repositório ou no config seed |
