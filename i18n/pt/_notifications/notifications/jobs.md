---
layout: default
title: Notificações de jobs
nav_order: 3
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: 3d9a2cbe6c19b1cc023a11194db461216b4162ba
---

# Notificações de jobs
{: .no_toc }

Um email ou mensagem quando uma tarefa termina ou algo lhe acontece
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Para que servem

Um formulário pode dizer às pessoas como correm as suas tarefas. Um formulário de patches noturnos, por exemplo, pode ficar em silêncio quando tudo corre bem e publicar no canal do Teams da equipa de operações, e enviar-lhes um email, assim que uma execução falha. Tudo se define nas `notifications` do formulário, por isso cada formulário decide por si quem fica a saber e quando.

```yaml
notifications:
  recipients:
    - ops@example.com
  channels:
    - ops-teams
  onStatus:
    - failed
```

---

## Quem fica a saber

`recipients` são endereços de email: cada um recebe um email. `channels` são os nomes de [canais de notificação](../notification-channels.html) que um admin adicionou em **Ligações > Notificações**: Slack, Microsoft Teams, Telegram ou um webhook, e cada um recebe uma breve mensagem que indica o formulário, a tarefa e o que aconteceu, com uma ligação para a tarefa. Um formulário precisa de um dos dois, ou de ambos.

Um canal de email também pode ser indicado em `channels`. O email para os `recipients` passa então por esse servidor em vez do predefinido, o que convém a um formulário cujos emails têm de sair por um relay específico.

---

## Quando é enviado

Duas listas dizem quando, e um formulário precisa de pelo menos uma delas.

`onStatus` dispara quando uma tarefa termina:

- `success`, `failed` ou `aborted`, o resultado da tarefa;
- `warning`, uma tarefa que terminou mas [requer atenção](../jobs/statuses.html#a-job-that-needs-attention);
- `changed` (a partir da 7.12.0), uma tarefa que terminou com sucesso, aviso ou falha e alterou algo num host; a mensagem indica os hosts que alterou;
- `any`, qualquer fim.

`onEvent` dispara quando acontece algo a uma tarefa pelo caminho:

- `launch` e `relaunch`, quando começa ou recomeça;
- `approve` e `reject`, quando a sua aprovação é decidida, e `timeout`, quando o tempo limite da aprovação a decidiu;
- `delete`, quando a tarefa é eliminada;
- `any`, qualquer um deles.

Um formulário que quer saber de cada decisão sobre as suas aprovações, e das falhas, combina as duas:

```yaml
notifications:
  channels:
    - ops-teams
  onStatus:
    - failed
  onEvent:
    - approve
    - reject
```

---

## Quando uma mensagem não pode sair

Um nome de canal que não existe, ou um canal de chat ou de webhook desligado, é ignorado, e o registo do servidor di-lo. Um canal de email desligado não é ignorado: o email sai antes pelo canal de email predefinido, e o registo também o diz. Uma mensagem que não pode ser enviada é escrita no registo e nunca faz falhar a tarefa.

Os emails são construídos a partir de templates HTML que pode substituir pelos seus: ver [Templates de email](#mail-templates).

---

## Templates de email

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign notifications_object = form_object.help | where: "name", "Notifications" | first %}

{{ notifications_object.description | markdownify }}

---

## Atributos

Os atributos do objeto `notifications`:

<table>
  <thead>
    <tr>
      <th>Atributo</th>
      <th>Comentários</th>
    </tr>
  </thead>
  <tbody>
    {% for var in notifications_object.items %}
    <tr>
      <td>
        <span id="{{notifications_object.name}}_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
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
        {% if var.choices.size > 0 %}
        <div>
          <strong>Opções:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (predefinido)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}               
        <div>
          <strong>Predefinição:</strong><br>
          <span>{{ var.default }}</span>
        </div>   
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Exemplos

Exemplos de notificações, em YAML:

{% for example in notifications_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}A definição, em YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
