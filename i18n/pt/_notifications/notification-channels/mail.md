---
layout: default
title: "Email"
parent: "Canais"
nav_order: 1
translated_from: a49cc61a5d7bcb893b5236725a1d13ae0862dbd7
---

# Email
{: .no_toc }

Email através de um servidor SMTP, e o servidor de email predefinido
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Para que serve

Um canal de email é um servidor de email através do qual o AnsibleForms envia: os pedidos de aprovação que um formulário pede, as suas notificações de tarefas e os emails da própria aplicação. Pode ser um servidor SMTP, ou o Microsoft 365 a partir da 7.6.0, descrito em [Microsoft 365](microsoft-365.html). Pode manter vários, por exemplo um por departamento, e um formulário escolhe um indicando-o em `channels:`. Um formulário que não indica nenhum canal de email envia os seus emails pelo **predefinido**.

---

## O que precisa primeiro

O endereço e a porta do servidor de email, se usa TLS, e a conta com que inicia sessão, se houver. No AnsibleForms isto fica numa credencial: em [Ligações > Credenciais](../credentials.html), crie uma credencial **smtp** com o **Servidor de correio**, a **Porta de correio**, **Usar TLS** e o acesso. Um relay que aceita email sem acesso recebe uma credencial smtp com **Sem autenticação**: só o servidor, a porta e o TLS, sem utilizador nem palavra-passe.

---

## Adicioná-lo

Em **Ligações > Notificações**, **Adicionar canal de notificação**, dê-lhe um nome como `mail-ops`, e escolha o tipo **Email**. Seguem-se dois passos:

- **Credenciais**: a **Credencial** que criou, a smtp, ou uma Microsoft Entra ID para enviar através do Microsoft 365. Com Entra ID aparece também **Enviar através de**; consulte [Microsoft 365](microsoft-365.html).
- **Remetente**: o **Remetente**, o endereço de onde os destinatários veem chegar o email, como `ansibleforms@example.com`.

O primeiro canal de email torna-se o predefinido.

---

## O canal de email predefinido

Um só canal de email de cada vez é o predefinido, marcado com uma pílula **Predefinido** na lista. **Tornar predefinido** no menu de uma linha passa-o para outro canal, tal como o interruptor **Predefinido** no separador **Detalhes** da página de um canal.

A partir da 7.6.0, a aplicação não envia email nenhum enquanto nenhum canal de email for o predefinido, ou enquanto o predefinido estiver desligado; só um formulário que indique um canal de email próprio continua a enviar através desse. Antes da 7.6.0, as definições de email ficavam na página de definições; a atualização transformou-as num canal de email predefinido chamado `default`, com uma nova credencial smtp `mail-login` para o seu acesso.

---

## Canais antigos com servidor próprio

Um canal criado antes de as credenciais guardarem um servidor mantém o seu próprio **Servidor de correio**, **Porta de correio** e **Usar TLS** na sua página, e inicia sessão com o acesso da sua credencial. Um canal sem nenhuma credencial é um relay: envia sem acesso através do servidor da sua página. Assim que um canal indica uma credencial que tem um servidor, o servidor escrito no canal é esquecido.

---

## O que envia

Um pedido de aprovação é um email com o título e a mensagem do formulário e, a partir da 7.12.0, três botões: **Aprovar**, **Rejeitar** e **Abrir o job**. Aprovar e Rejeitar abrem a revisão da tarefa no AnsibleForms com essa escolha pronta; o aprovador ainda confirma lá. Uma notificação de tarefa é um email com o seu título, o seu texto e um botão para a tarefa; quando uma tarefa termina, o texto é a saída da tarefa. Enquanto o **URL raiz público** (**Sistema > Geral**, separador **Servidor**) estiver vazio, nenhum dos dois é enviado e o registo di-lo, embora **Enviar teste** funcione.

---

## Como código

Num repositório ou no config seed, um canal de email indica a sua credencial:

```yaml
controller_notifications:
  - name: mail-ops
    type: mail
    credential: smtp-login
    from_address: ansibleforms@example.com
    is_active: true          # o canal de email predefinido
```

No [config seed](../seed/), a mesma entrada vai em `notifications:` (`notification_channels:` antes da 7.8.0, ainda lido mas obsoleto); as antigas chaves `mail_*` em `settings:` continuam a funcionar, mas também estão obsoletas. Consulte [Como código](../notifications/as-code.html).

---

## Testar

**Enviar teste** pede um endereço e envia-lhe um email de teste através do canal tal como está guardado. Funciona num canal desligado e, se falhar, a caixa de diálogo diz porquê.
