---
layout: default
title: "Résumé"
nav_order: 2
translated_from: ea2b80f0d8caded6fb55c3ad712aa66a3fbde961
---

# Résumé
{: .no_toc }

Ce qui tourne en ce moment, comment s'est passée la journée et ce qui demande votre attention
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Ce qui demande votre attention

Ces lignes s'affichent en haut de la page, seulement quand il y a quelque chose à regarder. Un clic sur l'une d'elles ouvre sa page :

| Ligne | S'affiche quand |
|---|---|
| **Jobs terminés aujourd'hui qui requièrent une attention** | Un job du jour s'est terminé avec un avertissement |
| **Runners en attente d'approbation** | Un runner ou un builder a demandé à rejoindre |
| **Non connectés** | Un runner ou un builder activé n'est pas connecté |
| **Dépôt dont le pull a échoué** | Le dernier pull d'un dépôt a échoué |
| **Dépôt dont le push a échoué** | Le dernier push d'un dépôt a échoué |
| **Disque presque plein** | Le disque du dossier de données est plein à 85 % ou plus |
| **Vérifications avec avertissement** | Une vérification de la page [Statut](status.html) est orange ; une rouge a sa propre ligne |

---

## Les jobs du jour

Chaque groupe ci-dessous a une carte avec son nombre, et un clic sur la carte ouvre son tableau :

* **Jobs prévus aujourd'hui**
* **Jobs en cours**
* **Jobs en pause**
* **Jobs à approuver**
* **Jobs réussis aujourd'hui**
* **Jobs échoués aujourd'hui**

La journée commence à minuit dans le fuseau horaire de votre navigateur. La page montre les jobs que vous pouvez voir sous **Jobs**, et ceux qui sont planifiés seulement si vous pouvez voir les planifications. Elle s'actualise toutes les 30 secondes, et aussitôt qu'un job, un runner ou un dépôt change. Les vérifications de la page **Statut** interrogent d'autres systèmes et s'exécutent donc moins souvent : à l'ouverture de la page, toutes les 5 minutes ensuite, et avec **Actualiser**.
