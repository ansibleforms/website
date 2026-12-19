---
layout: default
title: Pedidos de aprovação
nav_order: 4
translated_from: 31b667454aa68727a0ae909452ee407818919c83
---

# Pedidos de aprovação
{: .no_toc }

Pedir uma aprovação por e-mail ou canal, e decidir a partir da mensagem
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Quem é consultado

Quando um job chega a um [ponto de aprovação](../forms/approval.html), espera e sai o pedido da aprovação:

- `notifications`: os endereços de e-mail que recebem o e-mail de aprovação;
- `channels`: os [canais de notificação](../notification-channels.html) que recebem a mensagem de aprovação, Slack, Microsoft Teams, Telegram ou um webhook. Um canal de e-mail na lista envia o e-mail de aprovação por esse servidor em vez do predefinido.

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

Com [etapas](../forms/approval.html#approvers-and-stages), cada etapa envia o seu próprio pedido ao começar, com a etapa no título ("Título: DBAs (etapa 2 de 2)"). Uma etapa pode nomear as suas próprias `notifications` e `channels`; sem elas usa as da aprovação.

---

## Ligações Aprovar e Rejeitar

Desde 7.12.0 o pedido tem três botões, **Aprovar**, **Rejeitar** e **Abrir o job**: no cartão do Teams, na mensagem do Slack, no e-mail, e como ligações no texto do Telegram. Um webhook recebe os dois primeiros como `{{approveLink}}` e `{{rejectLink}}`.

**Aprovar** e **Rejeitar** abrem a caixa de revisão do job com essa escolha preenchida, depois de iniciar sessão se for preciso (início de sessão único também):

```text
https://af.example.com/jobs/42?decide=approve&round=89c33307-...
```

Uma ligação não decide nada sozinha: o aprovador ainda clica a escolha na caixa, verificada como qualquer outro voto, por isso um scanner de e-mail que a abra não muda nada. Uma ligação de uma etapa terminada diz que a aprovação já está decidida, e quem não pode decidir é avisado. Sem **URL raiz público** (**Sistema > Geral**, separador **Servidor**, ver [Reverse proxy](../production/reverse-proxy.html)), as mensagens não têm ligações.

---

## Quando uma etapa é decidida

Desde 7.12.0 os canais sabem como terminou:

| Canal | O que recebe |
|---|---|
| Microsoft Teams, Slack | Um breve seguimento quando a etapa termina: "Job 42: approved by maria at 10:42", ou rejeitado, expirado, abortado, eliminado |
| Telegram | A sua mensagem editada a cada voto, com quem votou e quando, e sem as ligações Aprovar e Rejeitar quando a etapa termina |
| E-mail, webhook | Nada mais |

As horas estão no fuso horário da aplicação (**Definições > Aparência > Predefinições**). Um seguimento chega uma vez por etapa, votem quantos votarem. O voto de um delegado diz por quem: "approved by john, for ldap/maria" (ver [Delegação](../forms/approval.html#delegation)).
