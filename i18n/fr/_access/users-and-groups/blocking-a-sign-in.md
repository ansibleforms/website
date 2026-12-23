---
layout: default
title: "Bloquer une connexion"
parent: "Utilisateurs et groupes"
nav_order: 4
translated_from: e25457cd15d05260cbf0901d45d8d4ce88073fe8
---

# Bloquer une connexion
{: .no_toc }

Empêcher un utilisateur d'entrer sans rien supprimer
{: .fs-6 .fw-300 }

---

Pour les administrateurs : mettez fin aux sessions d'un utilisateur et refusez sa prochaine connexion.

L'interrupteur **Autoriser la connexion** sur la page d'un utilisateur bloque cet utilisateur, local ou issu d'un annuaire, sans rien supprimer.

Une fois l'interrupteur désactivé et enregistré avec **Enregistrer**, après une confirmation, les sessions et les jetons d'API de l'utilisateur se terminent immédiatement et toute connexion est refusée jusqu'à ce que vous le réactiviez. La liste des utilisateurs propose **Bloquer la connexion** et **Autoriser la connexion** dans le menu de chaque ligne pour la même chose, sans enregistrement. Un jeton d'un fournisseur d'[authentification JWT](../authentication/jwt.html) est refusé en moins de 30 secondes.

Vous ne pouvez bloquer ni l'utilisateur `admin`, ni votre propre connexion.
