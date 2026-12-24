---
layout: default
title: "Requêtes jq"
parent: "Expressions"
nav_order: 7
translated_from: d10fb959ea0428b98544ec1074ecbaf377bb2e19
---

# Requêtes jq
{: .no_toc }

Remodeler des données avec jq, y compris avec les fonctions intégrées
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Exécuter une requête JSON (jq) sur un objet

Remodelez un objet, par exemple la valeur d'un autre champ, avec une expression jq :

```javascript
fn.fnJq($(settings),'.mapping | keys')

// output : a full json object taken from another field called "settings", converted by jq

// fn.fnJq(object, jq)
// - object, for example read from rest or yaml file
// - jq-expression : a jq-expression (https://jqplay.org)
// - wrap the result in fn.fnSort to order it
```

Depuis la 7.3.0, un filtre jq s'exécute au maximum [`JQ_TIMEOUT_SECONDS`](../customization/security.html#env_JQ_TIMEOUT_SECONDS) (30 par défaut) avant d'être arrêté, et sa sortie est plafonnée à 64 Mo. Cela s'applique à `fn.fnJq` et à l'expression jq des fonctions REST, fichier, identifiant et requête de base de données.

Un filtre doit donner une seule valeur : `.[].name` en donne plusieurs, qui reviennent en un seul texte. Mettez-les dans un tableau, `[.[].name]`.

Depuis la 7.13.0, l'image exécute jq 1.8.2, qui change quelques fonctions :

- **Nouveau** : `trim`, `ltrim` et `rtrim` retirent les espaces autour d'un texte, `trimstr("x")` retire un texte aux deux extrémités, et `toboolean` transforme `"true"` ou `"false"` en booléen.
- **Plus strict** : `tonumber` refuse un texte avec des espaces autour du nombre : écrivez donc `trim | tonumber`. `ltrimstr` et `rtrimstr` échouent sur une valeur qui n'est pas un texte.

---

## Fonctions jq intégrées

Les fonctions REST, de fichier, d'identifiant, de requête de base de données et SSH acceptent une requête JSON (jq), pour remodeler des objets et des tableaux.
En manipulant des données, vous aurez peut-être besoin de convertir des octets en Ko, Mo ou Go, ou d'arrondir des nombres.
Pour cela, AnsibleForms inclut quelques fonctions jq personnalisées :

- **fn2KB** : octets en Ko
- **fn2MB** : octets en Mo
- **fn2GB** : octets en Go
- **fnRound0** : arrondi à 0 décimale
- **fnRound1** : arrondi à 1 décimale
- **fnRound2** : arrondi à 2 décimales
- **fnRound** : arrondi à 2 décimales

```javascript
fn.fnRestBasic('get','https://youruri','','CREDS',
  '[.records[] | {"Available Capacity":.storage_capacity.available | fn2GB | fnRound }]')
// note you need to pipe into the functions
```

Vous pouvez aussi ajouter vos propres fonctions jq, voir [Vos propres fonctions](remote.html#your-own-functions). La propriété de champ `jq` ne remodèle que le résultat d'une `query` : sur un champ avec une `expression`, passez plutôt le jq à la fonction.
