---
layout: default
title: "Ressources"
nav_order: 7
translated_from: 9c6d9a72b982f205e70143c3009dfb767ccd4318
---

# Ressources
{: .no_toc }

Le processeur, la mémoire, les requêtes et l'espace disque que le serveur utilise
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Depuis la 7.14.0, les ressources sont quatre pages, chacune avec l'utilisation actuelle et un historique de 90 jours. En 7.13, elles étaient une seule page, avec seulement les 10 dernières minutes. La [période, le graphique et le tableau](./#the-period) fonctionnent de la même façon sur toutes.

---

## Calcul

Le processeur du serveur, mesuré toutes les 5 secondes. L'historique le conserve par heure :

| Carte | Ce qu'elle montre |
|---|---|
| **CPU actuel** | La part de ses cœurs que le serveur utilise en ce moment, et celle d'AnsibleForms lui-même. Son infobulle donne le thread principal, la charge et depuis quand AnsibleForms tourne |
| **CPU moyen** | La moyenne de la période |
| **CPU maximum** | La minute la plus chargée de la période |
| **Temps > 90 %** | Pendant combien de temps le processeur a été aussi chargé |

Le thread principal répond à chaque requête : quand il approche de 100 %, AnsibleForms est lent, quel que soit le nombre de cœurs libres.

Dans le graphique, la partie bleue d'une barre est la moyenne et la partie grise monte jusqu'au maximum. Le tableau a une ligne par heure, ou par nœud quand il y en a plusieurs.

---

## Mémoire

La mémoire du serveur, mesurée et conservée comme le processeur. Le cache de fichiers du système ne compte pas comme utilisé :

| Carte | Ce qu'elle montre |
|---|---|
| **Mémoire actuelle** | La mémoire utilisée, sur le total. Son infobulle donne la part d'AnsibleForms, son tas JavaScript et le swap |
| **Mémoire moyenne** | La moyenne de la période |
| **Mémoire maximum** | La minute de la période où la mémoire a été la plus utilisée |
| **Part d'AnsibleForms** | La part de la mémoire du serveur que prend AnsibleForms |

Le tas a sa propre limite, et AnsibleForms s'arrête quand il est plein. Le graphique et le tableau sont ceux de **Calcul**.

---

## Réseau

Les requêtes HTTP que le serveur reçoit et envoie. La base de données, LDAP et le mail par SMTP ne sont pas du HTTP, ils ne comptent donc pas :

| Carte | Ce qu'elle montre |
|---|---|
| **Requêtes entrantes** | Les requêtes qu'AnsibleForms reçoit, par exemple d'un navigateur ou d'un script, et combien par minute en ce moment |
| **Requêtes sortantes** | Celles qu'AnsibleForms envoie, par exemple à un runner, un coffre de secrets ou un canal de notification |
| **Requêtes en échec** | Les entrantes auxquelles le serveur a répondu par une erreur de son fait (500 et plus), et les sortantes refusées (400 et plus) ou sans réponse |
| **Réponse moyenne** | Le temps qu'a pris le serveur pour répondre à une requête entrante, et la plus lente |

Le tableau a une ligne par heure et par chemin, ou par hôte pour une requête sortante, avec ses requêtes, celles en échec et la durée moyenne. Les identifiants dans un chemin s'affichent comme `:id`, et la query d'une adresse n'est jamais conservée. Le tableau contient les 5000 dernières lignes de la période.

---

## Stockage

Le disque du dossier de données, celui qui contient [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), et la taille de chaque dossier persistant :

| Carte | Ce qu'elle montre |
|---|---|
| **Espace disque total** | La taille du disque |
| **Espace utilisé** | Ce qui y est utilisé, par quoi que ce soit |
| **Espace libre** | Ce qui reste |
| **Tous les dossiers** | Ce que prennent ensemble les dossiers persistants |

Le graphique montre le remplissage du disque chaque jour, et un clic sur un jour affiche les cartes et les dossiers de ce jour. Chaque carte est comparée au dernier jour mesuré avant.

Le tableau a une ligne par dossier, avec sa taille, sa part du disque, ses fichiers et la date de la dernière modification de l'un d'eux. Les dossiers sont mesurés de nouveau quand vous ouvrez la page, toutes les 5 minutes au maximum, et avec **Actualiser**.

---

## Ce qui est mesuré

Dans un conteneur qui a sa propre limite de processeur ou de mémoire, l'utilisation est mesurée par rapport à cette limite, et sans limite par rapport à la machine entière. Le processeur, la mémoire et le disque portent la mention **Élevé** à partir de 85 % et **Très élevé** à partir de 95 %.

Avec plusieurs nœuds contrôleurs, ce qui est dit du moment présent concerne le nœud qui répond. L'historique de **Calcul**, **Mémoire** et **Réseau** contient tous les nœuds.
