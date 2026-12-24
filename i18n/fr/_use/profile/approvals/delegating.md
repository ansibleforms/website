---
layout: default
title: "Déléguer vos approbations"
parent: "Approbations"
nav_order: 2
translated_from: 167ffb453463f024205ddb945cf7cce6af2c0a27
---

# Déléguer vos approbations
{: .no_toc }

Laisser quelqu'un d'autre approuver pour vous en votre absence
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour tous ceux qui approuvent des jobs : ce que peut faire un délégué, et comment en nommer un.

---

## Ce que fait une délégation

À partir de 7.12.0, une délégation confie vos approbations à quelqu'un d'autre pour un temps, pour des vacances par exemple. Elle va à l'un des trois :

- **Un utilisateur** : cet utilisateur vote à votre place.
- **Un groupe** : tout membre du groupe vote à votre place.
- **Un rôle** : toute personne ayant le rôle vote à votre place.

Du premier au dernier jour, tous deux inclus, dans le fuseau horaire de l'app (**Paramètres > Apparence > Valeurs par défaut**), votre délégué approuve ou refuse à votre place à chaque étape d'approbation qui vous désigne : par l'un de vos rôles, l'un de vos groupes ou votre utilisateur. Voir [Délégation](../../forms/approval.html#delegation) sur la page de l'approbation.

- Un groupe ou un rôle est vérifié au moment du vote : qui en fait partie alors peut voter à votre place.
- Vous comptez une fois dans le quorum de l'étape, quel que soit celui qui vote pour vous.
- Les votes du job disent qui a voté et pour qui : `approved by john, for ldap/maria`.
- Par un groupe ou un rôle, ils disent aussi lequel : `approved by john (ldap/DBAs), for ldap/maria`.
- Votre délégué n'approuve jamais pour vous un job que vous avez lancé vous-même, sauf si l'approbation définit `allowSelf`, mais peut le rejeter.
- Votre délégué ne peut pas transmettre ce que vous lui avez délégué, et une délégation est sans effet tant que l'un de vous deux est bloqué.
- La cloche et **Jobs > En attente d'approbation** montrent à votre délégué les jobs qui vous attendent. Un message ne va toujours qu'aux adresses et aux canaux que nomme le formulaire : prévenez donc votre délégué, ou utilisez un canal partagé.
- Votre délégué peut aussi voter depuis Slack : le vote y compte pour vous comme dans l'application.
- Les groupes sont ceux de la dernière connexion : un utilisateur externe (LDAP ou SSO) qui ne s'est jamais connecté n'en a pas encore.

---

## La vue Approbations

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

Un rôle se choisit dans une liste de tous les rôles de l'application. Un utilisateur ou un groupe se saisit : l'application propose vos propres groupes, et tous les utilisateurs et groupes quand vous pouvez les voir dans les paramètres. Un nom inconnu est quand même accepté, comme un utilisateur externe (LDAP ou SSO) qui ne s'est pas encore connecté.

Puis **Début** et **Fin**, le premier et le dernier jour, et un **Commentaire** facultatif, par exemple la raison.

- Une délégation à soi-même, une qui finit avant de commencer, ou une qui chevauche une autre des vôtres est refusée.
- **Supprimer la délégation**, dans le menu d'une ligne, en termine une.
- Une délégation conservée dans un dépôt ou dans le seed de configuration affiche un cadenas à la place et se modifie là.
- Une délégation terminée n'est plus listée.
- Avec l'[option de rôle](../../repositories/role-options.html) `allowApprovalDelegation` désactivée, vous ne pouvez pas déléguer, et les délégations que vous avez déjà faites ne comptent plus.
