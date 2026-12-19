---
layout: default
title: Microsoft Teams
parent: Canais de notificação
nav_order: 2.5
translated_from: 745271bd6fa254e117784569f7599d25c5d5011c
---

# Microsoft Teams
{: .no_toc }

Um cartão num canal do Teams, através de um webhook do Workflows
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Para que serve

Um canal do Microsoft Teams publica cartões num canal de uma equipa, por exemplo no canal General da equipa de Operações: uma execução noturna de patches que falhou, ou um pedido de aprovação com botões. O AnsibleForms publica através de um webhook do Workflows, um endereço secreto que o Teams lhe dá para esse canal, por isso o Teams nunca precisa de chegar ao AnsibleForms.

---

## Criar o webhook no Teams

O webhook é um workflow do canal:

1. No Teams, no canal, abra **...** e escolha **Workflows**.
2. Escolha **Post to a channel when a webhook request is received**, dê-lhe um nome e confirme a equipa e o canal.
3. Copie o URL que o workflow mostra depois de criado.

Cada canal do Teams precisa do seu próprio workflow: para dois canais, adicione dois workflows e dois canais no AnsibleForms.

---

## Adicioná-lo

Em **Ligações > Notificações**, **Adicionar canal de notificação**, dê-lhe um nome como `ops-teams`, e escolha o tipo **Microsoft Teams**. O passo **Webhook** pede uma só coisa, o **Webhook**: cole o URL que copiou.

Quem tiver esse endereço pode publicar no seu canal, por isso o AnsibleForms trata-o como um segredo: é guardado cifrado e nunca mais é mostrado depois de guardado. Para o alterar, cole um novo.

---

## O que publica

Cada mensagem é um Adaptive Card com o seu título a negrito, o seu texto e botões por baixo:

- Uma [notificação de tarefa](../notifications/jobs.html) tem um botão, para a tarefa.
- Um [pedido de aprovação](../notifications/approvals.html) tem, a partir da 7.12.0, **Aprovar**, **Rejeitar** e **Abrir o job**. Aprovar e Rejeitar abrem a revisão da tarefa no AnsibleForms com essa escolha pronta; o aprovador ainda confirma lá, depois de iniciar sessão se for preciso. O Teams não consegue receber um voto dentro do próprio cartão sem um bot que a Microsoft chama num endereço público, de que o AnsibleForms não precisa.
- Quando uma etapa de aprovação fica decidida, chega um breve cartão de seguimento, como "Job 42: approved by maria at 10:42", com um botão para a tarefa (a partir da 7.12.0). Um cartão publicado já não pode ser alterado, por isso é pelo seguimento que o canal fica a saber o resultado.

Sem um **URL raiz público** (**Sistema > Geral**, separador **Servidor**) os cartões não têm botões, porque não há endereço para onde ligar.

---

## Como código

Num repositório ou no config seed, o webhook vem de uma variável de ambiente, para nunca ficar no git:

```yaml
controller_notifications:
  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}
```

Ver [Como código](../notifications/as-code.html).

---

## Testar

**Enviar teste**, na página do canal ou no menu da sua linha, publica um cartão de teste no canal do Teams. O teste usa o canal tal como está guardado, por isso guarde primeiro as suas alterações, e funciona num canal desligado. Se falhar, a caixa de diálogo diz porquê.
