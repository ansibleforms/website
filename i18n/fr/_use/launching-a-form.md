---
layout: default
title: "Lancer un formulaire"
nav_order: 1
translated_from: 0e95028adc716756c6a7ec511ea412b657e9313e
---

# Lancer un formulaire
{: .no_toc }

Trouver un formulaire, le remplir, et démarrer son job maintenant ou plus tard
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour tous ceux qui utilisent des formulaires : de la page des formulaires à un job en cours.

---

## Trouver le formulaire

**Formulaires**, dans l'en-tête, affiche tous les formulaires que vous pouvez exécuter. Ce que vous voyez dépend de vos [rôles](profile/permissions.html) : un collègue peut donc voir d'autres formulaires.

![La page des formulaires](assets/screenshots/dashboard.jpg)

- **Catégories** : le menu de gauche regroupe les formulaires ; **Tous les formulaires** les affiche tous.
- **Rechercher** : le champ au-dessus des formulaires les filtre par nom.
- **Favoris** : depuis la 7.11.0, l'étoile sur un formulaire, ou **Favori** sur sa page, l'ajoute à vos favoris, et **Favoris** n'affiche alors que ceux-là. Ils vous suivent dans tous les navigateurs.
- **Tuiles** ou **Liste** : change la façon dont les formulaires sont affichés.

Si un formulaire que vous attendiez n'apparaît pas, c'est le plus souvent une question de rôles : voir [Un formulaire manque dans le tableau de bord](troubleshooting.html#a-form-is-missing-from-the-dashboard).

---

## Le remplir

Ouvrez le formulaire et remplissez ses champs. Un champ peut dépendre d'un autre : une liste peut se remplir après que vous avez choisi une valeur au-dessus, et un champ peut apparaître ou disparaître au fur et à mesure.

![Un formulaire](assets/screenshots/form.jpg)

- **Les champs obligatoires** doivent avoir une valeur, et une valeur qui enfreint une règle est signalée avec la raison.
- **Pages** : un [assistant](forms/wizard.html) demande ses champs une étape à la fois.
- **Rechercher**, au-dessus des champs, met en évidence les champs dont le nom contient le texte que vous saisissez ; **Entrée** passe au suivant.
- **Charger depuis le stockage**, au-dessus des champs quand votre rôle l'a, remplit le formulaire avec des valeurs que vous avez [enregistrées](jobs/stored-jobs.html) auparavant.
- **Historique** montre la durée habituelle du formulaire, son taux de réussite et ses dernières exécutions, à partir de la 7.14.0 (voir [Historique du formulaire](jobs/actions.html#form-history)).
- **Variables supplémentaires**, quand votre rôle l'a, donne un aperçu de ce que recevra le job.
- **Un lien avec des valeurs** : `/form/<name>?field=value` ouvre le formulaire avec ce champ rempli, à la place de sa valeur par défaut. Joignez-en plusieurs avec `&`, et répétez un champ qui accepte plusieurs valeurs : `?env=dev&env=test`.
- **Le panneau des avertissements** : un triangle orange au-dessus des champs indique que le formulaire a un problème, comme une requête qui échoue ou une référence à un champ inconnu ; cliquez dessus pour les lire.
- **Les boutons de débogage**, avec l'[option de rôle](repositories/role-options.html) `showDebugButtons` : la loupe au-dessus des champs affiche les champs masqués, celle à côté d'un champ son expression, et l'œil sa valeur brute.

---

## Le lancer

**Soumettre** démarre le job. La flèche à côté contient les autres choix, chacun affiché quand votre rôle le permet :

| Choix | Ce qui se passe |
|---|---|
| **Soumettre** | Le job démarre maintenant |
| **Exécuter plus tard (une seule fois)** | Le job s'exécute une fois, à la date et à l'heure que vous choisissez |
| **Planifier (récurrent)** | Le formulaire s'exécute de façon répétée, selon une planification |
| **Enregistrer** | Rien ne s'exécute : les valeurs sont conservées, pour les recharger plus tard |

Le deuxième et le troisième sont décrits dans [Planifications](jobs/schedules.html), le dernier dans [Jobs enregistrés](jobs/stored-jobs.html).

---

## Après le lancement

La sortie du job apparaît sous le formulaire et suit le job jusqu'à sa fin. Vous pouvez quitter la page : le job continue, et vous le retrouvez sous **Jobs**.

- **Il attend une approbation** : quelqu'un doit d'abord donner son accord, voir [Approbations](profile/approvals.html).
- **Il s'exécute** : suivez sa sortie, ou arrêtez-le avec **Interrompre**, voir [Suivre un job](jobs/following.html).
- **Il est terminé** : **Fermer la sortie** revient au formulaire avec ses valeurs. Depuis la 7.10.0, la flèche à côté du statut ouvre un menu pour planifier ces valeurs, les exécuter plus tard ou les enregistrer.
- **Il a échoué** : lisez la sortie, puis [relancez-le](jobs/actions.html#relaunch-a-job) quand votre rôle le permet.

Ce que le serveur vérifie lors d'un lancement, et les autres façons de démarrer un job, sont décrits dans [Lancer un job](jobs/actions.html#launch-a-job).
