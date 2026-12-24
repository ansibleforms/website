---
layout: default
title: "Ressources"
nav_order: 4
translated_from: e789236997fd4e8fbc98a4a5aac6cef7e023ff63
---

# Ressources
{: .no_toc }

Le processeur, la mémoire et le disque que le serveur utilise
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Les cartes

Le serveur se mesure toutes les 5 secondes, et la page suit :

| Carte | Ce qu'elle montre |
|---|---|
| **Processeur** | La part de ses cœurs que le serveur utilise, maintenant et sur les 10 dernières minutes |
| **Mémoire** | La mémoire utilisée, maintenant et sur les 10 dernières minutes ; le cache de fichiers du système ne compte pas |
| **Disque** | Le remplissage du disque du dossier de données, celui qui contient [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), et ce qui reste libre |

Une carte porte la mention **Élevé** à partir de 85 %, et **Très élevé** à partir de 95 %.

---

## Ce qui est mesuré

Dans un conteneur qui a sa propre limite de processeur ou de mémoire, l'utilisation est mesurée par rapport à cette limite, et sans limite par rapport à la machine entière. Avec plusieurs nœuds contrôleurs, la page montre le nœud qui répond.
