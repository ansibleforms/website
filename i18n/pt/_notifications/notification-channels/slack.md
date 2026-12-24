---
layout: default
title: "Slack"
parent: "Canais"
nav_order: 3
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: 8d2f2ee8ce1f454f4a39fa11bc06d3116e03c9e8
---

# Slack
{: .no_toc }

Uma mensagem num canal do Slack, através de um webhook de entrada
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Para que serve

Um canal do Slack publica mensagens num canal do seu espaço de trabalho do Slack, por exemplo `#ops`: uma execução noturna de patches que falhou, ou um pedido de aprovação a que a equipa pode responder a partir do telemóvel. O AnsibleForms publica através de um webhook de entrada, um endereço secreto que o Slack lhe dá para esse canal, por isso o Slack nunca precisa de chegar ao AnsibleForms.

Publica de uma de duas formas, a sua **Entrega**. Um **Webhook de entrada** é o mais simples: os seus botões Aprovar e Rejeitar abrem o AnsibleForms, onde o aprovador confirma. Uma **App do Slack**, a partir da 7.12.0, deixa os aprovadores votar no próprio Slack, como explica [Votar a partir do Slack](#voting-from-slack).

---

## Criar o webhook no Slack

Um webhook de entrada pertence a uma app do Slack, que cria uma vez para o seu espaço de trabalho:

1. Em [api.slack.com/apps](https://api.slack.com/apps), escolha **Create New App**, depois **From scratch**, e escolha o seu espaço de trabalho.
2. Em **Incoming Webhooks**, ligue **Activate Incoming Webhooks**.
3. Escolha **Add New Webhook to Workspace**, escolha o canal, como `#ops`, e autorize-o.
4. Copie o URL do webhook. Começa por `https://hooks.slack.com/services/`.

Cada canal do Slack precisa do seu próprio webhook: para `#ops` e `#dba-approvals`, adicione dois webhooks e dois canais no AnsibleForms.

---

## Adicioná-lo

Em **Ligações > Notificações**, **Adicionar canal de notificação**, dê-lhe um nome como `ops-slack`, e escolha o tipo **Slack**. No passo **Entrega** (a partir da 7.12.0), mantenha **Webhook de entrada**. O passo **Webhook** pede uma só coisa, o **Webhook**: cole o URL que copiou.

Quem tiver esse endereço pode publicar no seu canal, por isso o AnsibleForms trata-o como um segredo: é guardado cifrado e nunca mais é mostrado depois de guardado. Para o alterar, cole um novo.

---

## O que publica

Cada mensagem tem o seu título a negrito, o seu texto e botões por baixo:

- Uma [notificação de tarefa](../notifications/jobs.html) tem um botão, para a tarefa.
- Um [pedido de aprovação](../notifications/approvals.html) tem, a partir da 7.12.0, **Aprovar**, **Rejeitar** e **Abrir o job**. Aprovar e Rejeitar abrem a revisão da tarefa no AnsibleForms com essa escolha pronta; o aprovador ainda confirma lá, depois de iniciar sessão se for preciso.
- Quando uma etapa de aprovação fica decidida, chega um breve seguimento, como "Job 42: approved by maria at 10:42", com um botão para a tarefa (a partir da 7.12.0). Uma mensagem publicada através de um webhook já não pode ser alterada, por isso é pelo seguimento que o canal fica a saber o resultado.

Sem um **URL raiz público** (**Sistema > Geral**, separador **Servidor**) as mensagens não têm botões, porque não há endereço para onde ligar. Só ficam o Aprovar e o Rejeitar de uma aplicação do Slack, porque votam no Slack.

---

## Como código

Num repositório ou no config seed, o webhook vem de uma variável de ambiente, para nunca ficar no git:

```yaml
controller_notifications:
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
```

Ver [Como código](../notifications/as-code.html).

---

## Testar

**Enviar teste**, na página do canal ou no menu da sua linha, publica uma mensagem de teste no canal do Slack. O teste usa o canal tal como está guardado, por isso guarde primeiro as suas alterações, e funciona num canal desligado. Se falhar, a caixa de diálogo diz porquê.

---

## Votar a partir do Slack

A partir da 7.12.0 um canal do Slack pode publicar através de uma aplicação do Slack em vez de um webhook. Os seus pedidos de aprovação trazem então botões **Aprovar** e **Rejeitar** que votam no próprio Slack, depois de o Slack pedir ao aprovador que confirme. A mensagem é editada a cada voto, como "Approved by maria at 10:42. 1 of 2 approvals.", e perde os seus botões quando a etapa fica decidida.

Nada na internet precisa de chegar ao AnsibleForms. O próprio AnsibleForms abre uma ligação ao Slack (o Slack chama-lhe Socket Mode), e os cliques voltam por ela.

### Criar a app do Slack

1. Em [api.slack.com/apps](https://api.slack.com/apps), escolha **Create New App**, depois **From an app manifest**, e escolha o seu espaço de trabalho.
2. Cole o manifesto abaixo e crie a app.
3. Em **Basic Information**, crie um **App-Level Token** com o âmbito `connections:write`. Começa por `xapp-`.
4. Em **Install App**, instale-a no seu espaço de trabalho e copie o **Bot User OAuth Token**. Começa por `xoxb-`.
5. No canal do Slack, convide o bot com `/invite @AnsibleForms`, e depois copie o ID do canal no fundo dos seus detalhes, como `C0123456789`.

```yaml
display_information:
  name: AnsibleForms
features:
  bot_user:
    display_name: AnsibleForms
oauth_config:
  scopes:
    bot:
      - chat:write
      - users:read
      - users:read.email
settings:
  interactivity:
    is_enabled: true
  socket_mode_enabled: true
```

Crie uma app do Slack para cada instância do AnsibleForms. O Slack entrega cada clique a uma só ligação de uma app, por isso uma instância de teste e uma de produção que partilhem uma app perderiam cada uma parte dos cliques.

### Adicioná-la no AnsibleForms

Guarde primeiro cada token numa credencial do tipo **api** em **Ligações > Credenciais**, com o token como palavra-passe: uma para o token do bot, outra para o token da aplicação. Depois adicione o canal com o tipo **Slack** e a entrega **App do Slack**. Pede a credencial **Token do bot** e a credencial **Token do app**, e depois o **ID do canal**.

Depois de guardado, a página do canal mostra a sua **Conexão**: ligado, ou porque não. **Enviar teste** verifica os dois tokens e publica uma mensagem de teste, por isso um bot que não foi convidado para o canal vê-se de imediato.

### Quem vota

Quem clica é o utilizador do AnsibleForms com o mesmo endereço de email que a sua conta do Slack: um utilizador local, ou um utilizador de um diretório ou de início de sessão único que já iniciou sessão no AnsibleForms. O seu voto conta como um dado na aplicação: os aprovadores da aprovação, as delegações, o número de aprovações necessárias e a regra de que um requerente não aprova a sua própria tarefa aplicam-se todos. A saída da tarefa di-lo, como "approved by maria, in Slack".

Quando um clique não pode contar, só a pessoa que clicou vê porquê no Slack: o seu email não corresponde a nenhum utilizador, vários utilizadores têm-no, não é aprovador desta etapa, ou a etapa já está decidida.

### Como código

Um canal com aplicação do Slack indica as suas duas credenciais, aqui declaradas ao lado dele, com os tokens em variáveis de ambiente:

```yaml
controller_credentials:
  - name: slack-bot
    credential_type: api
    password: ${SLACK_BOT_TOKEN}

  - name: slack-app
    credential_type: api
    password: ${SLACK_APP_TOKEN}
controller_notifications:
  - name: dba-slack
    type: slack
    delivery: app
    chat_id: C0123456789
    token_credential: slack-bot
    app_token_credential: slack-app
```

Um canal de aplicação do Slack chama `https://slack.com/api`. Para outro Slack, como o GovSlack, defina nele `api_url` com o endereço da sua Web API: não tem campo na aplicação.
