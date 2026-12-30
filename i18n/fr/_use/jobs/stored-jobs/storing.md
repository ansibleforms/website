---
layout: default
title: "Enregistrer et charger"
parent: "Jobs enregistrés"
nav_order: 1
translated_from: d36d758e375f574b555b98f93461278715017aad
---

# Enregistrer et charger
{: .no_toc }

Enregistrer les valeurs d'un formulaire, et le remplir à nouveau avec elles
{: .fs-6 .fw-300 }

---

Pour tous ceux dont le rôle a `allowStoredJobs` : enregistrer les valeurs d'un formulaire, et les charger.

Les jobs enregistrés conservent les valeurs d'un formulaire pour que vous puissiez les recharger, au lieu de remplir les mêmes champs à chaque fois.

Pour enregistrer, remplissez le formulaire, ouvrez la liste déroulante à côté de **Soumettre** et choisissez **Enregistrer**. Dans le panneau qui s'ouvre, intitulé **Enregistrer** avec le nom du formulaire, saisissez un **Nom**, une **Description** facultative et quand il est **Supprimé** (voir [Quand il est supprimé](removal.html)), puis cliquez sur **Enregistrer**. Les champs mot de passe et constantes ne sont jamais enregistrés. La boîte de dialogue d'un sous-formulaire, comme la ligne d'une liste, a ses propres **Charger depuis le stockage** et **Enregistrer dans le stockage**, et conserve des valeurs inachevées sans les valider.

Pour charger, sélectionnez **Charger depuis le stockage** en haut du formulaire. Le panneau liste vos jobs enregistrés pour ce formulaire, avec leurs dates de création et d'expiration ; sélectionnez-en un pour remplir le formulaire avec ses valeurs. Rien ne s'exécute tant que vous ne soumettez pas.

Depuis la 7.5.0, un job enregistré peut être partagé. Il reste à vous : les autres peuvent le charger, et seuls vous et les utilisateurs avec `showSettings` pouvez le modifier ou le supprimer. Les deux côtés ont besoin d'une option de rôle :

| Option de rôle | Ce qu'elle permet |
|---|---|
| `allowStoredJobsShare` | Activer **Partager avec d'autres utilisateurs** lors de l'enregistrement, ou sur la page du job enregistré |
| `allowStoredJobsViewAll` | Voir ceux que d'autres utilisateurs partagent sous **Charger depuis le stockage**, chacun avec le nom de son propriétaire |

Seuls les admins les ont par défaut. Les autres ne voient un job enregistré que pour un formulaire qu'ils peuvent ouvrir, sans ses valeurs de mot de passe, et un formulaire avec `allowStoredJobSharing: false` désactive le partage de ses jobs enregistrés.

Depuis la 7.14.0, un job enregistré ne garde aucun mot de passe, à aucun niveau : ceux saisis dans les lignes d'une liste, dans un sous-formulaire YAML ou dans la fenêtre d'un sous-formulaire, qui étaient enregistrés jusqu'à la 7.13, sont écartés aussi. Les jobs enregistrés plus anciens sont nettoyés au premier démarrage après la mise à niveau. Celui dont le formulaire ne peut pas être chargé s'affiche sans aucune valeur, est nommé dans le journal et est réessayé chaque jour et à chaque démarrage. Les [sauvegardes](../../production/backups.html) faites avant, y compris celle prise avant la mise à niveau, contiennent toujours les anciennes valeurs.

Les jobs enregistrés sont conservés dans la base de données d'AnsibleForms (table `stored_jobs`), avec le nom du formulaire, votre utilisateur sous la forme `<type>/<username>` (par exemple `local/admin`) et les valeurs en JSON. Un nom doit être unique par utilisateur et par formulaire ; enregistrer un second job portant le même nom échoue avec « Un formulaire enregistré portant ce nom existe déjà. »
