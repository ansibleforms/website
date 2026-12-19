---
layout: default
title: Approbations
parent: Votre profil
nav_order: 6
translated_from: ee21a50a3e8e328c74d2ed11236047ca0b9ab300
---

# Approbations
{: .no_toc }

Vos approbations à un utilisateur, groupe ou rôle en votre absence
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Ce que fait une délégation

À partir de 7.12.0, une délégation confie vos approbations à quelqu'un d'autre pour un temps, pour des vacances par exemple. Elle va à l'un des trois :

- **Un utilisateur** : cet utilisateur vote à votre place.
- **Un groupe** : tout membre du groupe vote à votre place.
- **Un rôle** : toute personne ayant le rôle vote à votre place.

Du premier au dernier jour, tous deux inclus, dans le fuseau horaire de l'app (**Paramètres > Apparence > Valeurs par défaut**), votre délégué approuve ou refuse à votre place à chaque étape d'approbation qui vous désigne : par l'un de vos rôles, l'un de vos groupes ou votre utilisateur. Voir [Délégation](../forms/approval.html#delegation) sur la page de l'approbation.

- Un groupe ou un rôle est vérifié au moment du vote : qui en fait partie alors peut voter à votre place.
- Vous comptez une fois dans le quorum de l'étape, quel que soit celui qui vote pour vous.
- Les votes du job disent qui a voté et pour qui : `approved by john, for ldap/maria`.
- Par un groupe ou un rôle, ils disent aussi lequel : `approved by john (ldap/DBAs), for ldap/maria`.
- Votre délégué ne vote jamais pour vous sur un job que vous avez lancé vous-même, sauf si l'approbation définit `allowSelf`.
- Votre délégué ne peut pas transmettre ce que vous lui avez délégué, et une délégation est sans effet tant que l'un de vous deux est bloqué.
- Vos groupes sont ceux de votre dernière connexion : un utilisateur d'annuaire qui ne s'est jamais connecté n'en a pas encore.

---

## La vue

À partir de 7.12.0, **Profil > Approbations** a deux onglets, chacun un tableau avec son nombre à côté de son nom :

- **Mes délégations** (`/profile/approvals`) : les délégations que vous avez données, avec **Délégué à**, le premier et le dernier jour et un commentaire.
- **Déléguées à moi** (`/profile/approvals/to-me`) : les délégations qui vous parviennent, avec **Délégué par**, en lecture seule.

**Déléguées à moi** liste celles qui vous sont données par votre nom, et celles qui vous parviennent par l'un de vos groupes ou rôles. Sa colonne **Délégué à** montre lequel. Chaque onglet a la recherche habituelle, **Colonnes** et **Exporter en CSV** sur la ligne de titre.

---

## Une nouvelle délégation

**Nouvelle délégation**, sur la ligne de titre de **Mes délégations**, ouvre une boîte de dialogue. Son premier champ, **Déléguer à**, choisit le type : **Utilisateur**, **Groupe** ou **Rôle**. Le champ en dessous suit ce choix :

- **Utilisateur** : `ldap/maria`. Qui approuve à votre place, en type/nom ; un nom seul est local.
- **Groupe** : `ldap/DBAs`. Tout membre du groupe peut approuver à votre place.
- **Rôle** : `dba`. Toute personne ayant le rôle peut approuver à votre place.

Pendant la saisie, il propose vos propres groupes et rôles, et tous les utilisateurs, groupes et rôles quand vous pouvez les voir dans les paramètres. Un nom inconnu est quand même accepté, comme un utilisateur d'annuaire qui ne s'est pas encore connecté.

Puis **Début** et **Fin**, le premier et le dernier jour, et un **Commentaire** facultatif, par exemple la raison.

- Une délégation à soi-même, une qui finit avant de commencer, ou une qui chevauche une autre des vôtres est refusée.
- **Supprimer la délégation**, dans le menu d'une ligne, en termine une.
- Une délégation conservée dans un dépôt affiche un cadenas à la place et se modifie dans ses fichiers.

---

## Qui peut déléguer

Tout utilisateur le peut, sauf si l'un de ses rôles désactive l'option de rôle `allowApprovalDelegation` (voir [Options de rôle](../repositories/roles.html#role-options)). La vue l'indique alors et ne propose pas **Nouvelle délégation**.

---

## Toutes les délégations, dans les paramètres

**Paramètres > Accès > Délégations** liste les délégations de tous les utilisateurs, pour un admin, avec l'icône d'un utilisateur, d'un groupe ou d'un rôle devant chaque délégué. **Nouveau** et **Modifier** ouvrent la même boîte de dialogue, avec aussi **Utilisateur**. Une délégation peut aussi venir d'un dépôt avec le type d'usage **Délégations**, dans une liste `controller_approval_delegations:` (voir [Configuration dans git](../repositories/config-as-code.html#approval-delegations)), ou de la section `approval_delegations:` du seed :

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays

  - user: ldap/tom
    delegate_type: group
    delegate_to: ldap/DBAs
    start: 2027-02-01
    end: 2027-02-14
```

`delegate_type` vaut `user`, `group` ou `role`, `user` s'il est omis, et dit ce que `delegate_to` désigne.

Chaque entrée est retrouvée par son utilisateur et son premier jour.
