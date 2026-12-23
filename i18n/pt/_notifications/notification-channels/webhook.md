---
layout: default
title: "Webhook"
parent: "Canais"
nav_order: 6
translated_from: f2cd59a946033af4dd8221a4979b930cf45fd83e
---

# Webhook
{: .no_toc }

Um pedido JSON para qualquer endpoint HTTP, a partir de um template
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Para que serve

Um canal de webhook envia um pedido JSON para qualquer endereço web: uma ferramenta de tickets, um chat que não é o Slack nem o Teams, ou um script seu. Decide o aspeto do JSON com um template, para que o lado que o recebe obtenha os campos que espera. Um formulário de patches noturnos pode abrir um ticket no seu service desk quando a sua execução falha, indicando um canal de webhook nas suas notificações.

---

## Adicioná-lo

Em **Ligações > Notificações**, **Adicionar canal de notificação**, dê-lhe um nome como `servicedesk`, e escolha o tipo **Webhook**. Seguem-se três passos:

- **Credenciais**: o **Token bearer**, uma credencial **api** de [Ligações > Credenciais](../credentials.html) cuja palavra-passe é enviada como `Authorization: Bearer <password>`. Deixe-o vazio quando o endpoint não precisa de token.
- **Endpoint**: o **Url** para onde vai o pedido, o **Método**, `POST` por predefinição ou `PUT`, e **Verificar o certificado TLS**, ligado por predefinição. Desligue a verificação só para um endpoint com um certificado autoassinado.
- **Conteúdo**: **Cabeçalhos** adicionais como um objeto JSON, como `{ "X-Source": "ansibleforms" }`, e o **Conteúdo**, o template JSON do corpo. Deixe o conteúdo vazio para enviar o predefinido mostrado abaixo.

O endpoint tem 10 segundos para responder com um estado de sucesso; caso contrário, o registo diz porque falhou, e o pedido não é enviado de novo.

---

## O template

{% raw %}
O conteúdo é JSON com marcadores entre chavetas duplas, preenchidos para cada mensagem:

- `{{title}}` e `{{text}}`: o título e o texto da notificação.
- `{{status}}` e `{{event}}`: o estado da tarefa, como `failed`, e o evento, como `approval`.
- `{{statusMessage}}`: porque é que a tarefa [requer atenção](../jobs/statuses.html#a-job-that-needs-attention) quando o seu estado é `warning`; vazio caso contrário (a partir da 7.8.0).
- `{{jobId}}`, `{{form}}` e `{{user}}`: o id da tarefa, o seu formulário e o utilizador que a iniciou.
- `{{link}}`: a ligação para a tarefa.
- `{{approveLink}}` e `{{rejectLink}}`: num pedido de aprovação, as [ligações Aprovar e Rejeitar](../notifications/approvals.html#deciding-from-the-message); vazios caso contrário (a partir da 7.12.0).

Um marcador que é uma string JSON inteira, como `"{{text}}"`, é substituído pelo valor como JSON. Dentro de uma string mais longa, o seu texto é escapado para JSON. Um marcador que a aplicação não conhece fica como está escrito. Um conteúdo vazio envia este template:

```json
{
  "title": "{{title}}",
  "text": "{{text}}",
  "status": "{{status}}",
  "event": "{{event}}",
  "job": { "id": "{{jobId}}", "form": "{{form}}", "user": "{{user}}" },
  "link": "{{link}}"
}
```
{% endraw %}

---

## Como código

Num repositório ou no config seed, o canal indica a sua credencial:

```yaml
controller_notifications:
  - name: servicedesk
    type: webhook
    url: https://servicedesk.example.com/api/tickets
    method: POST
    token_credential: servicedesk-token
```

Ver [Como código](../notifications/as-code.html).

---

## Testar

**Enviar teste**, na página do canal ou no menu da sua linha, envia um pedido de teste para o endpoint. O teste usa o canal tal como está guardado, por isso guarde primeiro as suas alterações, e funciona num canal desligado. Se falhar, a caixa de diálogo diz porquê.
