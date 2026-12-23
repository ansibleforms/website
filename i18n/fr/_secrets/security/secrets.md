---
layout: default
title: "Clés de chiffrement"
nav_order: 4
has_children: true
has_toc: false
translated_from: 46e0b6ec365155cbfb80583e0e825c6fc50ba93f
---

# Clés de chiffrement
{: .no_toc }

Les deux secrets maîtres, ce qu'ils protègent, et comment les changer
{: .fs-6 .fw-300 }

---

Pour les administrateurs : les clés dont AnsibleForms lui-même a besoin. Les secrets avec lesquels il se connecte à d'autres systèmes sont des [identifiants](../credentials.html), et la page [Secrets depuis l'environnement](../secrets-from-the-environment.html) dit comment un secret leur parvient.

---

## Les deux secrets maîtres

Deux secrets protègent tout le reste, et chacun a son propre rôle :

| Secret | Ce qu'il protège | S'il n'est pas défini | S'il change |
|---|---|---|---|
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | Les mots de passe et jetons stockés dans la base de données | Une clé par défaut est utilisée, publique dans le code source | Les secrets stockés sont [rechiffrés](secrets/changing.html), si vous donnez aussi l'ancienne clé |
| [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) | Les sessions et les jetons d'API | Une clé aléatoire est générée à chaque démarrage, si bien que chaque redémarrage déconnecte tout le monde | Toutes les sessions et tous les jetons d'API prennent fin |

Définissez les deux avant que l'instance contienne de vraies données :

1. Générez deux valeurs aléatoires différentes, une pour chacun.
2. Mettez-les dans l'environnement du serveur, jamais dans un fichier que vous committez.
3. Gardez une copie des deux dans votre gestionnaire de secrets : AnsibleForms ne les affiche jamais, et les omet de ses sauvegardes.

Tant que l'un d'eux manque, chaque démarrage journalise un avertissement `[SECURITY]`, et le contrôle **Secrets** de la [Supervision](../production/monitoring.html) est orange.

---

## Dans cette section

Chaque sujet a sa propre page :

| Page | Contenu |
|---|---|
| [Le secret de chiffrement](secrets/encryption-secret.html) | Ce qu'il chiffre, comment en créer un bon, et quels serveurs en ont besoin |
| [Changer la clé](secrets/changing.html) | La définir pour la première fois, ou la remplacer, sans perdre un secret stocké |
| [Sauvegardes et clé perdue](secrets/backups-and-loss.html) | Restaurer sur un autre hôte, ou repartir sans l'ancienne clé |
| [Dépannage](secrets/troubleshooting.html) | Les messages au démarrage, et que faire |
| [La clé de signature](../sessions-and-tokens/signing-key.html) | `ACCESS_TOKEN_SECRET`, dans la section Sessions et jetons |
