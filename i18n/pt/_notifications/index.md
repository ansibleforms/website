---
layout: default
title: O que é enviado
nav_order: 1
permalink: /notifications/
translated_from: 967ee22691da03037f4922cfd4e1802f8f1ed961
---

# O que é enviado
{: .no_toc }

Cada mensagem que o AnsibleForms envia, quando e a quem
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Mensagens sobre tarefas

Um formulário pode dizer às pessoas como correm as suas tarefas. As suas notificações enviam novidades por email, Slack, Microsoft Teams, Telegram ou webhook: quando uma tarefa termina com um dado estado, ou quando lhe acontece algo, como o seu lançamento ou a sua aprovação. Uma execução noturna de patches que falha pode enviar um email à equipa de operações e publicar no seu canal do Teams, enquanto uma bem-sucedida fica em silêncio. Ver [Notificações de jobs](jobs.html).

---

## Pedidos de aprovação

Uma tarefa que precisa de uma aprovação pede-a. A `approval` do formulário indica os endereços de email e os canais a consultar, para cada etapa quando a aprovação tem várias, e cada etapa é consultada ao começar. A partir da 7.12.0 a mensagem traz **Aprovar** e **Rejeitar**, que abrem a revisão da tarefa no AnsibleForms com essa escolha pronta, e assim um aprovador decide em dois cliques a partir de um email ou de um chat. Quando a etapa fica decidida, o Slack e o Teams recebem um breve seguimento que diz quem a decidiu e quando, e a mensagem do Telegram é editada para o dizer. Ver [Pedidos de aprovação](approvals.html).

---

## Na aplicação

Alguns avisos nunca saem do AnsibleForms. O sino do cabeçalho conta o que está à sua espera, como uma tarefa a aguardar a sua aprovação, uma tarefa em pausa ou um pull de repositório falhado; segue as suas funções e não precisa de nenhuma definição. As notificações no ambiente de trabalho aparecem no seu navegador quando uma tarefa que lançou termina ou uma tarefa aguarda a sua aprovação; ligam-se em **Perfil > Preferências**. Ver [Na aplicação](in-the-app.html).

---

## Por onde é enviado

Os emails e as mensagens de chat saem pelos [canais de notificação](../notification-channels.html) que um admin adiciona em **Ligações > Notificações**: servidores de email, Microsoft 365, Slack, Microsoft Teams, Telegram e webhooks. Um formulário indica um canal pelo seu nome, por isso o webhook ou a palavra-passe de um canal mudam num só sítio. Os canais também podem estar num repositório ou no config seed, como descreve [Como código](as-code.html).

Uma mensagem que não pode ser enviada é escrita no registo. Nunca faz falhar uma tarefa nem uma aprovação.
