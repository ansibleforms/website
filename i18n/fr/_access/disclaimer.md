---
layout: default
title: "Avertissement"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /disclaimer/general.html
permalink: /disclaimer.html
translated_from: e29360765b7817d93acb2a390364ad265990e848
---

# Avertissement
{: .no_toc }

Des conditions que chaque utilisateur accepte une fois avant d'utiliser l'application, enregistrées avec qui a accepté quelle version et quand
{: .fs-6 .fw-300 }

---

Pour les administrateurs : demandez à chaque utilisateur d'accepter des conditions d'utilisation, dans **Paramètres > Accès > Avertissement**, avec l'option de rôle `showSettings` ou, depuis la 7.13.0, `showAccessSettings`.

---

## Fonctionnement

Un avertissement se compose d'un titre, d'un texte et d'une case à cocher, conservés en versions numérotées :

1. Vous [ajoutez une version](disclaimer/versions.html#adding-a-version) avec votre texte. Personne ne la voit encore.
2. Vous [l'activez](disclaimer/versions.html#enabling-a-version). Une seule version au plus est activée : celle que les utilisateurs acceptent.
3. Chaque utilisateur [l'accepte une fois](disclaimer/what-users-see.html), après s'être connecté, et l'application ne fait rien d'autre pour lui d'ici là.
4. Chaque [acceptation](disclaimer/acceptances.html) est enregistrée : qui, quelle version, quand et depuis où.

Sans version activée, rien n'est demandé à personne.

---

## Dans cette section

Chaque sujet a sa propre page :

| Page | Contenu |
|---|---|
| [Ce que voient les utilisateurs](disclaimer/what-users-see.html) | La boîte de dialogue, quand elle revient, et ce que l'API répond d'ici là |
| [Versions](disclaimer/versions.html) | Ajouter, activer, modifier et supprimer une version |
| [Acceptations](disclaimer/acceptances.html) | Qui a accepté, et redemander à certains utilisateurs |
| [Dans git](disclaimer/in-git.html) | Conserver les versions dans un dépôt ou dans le seed |

Depuis la 7.3.0, la page liste toutes les versions, et chaque version a sa propre page. Jusqu'à la 7.2, elle avait à la place trois onglets (**Général**, **Versions** et **Acceptations**) ; la mise à jour conserve toutes les versions.
