---
layout: default
title: "Notificacions de tasques"
nav_order: 2
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: 60a2ba709a6dae4ebbb91cbe3ecc7554ffde5c17
---

# Notificacions de tasques
{: .no_toc }

Un correu o un missatge quan una tasca acaba o li passa alguna cosa
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Per a què serveixen

Un formulari pot explicar a la gent com van les seves tasques. Un formulari de pegats nocturns, per exemple, pot no dir res quan tot va bé i publicar al canal de Teams de l'equip d'operacions, i enviar-los un correu, tan aviat com una execució falla. Tot es defineix a les `notifications` del formulari, així que cada formulari decideix per si mateix qui se n'assabenta i quan.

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

`recipients` són adreces de correu: cadascuna rep un correu. `channels` són els noms dels [canals de notificació](../notification-channels.html) que un admin ha afegit a **Connexions > Notificacions**: Slack, Microsoft Teams, Telegram o un webhook, cadascun dels quals rep un missatge curt que indica el formulari, la tasca i què ha passat, amb un enllaç a la tasca. Un formulari necessita un dels dos, o tots dos.

També es pot anomenar un canal de correu a `channels`. Llavors el correu als `recipients` surt per aquest servidor en lloc del predeterminat, cosa que va bé a un formulari els correus del qual han de sortir per un relay concret. Sense `recipients`, un canal de correu no envia res.

El correu sobre una tasca acabada porta la sortida de la tasca; els canals de xat i els webhooks només reben el missatge breu.

---

## Quan s'envia

Dues llistes diuen quan: `onStatus` per a com acaba una tasca, `onEvent` per al que li passa pel camí. Sense `onStatus` s'envia cada final, com amb `any`, també quan el formulari defineix `onEvent`; una llista buida, `onStatus: []`, no n'envia cap.

`onStatus` es dispara quan acaba una tasca:

- `success`, `failed` o `aborted`, el resultat de la tasca;
- `warning`, una tasca que ha acabat però [requereix atenció](../jobs/statuses.html#a-job-that-needs-attention);
- `changed` (des de la 7.12.0), una tasca que ha acabat amb success, warning o failed i ha canviat alguna cosa en un host; el missatge indica els hosts que ha canviat;
- `abandoned` (des de la 7.14.0), una tasca que AnsibleForms ha perdut, perquè el seu runner o el node que la seguia ha desaparegut;
- `any`, qualsevol d'aquests finals.

Una tasca rebutjada no és aquí un final, sinó l'esdeveniment `reject` de més avall, o `timeout` quan la seva aprovació ha caducat. Fins a la 7.13 una tasca `abandoned` no envia res.

Des de la 7.14.0 `any`, o no posar `onStatus`, inclou una [tasca abandonada](../jobs/cleanup.html#abandoned-jobs), i `failed` no. El seu missatge s'envia una sola vegada, 10 minuts o més després que la tasca s'hagi abandonat, i només si encara ho està: una tasca que es torna a seguir i acaba en aquest temps envia en canvi el seu final real.

`onEvent` es dispara quan li passa alguna cosa a una tasca pel camí:

- `launch` i `relaunch`, quan comença o torna a començar;
- `approve` i `reject`, quan es decideix la seva aprovació, i `timeout`, quan l'ha decidida el temps d'espera de l'aprovació o, des de la 7.14.0, el límit de temps de la instància (`APPROVAL_MAX_HOURS`);
- `delete`, quan s'elimina la tasca;
- `any`, qualsevol d'aquests.

Una aprovació en diverses [etapes](../forms/approval.html#approvers-and-stages) envia `approve` una sola vegada, quan se n'aprova l'última etapa. Un pas d'un formulari multipas pot tenir `notifications` pròpies: envien el seu `launch` i com ha acabat, mentre que els esdeveniments de la seva aprovació segueixen les `notifications` del formulari.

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

Un nom de canal que no existeix, o un canal de xat o webhook desactivat, s'omet, i el registre del servidor ho diu. Un canal de correu desactivat no s'omet: el correu surt pel canal de correu predeterminat, i el registre també ho diu. No surt cap correu mentre l'**URL arrel pública** (**Sistema > General**, pestanya **Servidor**) és buida. Un missatge que no es pot enviar s'escriu al registre i mai fa fallar la tasca.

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
        {% if var.choices.size > 0 %}
        <div>
          <strong>Opcions:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description | normalize_whitespace | escape_once }}" class="af-default-choice">{{ c.name }} {{ site.data.ui[site.docs_language].default_choice }}</span>
              {% else %}
              <span title="{{ c.description | normalize_whitespace | escape_once }}">{{ c.name }}</span>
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

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
