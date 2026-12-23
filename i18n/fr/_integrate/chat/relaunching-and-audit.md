---
layout: default
title: "Relance et audit"
parent: "Assistant de chat"
nav_order: 4
translated_from: fb24fe9417e868ce469a94f6e1fdf322c340b4b7
---

# Relance et audit
{: .no_toc }

La relance depuis le chat, le journal d'audit et les limitations
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Relance

Une demande comme « Relance le job 1234 » (l'utilisateur doit taper l'ID du job, sauf si le chat a lancé ce job lui-même), pour un job d'un formulaire qui participe, prépare un aperçu de relance selon les mêmes règles que le `relaunch_job` du serveur MCP, y compris la règle des mots de passe de la [validation au lancement](../launch-validation), et affiche un résumé **Relancer** ; le bouton la lance une fois. « Relance le job 1234 avec le serveur web02 » ne change que ce champ.

---

## Audit

Chaque lancement depuis le chat est enregistré comme **chat.launch** avec l'utilisateur, le job, le formulaire, le fournisseur, le hash du contenu du résumé qui a été approuvé et, pour une relance, le job qu'elle exécute à nouveau. Les changements des paramètres du chat sont enregistrés comme tout autre changement de paramètres.

---

## Limitations

L'assistant de chat ne fait pas encore tout ce que fait un navigateur :

- Les mots de passe et les téléversements de fichiers ne sont pas remplis : un formulaire qui en a besoin se lance depuis le navigateur.
- **Les formulaires assistant** ne participent que depuis la 7.4.1. Une étape facultative pour laquelle l'utilisateur ne donne pas de réponse est passée, et l'assistant le dit.
- Les réponses arrivent d'un seul bloc ; le streaming n'est pas encore pris en charge.
- Le modèle peut mal comprendre une demande. La carte de résumé montre exactement ce qui sera envoyé ; relisez-la avant de cliquer sur **Lancer**.
