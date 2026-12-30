---
layout: default
title: "Points d'approbation"
parent: "Fichiers de formulaire"
nav_order: 6
translated_from: 1a92f5e0efea46e97b6e462891fde124b7f755de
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

Depuis la 7.3.0, l'utilisateur qui a lancé un job ne peut pas l'approuver, même avec l'un des rôles de l'approbation : il faut donc une deuxième personne ; un admin peut toujours approuver, y compris ses propres jobs. Celui qui l'a lancé et qui fait partie de ses approbateurs peut toujours rejeter son propre job, pour le retirer. Définissez `allowSelf: true` s'il peut aussi l'approuver, par exemple dans un formulaire de test :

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

Depuis la 7.12.0, une approbation désigne ses approbateurs par `roles`, `groups` (`<type>/<group>`) et `users` (`<type>/<username>`), un ou plusieurs des trois. Le type est `local`, `ldap`, `entraid` ou `oidc`, et un nom seul est local. Une approbation qui n'en désigne aucun attend un admin. Avec `stages`, l'approbation se déroule dans l'ordre : chaque étape a ses propres approbateurs, `required`, `timeout` et `onTimeout`, et, en option, ses propres `title`, `notifications` et `channels`. L'étape suivante commence quand une étape est approuvée ; un rejet à n'importe quelle étape termine le job. Un chef d'équipe, puis 2 DBA sur 3 :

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

Qui a approuvé une étape ne peut pas approuver une étape suivante, chaque étape demande donc une autre personne ; mettez `allowSameApprover: true` pour le permettre. Un admin le peut toujours. La page du job montre les étapes en chaîne, avec les votes de l'étape en cours et qui doit encore décider. Un formulaire avec une seule approbation et sans `stages` fonctionne comme avant, comme une seule étape.

Dans le designer, la section **Demander une approbation** de l'onglet **Visuel** d'un formulaire modifie les étapes : **Ajouter une étape** en ajoute une, et chacune a son titre, ses rôles, groupes, utilisateurs, son quorum et son délai.

---

## Plusieurs approbateurs

Depuis la 7.12.0, `required` dit combien de personnes différentes doivent approuver avant que le job ne s'exécute, 1 par défaut. Ici, deux des DBA doivent être d'accord :

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  required: 2
```

- Le job continue d'attendre d'ici là, et sa sortie compte les votes : `approved by alice, 1 of 2`.
- Chaque personne vote une fois. Le vote d'un délégué compte pour la personne qu'il remplace.
- Un seul rejet le refuse, quel que soit le nombre d'approbations déjà données.
- Un admin compte comme un seul approbateur.
- Un `required` supérieur au nombre d'`users`, sans rôles ni groupes, est refusé à l'enregistrement du formulaire : il ne pourrait jamais être atteint.

Avec `stages`, chaque étape a son propre `required`.

---

## Un délai

Depuis la 7.12.0, `timeout` dit combien de secondes le job attend son approbation, et `onTimeout` ce qui se passe ensuite : `reject`, la valeur par défaut, ou `approve`. Celle-ci est rejetée au bout d'un jour :

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  timeout: 86400
  onTimeout: reject
```

- Sans `timeout`, ou avec `0`, le job attend que quelqu'un décide ou, depuis la 7.14.0, que la limite de temps de l'instance soit atteinte, quand elle en a une.
- Avec un `required` supérieur à 1, `onTimeout` décide quel que soit le nombre d'approbations à ce moment-là.
- Avec `stages`, chaque étape a le sien ; une étape approuvée par son délai démarre l'étape suivante.
- La sortie du job le dit, `expired after 86400 seconds` ou `automatically approved after 86400 seconds`. Ce n'est pas un vote.
- Une [notification](../notifications/jobs.html) avec `onEvent: [timeout]` vous en informe.

Depuis la 7.14.0, un admin peut fixer une limite de temps en heures pour chaque approbation sans `timeout` propre : [`APPROVAL_MAX_HOURS`](../customization/features.html#env_APPROVAL_MAX_HOURS), sous **Paramètres > Système > Jobs**, dans l'onglet **Limites**. Elle vaut `0` par défaut, ce qui ne fixe aucune limite.

- Un job qui attend aussi longtemps est rejeté, et sa sortie indique `expired after 48 h (APPROVAL_MAX_HOURS)`. L'événement `timeout` est envoyé aussi.
- Une approbation avec un `timeout` le garde, plus court ou plus long, avec son `onTimeout`.
- Avec `stages`, chaque étape sans `timeout` compte à partir de son propre début.
- Une modification s'applique sans redémarrage, aussi aux jobs déjà en attente.

La [tâche système](../jobs/system-tasks.html) **Terminer les approbations expirées** vérifie les deux toutes les minutes.

---

## Qui a voté

Depuis la 7.12.0, chaque vote est conservé : qui a approuvé ou rejeté, quand, pour qui, et un commentaire facultatif. La page du job les montre sous **Votes**, et ils restent après le nettoyage du job. Voir [Qui a voté](../profile/approvals/answering.html#who-voted).

---

## Dans un workflow

Un [workflow](../workflows/running.html#approvals) demande une approbation à ses nœuds d'approbation, avec les approbateurs, les étapes et les canaux de l'`approval` de son formulaire. Un nœud peut définir son propre quorum et son propre délai.

---

## Demander dans Slack, Teams, Telegram ou par mail

Une approbation envoie sa demande aux adresses mail de `notifications` et aux [canaux de notification](../notification-channels.html) de `channels` :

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

Depuis la 7.12.0, le message propose **Approuver** et **Rejeter**. Ils votent directement dans Slack quand le canal utilise une [app Slack](../notification-channels/slack.html#voting-from-slack), et ouvrent la revue du job dans AnsibleForms depuis un webhook Slack, Microsoft Teams, Telegram et un mail. Voir [Demandes d'approbation](../notifications/approvals.html).

---

## Délégation

Depuis la 7.12.0, un utilisateur absent confie ses approbations à un autre utilisateur, un groupe ou un rôle pour un temps, depuis **Profil > Approbations** (voir [Approbations](../profile/approvals.html)). Du premier au dernier jour, le délégué approuve ou refuse à sa place à chaque étape qui le désigne, et les votes du job l'indiquent : `approved by john, for ldap/maria`.

- À un groupe ou un rôle, tout membre du groupe ou toute personne ayant le rôle peut voter, vérifié au moment du vote.
- Son vote dit lequel : `approved by john (ldap/DBAs), for ldap/maria`.
- Un utilisateur compte une fois dans le `required` d'une étape, qu'il vote lui-même ou que son délégué vote.
- Le délégué n'approuve jamais pour l'utilisateur qui a lancé le job, sauf si `allowSelf` est défini, mais peut le rejeter pour lui.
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

## Exemples

Exemples de points d'approbation, en YAML :

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
