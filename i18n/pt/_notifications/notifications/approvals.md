---
layout: default
title: "Pedidos de aprovação"
nav_order: 3
translated_from: 7141b3c80d8dfe51f975d9fc7707a3d260a313f5
---

# Pedidos de aprovação
{: .no_toc }

Pedir uma aprovação por email ou num chat, e decidir a partir da mensagem
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Como funciona

Quando uma tarefa chega a um [ponto de aprovação](../forms/approval.html), para e espera por uma decisão. O AnsibleForms envia então um pedido de aprovação às pessoas que podem decidir, por email, num chat, ou ambos. Leem o que a tarefa quer fazer e respondem a partir da própria mensagem.

Uma alteração a uma base de dados de produção, por exemplo:

1. A Ann lança o formulário; a tarefa para na sua aprovação.
2. A equipa de DBA recebe um email e uma mensagem no seu canal do Teams.
3. A Maria toca em **Aprovar** no telemóvel, confirma, e a tarefa corre.
4. O canal do Teams recebe uma breve nota: "Job 42: approved by maria at 10:42".

---

## Quem é consultado

A aprovação indica para onde vai o seu pedido, em duas listas:

- `notifications`: endereços de email que recebem o email de aprovação.
- `channels`: [canais de notificação](../notification-channels.html) que o recebem como mensagem.

```yaml
approval:
  title: Production database change
  message: Change $(db_name) on $(environment)
  notifications:
    - dba-team@example.com
  channels:
    - dba-teams
    - dba-slack
  roles:
    - dba
```

Alguns pormenores:

- Um canal de email em `channels` envia o email de aprovação por esse servidor.
- Quem pode decidir vem de `roles`, `groups` e `users`, não destas listas.
- Enviar um pedido a alguém não faz dessa pessoa um aprovador.

### Com etapas

Quando a aprovação tem [etapas](../forms/approval.html), cada etapa consulta ao começar:

- O seu título diz que etapa é: "Production database change: DBAs (stage 2 of 2)".
- Uma etapa pode indicar as suas próprias `notifications` e `channels`.
- Uma etapa que não indica nenhuns usa os da aprovação.

Assim o chefe de equipa pode ser consultado por email, e os DBAs mais tarde no seu próprio canal.

---

## Decidir a partir da mensagem

A partir da 7.12.0 cada pedido traz três botões:

- **Aprovar**: abre a revisão da tarefa com Aprovar pronto.
- **Rejeitar**: abre a revisão da tarefa com Rejeitar pronto.
- **Abrir o job**: abre a página da tarefa.

Onde aparecem:

- **Email, Microsoft Teams e Slack**: como botões.
- **Telegram**: como ligações no texto.
- **Webhook**: como {% raw %}`{{approveLink}}`{% endraw %} e {% raw %}`{{rejectLink}}`{% endraw %}, para o seu conteúdo.

Aprovar e Rejeitar levam ao AnsibleForms, onde o aprovador confirma com um clique. Quem não tem sessão iniciada inicia sessão primeiro, início de sessão único incluído, e chega à mesma caixa de diálogo. Com uma [app do Slack](../notification-channels/slack.html#voting-from-slack), os aprovadores votam antes no próprio Slack.

### Porque é que uma ligação é segura

- A ligação não decide nada sozinha: o aprovador ainda confirma.
- O voto é verificado como qualquer outro, por isso só um aprovador dessa etapa o pode dar.
- Um scanner de email ou uma pré-visualização de chat que abra a ligação não muda nada.
- Uma ligação de uma etapa já terminada diz que a aprovação já está decidida.

Uma ligação tem o aspeto `https://af.example.com/jobs/42?decide=approve&round=89c3...`.

### Do que as ligações precisam

As ligações são construídas a partir do endereço da própria aplicação, o **URL raiz público** em **Sistema > Geral**, no separador **Servidor** (consulte [Atrás de um reverse proxy](../production/reverse-proxy.html)). Sem ele, nenhum email de aprovação é enviado, e os pedidos no Teams, no Telegram e no Slack não têm ligações. Só uma [aplicação do Slack](../notification-channels/slack.html#voting-from-slack) mantém os seus Aprovar e Rejeitar, que votam no Slack.

---

## Quando uma etapa é decidida

A partir da 7.12.0 os canais também ficam a saber como terminou cada etapa, para que ninguém abra um pedido a que outra pessoa já respondeu.

- **Microsoft Teams e Slack**: um breve seguimento quando a etapa termina.
- **Telegram**: a sua mensagem é editada a cada voto, e perde as suas ligações no fim.
- **App do Slack**: a sua mensagem é editada a cada voto, e perde os seus botões no fim.
- **Email e webhooks**: nada mais depois do pedido.

Um seguimento diz como terminou a etapa e quem decidiu:

- "Job 42: approved by maria at 10:42"
- "Job 42: rejected by tom at 11:05"
- o mesmo para uma etapa que expirou, foi interrompida, ou cuja tarefa foi eliminada.

Chega uma vez por etapa, votem quantos votarem, por isso uma etapa que precisa de três aprovações não enche o canal. As horas estão no fuso horário da aplicação (**Definições > Aparência > Predefinições**). O voto de um delegado diz por quem: "approved by john, for ldap/maria" (consulte [Delegação](../forms/approval.html)).
