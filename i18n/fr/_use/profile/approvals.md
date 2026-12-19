---
layout: default
title: Approbations
parent: Votre profil
nav_order: 6
translated_from: 6f23763aa676f77549aa2eff602909b856ad7196
---

# Approbations
{: .no_toc }

Confiez vos approbations à un autre utilisateur pendant votre absence
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Ce que fait une délégation

Depuis la 7.12.0, une délégation confie vos approbations à un autre utilisateur pour un temps, pour des congés par exemple.

Du premier au dernier jour, tous deux inclus, dans le fuseau horaire de l'app (**Paramètres > Apparence > Valeurs par défaut**), votre délégué approuve ou refuse à votre place à chaque étape d'approbation qui vous désigne : par l'un de vos rôles, l'un de vos groupes ou votre utilisateur. Les votes du job disent qui a voté et pour qui, `approved by john, for ldap/maria`, et vous comptez une fois dans le quorum de l'étape, quel que soit le votant. Voir [Délégation](../forms/approval.html#delegation) sur la page de l'approbation.

- Votre délégué ne vote jamais pour vous sur un job que vous avez lancé vous-même, sauf si l'approbation définit `allowSelf`.
- Votre délégué ne peut pas transmettre ce que vous lui avez délégué, et une délégation est sans effet tant que l'un de vous deux est bloqué.
- Vos groupes sont ceux de votre dernière connexion : un utilisateur d'annuaire qui ne s'est jamais connecté n'en a pas encore.

---

## Vos délégations

**Profil > Approbations** liste vos délégations, avec l'utilisateur, le premier et le dernier jour et un commentaire. **Nouvelle délégation**, sur la ligne de titre, ouvre une boîte de dialogue :

| Champ | Ce qu'il attend |
|---|---|
| **Déléguer à** | L'utilisateur, en `<type>/<username>` : `ldap/john`, `entraid/anna`, ou un nom seul pour un utilisateur local |
| **Début**, **Fin** | Le premier et le dernier jour |
| **Commentaire** | Facultatif, par exemple le motif |

Une délégation à soi-même, une qui finit avant de commencer, ou une qui chevauche une autre des vôtres est refusée. **Supprimer la délégation**, dans le menu d'une ligne, en termine une. Une délégation conservée dans un dépôt affiche un cadenas à la place et se modifie dans ses fichiers.

En dessous, **Déléguées à moi** liste les délégations que d'autres vous ont données, en lecture seule.

---

## Qui peut déléguer

Tout utilisateur le peut, sauf si l'un de ses rôles désactive l'option de rôle `allowApprovalDelegation` (voir [Options de rôle](../repositories/roles.html#role-options)). La vue l'indique alors et ne propose pas **Nouvelle délégation**.

---

## Toutes les délégations, dans les paramètres

**Paramètres > Accès > Délégations** liste les délégations de tous les utilisateurs, pour un admin. **Nouveau** et **Modifier** ouvrent la même boîte de dialogue, avec aussi **Utilisateur**. Une délégation peut aussi venir d'un dépôt avec le type d'usage **Délégations**, dans une liste `controller_approval_delegations:` (voir [Configuration dans git](../repositories/config-as-code.html#approval-delegations)), ou de la section `approval_delegations:` du seed :

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays
```

Chaque entrée est retrouvée par son utilisateur et son premier jour.
