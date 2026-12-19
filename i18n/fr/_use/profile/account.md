---
layout: default
title: Compte
parent: Votre profil
nav_order: 1
translated_from: f70bede1728efd0d7cc26efcef2d4ff341ef5ca6
---

# Compte
{: .no_toc }

Avec quel compte vous êtes connecté
{: .fs-6 .fw-300 }

---

La vue Compte montre sous quel nom vous êtes connecté et ce qui détermine vos accès. Depuis la 7.12.0, elle a trois onglets, chacun un tableau en lecture seule comme sa liste sous **Paramètres > Accès**, qui ne montre que vous :

- **Utilisateur** : votre ligne de la liste des utilisateurs, avec votre nom d'utilisateur, sa source (compte local, LDAP, Microsoft Entra ID ou OpenID Connect), e-mail et dernière connexion.
- **Groupes** : les groupes qui viennent avec votre connexion, comme `local/admins` ou `ldap/Domain Admins`.
- **Rôles** : les [rôles](../repositories/roles.html) qui correspondent à ces groupes et à votre utilisateur. Ils déterminent les formulaires que vous voyez et les options dont vous disposez.

Chaque onglet a sa propre adresse (`/profile/account/groups`, `/profile/account/roles`) et sa propre recherche, ses colonnes et son export, comme toute liste. Avant la 7.12.0, la vue était une carte de lignes.
