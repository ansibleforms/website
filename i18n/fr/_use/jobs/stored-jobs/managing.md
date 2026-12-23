---
layout: default
title: "La page des jobs enregistrés"
parent: "Jobs enregistrés"
nav_order: 2
translated_from: 16e22dc0b82ec264d3b7252c3514d4fe7b552eba
---

# La page des jobs enregistrés
{: .no_toc }

Trouver, modifier, ouvrir et supprimer les jobs enregistrés
{: .fs-6 .fw-300 }

---

Pour tous ceux dont le rôle a `allowStoredJobs` : la liste, et ce que propose chaque ligne.

**Jobs > Enregistrés** liste vos jobs enregistrés avec leur formulaire, leur utilisateur, leur visibilité (**Privée** ou **Partagé**), et leurs dates de création et d'expiration. Un utilisateur avec `showSettings` voit ceux de tout le monde. Ce que d'autres ont partagé avec vous n'est pas ici : vous le trouvez sous **Charger depuis le stockage** sur son formulaire.

Depuis la 7.6.0, `allowStoredJobs` suffit à ouvrir **Jobs > Enregistrés** et son bouton **Nouveau job enregistré**, qui demandaient avant aussi `showSettings` ou `allowScheduledJobs`. Sa liste **Formulaire** propose les formulaires que vos rôles ouvrent ; les utilisateurs avec `showSettings` ou `allowScheduledJobs` ont tous les formulaires.

Depuis la 7.7.0, la liste a une colonne triable **Dernière utilisation**, qui distingue les jobs enregistrés utilisés des abandonnés.

- **Modifier** ouvre la page propre au job enregistré : ses **Détails** (nom, description, formulaire, utilisateur, s'il est partagé, dates de création et de dernière utilisation, et quand il est supprimé), ses **Valeurs**, les valeurs de champ enregistrées en YAML, qui peuvent y être modifiées et enregistrées, et ses **Exécutions**.
- **Ouvrir dans le formulaire** ouvre son formulaire avec les valeurs enregistrées remplies ; rien ne s'exécute tant que vous ne soumettez pas.
- **Supprimer** le supprime. Vous pouvez modifier et supprimer vos propres jobs enregistrés ; les utilisateurs disposant de `showSettings` peuvent le faire avec n'importe lequel.
