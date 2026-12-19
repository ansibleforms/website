---
layout: default
title: Notificacions de jobs
nav_order: 3
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: 3d9a2cbe6c19b1cc023a11194db461216b4162ba
---

# Notificacions de jobs
{: .no_toc }

Un correu o un missatge quan un job acaba o li passa alguna cosa
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Per a què serveixen

Un formulari pot explicar a la gent com van els seus jobs. Un formulari de pegats nocturns, per exemple, pot no dir res quan tot va bé i publicar al canal de Teams de l'equip d'operacions, i enviar-los un correu, tan aviat com una execució falla. Tot es defineix a les `notifications` del formulari, així que cada formulari decideix per si mateix qui se n'assabenta i quan.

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

## Qui se n'assabenta

`recipients` són adreces de correu: cadascuna rep un correu. `channels` són els noms dels [canals de notificació](../notification-channels.html) que un admin ha afegit a **Connexions > Notificacions**: Slack, Microsoft Teams, Telegram o un webhook, cadascun dels quals rep un missatge curt que indica el formulari, el job i què ha passat, amb un enllaç al job. Un formulari necessita un dels dos, o tots dos.

També es pot anomenar un canal de correu a `channels`. Llavors el correu als `recipients` surt per aquest servidor en lloc del predeterminat, cosa que va bé a un formulari els correus del qual han de sortir per un relay concret.

---

## Quan s'envia

Dues llistes indiquen quan, i un formulari en necessita com a mínim una.

`onStatus` es dispara quan acaba un job:

- `success`, `failed` o `aborted`, el resultat del job;
- `warning`, un job que ha acabat però [requereix atenció](../jobs/statuses.html#a-job-that-needs-attention);
- `changed` (des de la 7.12.0), un job que ha acabat amb success, warning o failed i ha canviat alguna cosa en un host; el missatge indica els hosts que ha canviat;
- `any`, qualsevol final.

`onEvent` es dispara quan li passa alguna cosa a un job pel camí:

- `launch` i `relaunch`, quan comença o torna a començar;
- `approve` i `reject`, quan es decideix la seva aprovació, i `timeout`, quan l'ha decidida el temps d'espera de l'aprovació;
- `delete`, quan s'elimina el job;
- `any`, qualsevol d'aquests.

Un formulari que vol saber cada decisió sobre les seves aprovacions, i les fallades, combina totes dues:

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

## Quan un missatge no pot sortir

Un nom de canal que no existeix, o un canal de xat o webhook desactivat, s'omet, i el registre del servidor ho diu. Un canal de correu desactivat no s'omet: el correu surt pel canal de correu predeterminat, i el registre també ho diu. Un missatge que no es pot enviar s'escriu al registre i mai fa fallar el job.

Els correus es construeixen amb plantilles HTML que pots substituir per les teves: vegeu [Plantilles de correu](#mail-templates).

---

## Plantilles de correu

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign notifications_object = form_object.help | where: "name", "Notifications" | first %}

{{ notifications_object.description | markdownify }}

---

## Atributs

Els atributs de l'objecte `notifications`:

<table>
  <thead>
    <tr>
      <th>Atribut</th>
      <th>Comentaris</th>
    </tr>
  </thead>
  <tbody>
    {% for var in notifications_object.items %}
    <tr>
      <td>
        <span id="{{notifications_object.name}}_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / obligatori</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / únic</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">afegit a la versió {{var.version}}</span>{% endif %}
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
          <strong>Opcions:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (per defecte)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}               
        <div>
          <strong>Per defecte:</strong><br>
          <span>{{ var.default }}</span>
        </div>   
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Exemples

Exemples de notificacions, en YAML:

{% for example in notifications_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}La definició, en YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
