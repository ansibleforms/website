---
layout: default
title: "Récupérer les modifications"
parent: "Dépôts git"
nav_order: 3
translated_from: 469902fad0e3bc2ac8813228079223ea338db544
---

# Récupérer les modifications
{: .no_toc }

Pulls planifiés, manuels et via l'API, et modifications locales
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Récupérer les modifications

Un pull d'un dépôt se fait selon sa planification, au démarrage, depuis la page ou via l'API ; il n'existe pas d'endpoint webhook. Depuis la 7.9.0, un dépôt désactivé n'est pullé par aucun d'eux (voir [Désactiver un dépôt](adding.html#turning-a-repository-off)).

| Déclencheur | Comment |
|---|---|
| Planification | **Activer le pull planifié** et une **Planification du pull**, par exemple `0 * * * *` pour toutes les heures |
| Démarrage | **Pull au démarrage de l'application** clone le dépôt, ou fait un pull s'il est déjà cloné |
| Page des paramètres | **Pull** dans le menu de la ligne, ou **Tout puller** au-dessus de la liste (à côté, depuis la 7.7.0, **Tout pousser** pousse chaque dépôt ayant des modifications pas encore poussées) |
| Concepteur | **Charger (dépôt)**, le bouton Recharger de Formulaires, Catégories et Constantes, qui fait un pull des dépôts de formulaires et recharge le concepteur ; prendre le verrou du concepteur fait aussi d'abord un pull de tous les dépôts de formulaires |
| API | `POST /api/v2/repository/<name>/pull` (`showSettings` ou `showConnectionsSettings`) ou `POST /api/v2/forms-repos/pull/<name>` (voir ci-dessous) |

Depuis la 7.11.0, un dépôt dont le dernier pull a échoué compte dans la [cloche](../notifications/in-the-app.html#the-bell) de l'en-tête jusqu'à ce qu'un pull réussisse.

### Pull depuis un pipeline ou un webhook

AnsibleForms n'a pas de récepteur de webhook dédié, mais un job de CI ou un webhook de serveur git peut appeler l'endpoint de pull.

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/repository/forms/pull
```

Créez le jeton comme décrit dans [Jetons d'API](../profile/api-token.html), pour un utilisateur dont le rôle a `showSettings` ou `showConnectionsSettings`. `/api/v2/forms-repos/pull/<name>` nécessite plutôt `showDesigner` et `allowFormDesign`, avec le concepteur activé ([`SHOW_DESIGNER`](../customization/features.html#env_SHOW_DESIGNER)). `GET /api/v2/repository/<name>` renvoie le `head`, le `pull_status` et le `pull_output`, pour qu'un pipeline puisse vérifier quel commit l'instance exécute après un pull.

### Modifications locales

Un pull n'écrase jamais un travail pas encore poussé : chaque pull vérifie d'abord l'arbre de travail, à la recherche de modifications non committées et de commits non poussés.

| Pull | Avec des modifications pas encore poussées |
|---|---|
| Selon sa planification | Ignoré, et aussi tant que quelqu'un détient le verrou du concepteur |
| **Tout puller** | Ignoré, le dépôt étant nommé dans un message ; les autres sont mis à jour |
| **Pull**, ou l'API | Refusé (`409` dans l'API), avec le message ci-dessous |

```
Repository '<name>' has changes not pushed yet: push them first (Push), or reset the repository to discard them
```

Poussez les modifications, ou abandonnez-les avec **Réinitialiser** dans le menu de la ligne, ce qui supprime l'arbre de travail et le clone de nouveau.
