---
layout: default
title: "Dans git"
parent: "Avertissement"
nav_order: 4
translated_from: 8e9960b1f3abd3b45a3576a3ef1ca7db07a10c89
---

# Dans git
{: .no_toc }

Conserver les versions de l'avertissement dans un dépôt ou dans le seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : depuis la 7.8.0, les textes peuvent vivre dans git, relus comme n'importe quel autre fichier. Qui les a acceptés reste uniquement dans l'application.

---

## Où les écrire

Les deux endroits prennent les mêmes éléments :

| Endroit | Clé | En savoir plus |
|---|---|---|
| Un dépôt avec `use_for_disclaimer` | `controller_disclaimer:` | [Configuration en tant que code](../repositories/config-as-code.html) et son type [Avertissement](../repositories/config-types.html#disclaimer) |
| Le seed de configuration | `disclaimer:`, ses versions sous `items:` | [Exemple](../seed/example.html) |

Par exemple, dans un dépôt :

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: |
      This system is for authorised use only.
      Everything you do in it is recorded.
    checkbox_label: I have read and agree to these terms.
    enabled: true
```

---

## Les champs

Comme une version est retrouvée par son numéro, ne changez jamais celui d'une version déjà utilisée :

| Champ | Signification |
|---|---|
| `version` | Son numéro, à partir de 1. Obligatoire |
| `title`, `text`, `checkbox_label` | Ce qu'affiche la boîte de dialogue : un titre et un libellé de 200 caractères au maximum, un texte de 20000 au maximum |
| `enabled` | Si les utilisateurs acceptent celle-ci ; une seule version au plus |
| `ask_again` | Avec un titre, un texte ou un libellé modifié, `true` redemande à tous ceux qui l'ont acceptée |

---

## Modifier un texte dans git

Ce qu'il faut écrire dépend de ceux à qui redemander :

| Ce que vous voulez | Ce qu'il faut modifier |
|---|---|
| Corriger une coquille, sans redemander à personne | Le texte de la version |
| Modifier le texte, et redemander à tout le monde | Le texte, avec `ask_again: true` |
| De nouvelles conditions, en gardant la trace des anciennes | Ajoutez une entrée avec la `version` suivante et `enabled: true`, et mettez l'ancienne à `enabled: false` |
