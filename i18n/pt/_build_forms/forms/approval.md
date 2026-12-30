---
layout: default
title: "Pontos de aprovação"
parent: "Ficheiros de formulário"
nav_order: 6
translated_from: 1a92f5e0efea46e97b6e462891fde124b7f755de
---

# Pontos de aprovação
{: .no_toc }

Colocar uma tarefa em pausa até alguém a aprovar
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Como funciona

Um ponto de aprovação coloca a tarefa em pausa no sítio onde está no formulário, até um aprovador lhe responder:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign approval_object = form_object.help | where: "name", "Approval point" | first %}

{{ approval_object.description | markdownify }}

---

## Aprovar a sua própria tarefa

A partir da 7.3.0, o utilizador que lançou uma tarefa não a pode aprovar, mesmo que tenha uma das funções da aprovação, pelo que é precisa uma segunda pessoa; um administrador pode sempre aprovar, incluindo as suas próprias tarefas. Quem lançou a tarefa e é um dos seus aprovadores pode ainda assim rejeitá-la, para a retirar. Defina `allowSelf: true` quando essa pessoa também a puder aprovar, por exemplo num formulário de teste:

```yaml
approval:
  title: Approve the change
  message: Please approve this change
  roles:
    - approvers
  allowSelf: true
```

---

## Aprovadores e etapas

A partir da 7.12.0 uma aprovação nomeia os seus aprovadores por `roles`, `groups` (`<type>/<group>`) e `users` (`<type>/<username>`), qualquer um dos três. O tipo é `local`, `ldap`, `entraid` ou `oidc`, e um nome sem tipo é local. Uma aprovação que não nomeia nenhum espera por um administrador. Com `stages`, a aprovação avança por ordem: cada etapa tem os seus próprios aprovadores, `required`, `timeout` e `onTimeout`, e opcionalmente um `title`, `notifications` e `channels` próprios. A etapa seguinte começa quando uma é aprovada; uma rejeição em qualquer etapa termina a tarefa. Um chefe de equipa, depois 2 de 3 DBA:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  stages:
    - title: Team lead
      users:
        - ldap/maria
    - title: DBAs
      groups:
        - local/dbas
      required: 2
      timeout: 86400       # seconds, one day
      onTimeout: reject
```

Quem aprovou uma etapa não pode aprovar uma posterior, por isso cada etapa pede outra pessoa; defina `allowSameApprover: true` para o permitir. Um administrador pode sempre. A página da tarefa mostra as etapas em cadeia, com os votos da etapa em curso e quem ainda tem de decidir. Um formulário com uma só aprovação e sem `stages` funciona como antes, como uma etapa.

No designer, a secção **Pedir aprovação** do separador **Visual** de um formulário edita as etapas: **Adicionar etapa** acrescenta uma, e cada uma tem o seu título, funções, grupos, utilizadores, quórum e tempo limite.

---

## Vários aprovadores

A partir da 7.12.0, `required` diz quantas pessoas diferentes têm de aprovar antes de a tarefa correr, 1 por predefinição. Aqui, dois dos DBA têm de concordar:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  required: 2
```

- A tarefa continua à espera até lá, e a sua saída conta os votos: `approved by alice, 1 of 2`.
- Cada pessoa vota uma vez. O voto de um delegado conta para a pessoa que substitui.
- Uma só rejeição recusa-a, por muitos que tenham aprovado antes.
- Um administrador conta como um aprovador.
- Um `required` acima do número de `users`, sem funções nem grupos, é recusado quando o formulário é guardado: nunca poderia ser alcançado.

Com `stages`, cada etapa tem um `required` próprio.

---

## Um limite de tempo

A partir da 7.12.0, `timeout` diz quantos segundos a tarefa espera pela sua aprovação, e `onTimeout` o que acontece depois: `reject`, a predefinição, ou `approve`. Esta é rejeitada ao fim de um dia:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  timeout: 86400
  onTimeout: reject
```

- Sem um `timeout`, ou com `0`, a tarefa espera até alguém decidir ou, a partir da 7.14.0, até ao limite de tempo da instância, quando esta tem um.
- Com `required` acima de 1, `onTimeout` decide, seja qual for o número dos que já aprovaram.
- Com `stages`, cada etapa tem o seu; uma etapa aprovada pelo seu tempo limite inicia a seguinte.
- A saída da tarefa di-lo, `expired after 86400 seconds` ou `automatically approved after 86400 seconds`. Não é um voto.
- Uma [notificação](../notifications/jobs.html) com `onEvent: [timeout]` avisa-o disso.

A partir da 7.14.0 um administrador pode definir um limite de tempo em horas para todas as aprovações sem um `timeout` próprio: [`APPROVAL_MAX_HOURS`](../customization/features.html#env_APPROVAL_MAX_HOURS), em **Definições > Sistema > Tarefas**, no separador **Limites**. É `0` por predefinição, o que não define nenhum limite.

- Uma tarefa que espera esse tempo é rejeitada, e a sua saída diz `expired after 48 h (APPROVAL_MAX_HOURS)`. O evento `timeout` também é enviado.
- Uma aprovação com um `timeout` mantém-no, mais curto ou mais longo, com o seu `onTimeout`.
- Com `stages`, cada etapa sem um `timeout` conta a partir do seu próprio início.
- Uma alteração aplica-se sem reiniciar, também às tarefas que já estão à espera.

O [processo do sistema](../jobs/system-tasks.html) **Terminar aprovações expiradas** verifica ambos a cada minuto.

---

## Quem votou

A partir da 7.12.0 guarda-se cada voto: quem aprovou ou rejeitou, quando, por quem, e um comentário opcional. A página da tarefa mostra-os em **Votos**, e mantêm-se depois de a tarefa ser limpa. Consulte [Quem votou](../profile/approvals/answering.html#who-voted).

---

## Num workflow

Um [workflow](../workflows/running.html#approvals) pede uma aprovação nos seus nós de aprovação, com os aprovadores, as etapas e os canais do `approval` do seu formulário. Um nó pode definir o seu próprio quórum e o seu próprio limite de tempo.

---

## Pedir no Slack, no Teams, no Telegram ou por email

Uma aprovação envia o seu pedido para os endereços de email em `notifications` e para os [canais de notificação](../notification-channels.html) em `channels`:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  notifications:
    - dba-team@example.com
  channels:
    - dba-slack
    - dba-teams
```

A partir da 7.12.0, a mensagem tem **Aprovar** e **Rejeitar**. Votam no próprio Slack quando o canal usa uma [aplicação do Slack](../notification-channels/slack.html#voting-from-slack), e abrem a revisão da tarefa no AnsibleForms a partir de um webhook do Slack, do Microsoft Teams, do Telegram e do email. Consulte [Pedidos de aprovação](../notifications/approvals.html).

---

## Delegação

A partir da 7.12.0 um utilizador ausente entrega as suas aprovações a outro utilizador, grupo ou função durante algum tempo, em **Perfil > Aprovações** (consulte [Aprovações](../profile/approvals.html)). Do primeiro ao último dia, o delegado aprova ou rejeita por ele em cada etapa que o nomeia, e os votos da tarefa dizem-no: `approved by john, for ldap/maria`.

- A um grupo ou função, pode votar qualquer membro do grupo ou quem tenha a função, verificado no momento do voto.
- O seu voto diz qual: `approved by john (ldap/DBAs), for ldap/maria`.
- Um utilizador conta uma vez no `required` de uma etapa, vote ele ou o seu delegado.
- O delegado nunca aprova pelo utilizador que lançou a tarefa, salvo se `allowSelf` estiver definido, mas pode rejeitá-la por ele.
- Um delegado não pode passar a outro o que lhe foi delegado, e um utilizador bloqueado não delega nem é delegado.

---

## Atributos

Os atributos de um ponto de aprovação:

<table>
  <thead>
    <tr>
      <th>Atributo</th>
      <th>Comentários</th>
    </tr>
  </thead>
  <tbody>
    {% for var in approval_object.items %}
    <tr>
      <td>
        <span id="approval_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / required</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / unique</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">added in version {{var.version}}</span>{% endif %}
      </td>
      <td>
        <p>
          <strong>{{var.short}}</strong><br>
          {% if var.allowed != nil %}
          <span class="af-type">{{ var.allowed }}</span>
          {% endif %}
        </p>
        <p>
          {{ var.description | markdownify }}
        </p>
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Exemplos

Exemplos de pontos de aprovação, em YAML:

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
