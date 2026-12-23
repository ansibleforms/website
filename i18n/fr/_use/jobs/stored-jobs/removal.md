---
layout: default
title: "Quand il est supprimé"
parent: "Jobs enregistrés"
nav_order: 4
translated_from: b5850a37b7666bc90b83b16ed26629af6a56fff7
---

# Quand il est supprimé
{: .no_toc }

À une date, après des jours sans utilisation, ou jamais
{: .fs-6 .fw-300 }

---

Pour les utilisateurs qui enregistrent des jobs, et pour l'admin qui fixe une limite pour tous.

Chaque job enregistré indique quand il est supprimé : jamais, à une date, ou après quelques jours sans utilisation.

| Choix | Ce qu'il fait |
|---|---|
| **Jamais** | Le garde jusqu'à ce que quelqu'un le supprime. Pas proposé tant que `STORED_JOB_UNUSED_DAYS` est défini |
| **À une date** | Le supprime à cette date |
| **Inutilisé depuis N jours** | Le supprime dès qu'aucun job n'a été lancé depuis lui pendant ce nombre de jours |

Un admin peut définir [`STORED_JOB_UNUSED_DAYS`](../../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) (**Paramètres > Système > Général**, onglet **Conservation**). Cette limite supprime alors tout job enregistré inutilisé pendant ce nombre de jours, les jours propres d'un job enregistré ne peuvent être que moins nombreux, la boîte de dialogue Enregistrer part de cette valeur, et un job supprimé à une date l'est aussi dès qu'il reste inutilisé aussi longtemps. Les jours comptent depuis la dernière utilisation ou, pour un job enregistré jamais utilisé, depuis son enregistrement. Sa valeur par défaut, 0, ne supprime jamais un job parce qu'il est inutilisé.

La [tâche système](../system-tasks.html) **Purger les jobs enregistrés** les supprime, chaque jour à 04:00 par défaut (dans `LOG_TZ`), à la première échéance entre leur date et leurs jours.
