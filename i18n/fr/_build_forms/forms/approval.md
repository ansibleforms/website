---
layout: default
title: Points d'approbation
parent: "Types de formulaire"
nav_order: 8
translated_from: 068e14af25fe0725e85a756a167801c307ecf3ef
---

# Points d'approbation
{: .no_toc }

Mettre un job en pause jusqu'à ce que quelqu'un l'approuve
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Fonctionnement

Un point d'approbation met le job en pause à son emplacement dans le formulaire jusqu'à ce qu'un approbateur y réponde :

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign approval_object = form_object.help | where: "name", "Approval point" | first %}

{{ approval_object.description | markdownify }}

---

## Approuver son propre job

Depuis la 7.3.0, l'utilisateur qui a lancé un job ne peut pas l'approuver, même avec l'un des rôles de l'approbation : il faut donc une deuxième personne ; un admin peut toujours approuver, y compris ses propres jobs. Celui qui l'a lancé peut toujours rejeter (retirer) son propre job. Définissez `allowSelf: true` s'il peut aussi l'approuver, par exemple dans un formulaire de test :

```yaml
approval:
  title: Approve the change
  message: Please approve this change
  roles:
    - approvers
  allowSelf: true
```

---

## Approbateurs et étapes

Depuis la 7.12.0, une approbation désigne ses approbateurs par `roles`, `groups` locaux (`local/<group>`) et `users` (`<type>/<username>`, un nom seul étant local), l'un des trois ou plusieurs. Avec `stages`, l'approbation se déroule dans l'ordre : chaque étape a ses propres approbateurs, `required`, `timeout` et `onTimeout`, et un `title` facultatif. L'étape suivante commence quand une étape est approuvée ; un refus à n'importe quelle étape termine le job. Un chef d'équipe, puis 2 DBA sur 3 :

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

Qui a approuvé une étape ne peut pas approuver une étape suivante, chaque étape demande donc une autre personne ; mettez `allowSameApprover: true` pour le permettre. La page du job montre les étapes en chaîne, avec les votes de l'étape en cours et qui doit encore décider. Un formulaire avec une seule approbation et sans `stages` fonctionne comme avant, comme une seule étape.

Dans le designer, la section **Demander une approbation** de l'onglet **Visuel** d'un formulaire modifie les étapes : **Ajouter une étape** en ajoute une, et chacune a son titre, ses rôles, groupes, utilisateurs, son quorum et son délai.

---

## Délégation

Depuis la 7.12.0, un utilisateur absent confie ses approbations à un autre utilisateur, un groupe ou un rôle pour un temps, depuis **Profil > Approbations** (voir [Approbations](../profile/approvals.html)). Du premier au dernier jour, le délégué approuve ou refuse à sa place à chaque étape qui le désigne, et les votes du job l'indiquent : `approved by john, for ldap/maria`.

- À un groupe ou un rôle, tout membre du groupe ou toute personne ayant le rôle peut voter, vérifié au moment du vote.
- Son vote dit lequel : `approved by john (ldap/DBAs), for ldap/maria`.
- Un utilisateur compte une fois dans le `required` d'une étape, qu'il vote lui-même ou que son délégué vote.
- Le délégué ne vote jamais pour l'utilisateur qui a lancé le job, sauf si `allowSelf` est défini.
- Un délégué ne peut pas transmettre ce qui lui a été délégué, et un utilisateur bloqué ne délègue pas et n'est pas délégué.

---

## Attributs

Les attributs d'un point d'approbation :

<table>
  <thead>
    <tr>
      <th>Attribut</th>
      <th>Commentaires</th>
    </tr>
  </thead>
  <tbody>
    {% for var in approval_object.items %}
    <tr>
      <td>
        <span id="approval_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / obligatoire</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / unique</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">ajouté dans la version {{var.version}}</span>{% endif %}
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

## Exemples

Exemples de points d'approbation, en YAML :

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}La définition, en YAML :{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
