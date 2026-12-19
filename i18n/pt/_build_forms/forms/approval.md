---
layout: default
title: Pontos de aprovação
parent: "Tipos de formulário"
nav_order: 8
translated_from: 068e14af25fe0725e85a756a167801c307ecf3ef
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

A partir da 7.3.0, o utilizador que lançou uma tarefa não a pode aprovar, mesmo que tenha uma das funções da aprovação, pelo que é precisa uma segunda pessoa; um administrador pode sempre aprovar, incluindo as suas próprias tarefas. Quem lançou a tarefa pode ainda assim rejeitá-la (retirá-la). Defina `allowSelf: true` quando essa pessoa também a puder aprovar, por exemplo num formulário de teste:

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

A partir da 7.12.0 uma aprovação nomeia os seus aprovadores por `roles`, `groups` locais (`local/<group>`) e `users` (`<type>/<username>`, um nome só é local), qualquer um dos três. Com `stages`, a aprovação avança por ordem: cada etapa tem os seus aprovadores, `required`, `timeout` e `onTimeout`, e um `title` opcional. A etapa seguinte começa quando uma é aprovada; uma rejeição em qualquer etapa termina a tarefa. Um chefe de equipa, depois 2 de 3 DBA:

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

Quem aprovou uma etapa não pode aprovar uma posterior, por isso cada etapa pede outra pessoa; defina `allowSameApprover: true` para o permitir. A página da tarefa mostra as etapas em cadeia, com os votos da etapa em curso e quem ainda tem de decidir. Um formulário com uma só aprovação e sem `stages` funciona como antes, como uma etapa.

No designer, a secção **Pedir aprovação** do separador **Visual** de um formulário edita as etapas: **Adicionar etapa** acrescenta uma, e cada uma tem o seu título, funções, grupos, utilizadores, quórum e tempo limite.

---

## Delegação

A partir da 7.12.0 um utilizador ausente entrega as suas aprovações a outro utilizador, grupo ou função durante algum tempo, em **Perfil > Aprovações** (ver [Aprovações](../profile/approvals.html)). Do primeiro ao último dia, o delegado aprova ou rejeita por ele em cada etapa que o nomeia, e os votos da tarefa dizem-no: `approved by john, for ldap/maria`.

- A um grupo ou função, pode votar qualquer membro do grupo ou quem tenha a função, verificado no momento do voto.
- O seu voto diz qual: `approved by john (ldap/DBAs), for ldap/maria`.
- Um utilizador conta uma vez no `required` de uma etapa, vote ele ou o seu delegado.
- O delegado nunca vota pelo utilizador que lançou a tarefa, salvo se `allowSelf` estiver definido.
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
        {% if var.required==true %}<span class="af-required"> / obrigatório</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / único</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">adicionado na versão {{var.version}}</span>{% endif %}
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

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}A definição, em YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
