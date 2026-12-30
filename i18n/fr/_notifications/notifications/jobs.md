---
layout: default
title: "Notifications de jobs"
nav_order: 2
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: 60a2ba709a6dae4ebbb91cbe3ecc7554ffde5c17
---

# Notifications de jobs
{: .no_toc }

Un mail ou un message de chat quand un job se termine ou change
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## À quoi elles servent

Un formulaire peut tenir les gens informés du déroulement de ses jobs. Un formulaire de patch nocturne, par exemple, peut rester silencieux quand tout va bien et publier dans le canal Teams de l'équipe d'exploitation, et lui envoyer un mail, dès qu'un passage échoue. Tout se règle dans les `notifications` du formulaire, si bien que chaque formulaire décide lui-même qui est informé, et quand.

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

## Qui est informé

`recipients` sont des adresses mail : chacune reçoit un mail. `channels` sont les noms de [canaux de notification](../notification-channels.html) qu'un admin a ajoutés sous **Connexions > Notifications** : Slack, Microsoft Teams, Telegram ou un webhook, dont chacun reçoit un court message nommant le formulaire, le job et ce qui s'est passé, avec un lien vers le job. Un formulaire a besoin de l'un des deux, ou des deux.

Un canal mail peut aussi être nommé dans `channels`. Le mail aux `recipients` passe alors par ce serveur au lieu de celui par défaut, ce qui convient à un formulaire dont les mails doivent partir par un relais particulier. Sans `recipients`, un canal mail n'envoie rien.

Le mail sur un job terminé contient la sortie du job ; les canaux de chat et les webhooks ne reçoivent que le message court.

---

## Quand c'est envoyé

Deux listes disent quand : `onStatus` pour la façon dont un job se termine, `onEvent` pour ce qui lui arrive en cours de route. Sans `onStatus`, chaque fin est envoyée, comme avec `any`, même quand le formulaire définit `onEvent` ; une liste vide, `onStatus: []`, n'en envoie aucune.

`onStatus` se déclenche quand un job se termine :

- `success`, `failed` ou `aborted`, le résultat du job ;
- `warning`, un job qui s'est terminé mais [requiert une attention](../jobs/statuses.html#a-job-that-needs-attention) ;
- `changed` (depuis la 7.12.0), un job terminé en succès, avertissement ou échec qui a modifié quelque chose sur un hôte ; le message nomme les hôtes modifiés ;
- `abandoned` (depuis la 7.14.0), un job qu'AnsibleForms a perdu, parce que son runner ou le nœud qui le suivait a disparu ;
- `any`, chacune de ces fins.

Un job rejeté n'est pas une fin ici mais l'événement `reject` ci-dessous, ou `timeout` quand son approbation a expiré. Jusqu'à la 7.13, un job `abandoned` n'envoie rien.

Depuis la 7.14.0, `any`, ou l'absence de `onStatus`, couvre un [job abandonné](../jobs/cleanup.html#abandoned-jobs), et `failed` ne le couvre pas. Son message est envoyé une seule fois, 10 minutes ou plus après l'abandon du job, et seulement s'il est toujours abandonné : un job qui est de nouveau suivi et se termine dans ce délai envoie sa vraie fin à la place.

`onEvent` se déclenche quand quelque chose arrive à un job en cours de route :

- `launch` et `relaunch`, quand il démarre ou redémarre ;
- `approve` et `reject`, quand son approbation est décidée, et `timeout`, quand c'est le délai de l'approbation qui l'a décidée ou, depuis la 7.14.0, la limite de temps de l'instance (`APPROVAL_MAX_HOURS`) ;
- `delete`, quand le job est supprimé ;
- `any`, chacun d'eux.

Une approbation en plusieurs [étapes](../forms/approval.html#approvers-and-stages) envoie `approve` une seule fois, quand sa dernière étape est approuvée. Une étape d'un formulaire multi-étapes peut avoir ses propres `notifications` : elles envoient son `launch` et la façon dont elle s'est terminée, tandis que les événements de son approbation suivent les `notifications` du formulaire.

Un formulaire qui veut connaître chaque décision sur ses approbations, et les échecs, combine les deux :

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

## Quand un message ne peut pas partir

Un nom de canal qui n'existe pas, ou un canal de chat ou webhook désactivé, est ignoré, et le journal du serveur l'indique. Un canal mail désactivé n'est pas ignoré : le mail passe à la place par le canal mail par défaut, et le journal l'indique aussi. Aucun mail ne part tant que l'**URL racine publique** (**Système > Général**, onglet **Serveur**) est vide. Un message qui ne peut pas être envoyé est écrit dans le journal et ne fait jamais échouer le job.

Les mails sont construits à partir de modèles HTML que vous pouvez remplacer par les vôtres : voir [Modèles de mail](#mail-templates).

---

## Modèles de mail

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign notifications_object = form_object.help | where: "name", "Notifications" | first %}

{{ notifications_object.description | markdownify }}

---

## Attributs

Les attributs de l'objet `notifications` :

<table>
  <thead>
    <tr>
      <th>Attribut</th>
      <th>Commentaires</th>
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
          <strong>Choix :</strong><br>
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
          <strong>Par défaut :</strong><br>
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

Exemples de notifications, en YAML :

{% for example in notifications_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
