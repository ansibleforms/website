---
layout: default
title: "Traçage"
nav_order: 12
translated_from: 23f51c3889f160e768d4a396ac55525fe8eb3eb4
---

# Traçage
{: .no_toc }

Suivre chaque job dans Jaeger, Grafana Tempo ou un autre outil OpenTelemetry
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Ce que montre une trace

Depuis la 7.13.0, AnsibleForms peut envoyer une trace [OpenTelemetry](https://opentelemetry.io) de chaque job lancé à un ou plusieurs collecteurs. Elle montre où est passé le temps d'un job :

| Partie | Ce que c'est |
|---|---|
| La requête | La requête API qui a lancé le job. La trace d'un job planifié commence par le job |
| `approval` | Le temps pendant lequel le job a attendu une approbation |
| `wait for runner` | Le temps jusqu'à ce qu'un runner le prenne |
| `run` | L'exécution elle-même, avec les tâches du playbook à l'intérieur |
| `paused` | Le temps pendant lequel un job était en pause |

Les étapes d'un formulaire multistep et les nœuds d'un workflow sont dans leur job parent. Un job sur AWX, Jenkins, Semaphore ou Rundeck montre une seule exécution, file d'attente de ce système comprise.

La trace est envoyée quelques secondes après la fin du job, ou 10 minutes après pour un job abandonné. La page du job montre son id de trace, tout comme l'API (`trace_id`) et les [lignes de journal JSON](logs.html) de son lancement (`traceId`).

---

## Ajouter un collecteur

Ajoutez les collecteurs sous **Paramètres > Connexions > Traçage**. Un changement s'applique sur chaque nœud sans redémarrage, et la trace d'un job va à tous sous le même id :

| Champ | Signification |
|---|---|
| URL du collecteur | Son adresse OTLP/HTTP, en général le port `4318`, par exemple `http://tempo:4318`. `/v1/traces` y est ajouté |
| Nom du service | Le nom sous lequel ses traces sont listées, `ansibleforms` si vide |
| Jobs tracés (%) | La part des jobs dont il reçoit la trace, de 1 à 100 |
| Identifiant | Un identifiant de type [Collecteur de traces](../credentials/types.html), seulement pour un collecteur qui demande un jeton |

**Tester la connexion** lui envoie une trace de test. Un collecteur qui ne répond pas ne retarde jamais un job : cette trace est perdue, et le journal le dit.

---

## Le jeton

Le jeton de l'identifiant est envoyé dans l'en-tête `Authorization`, sous la forme qui découle de l'identifiant :

| Identifiant | Ce qui est envoyé |
|---|---|
| Un jeton | `Authorization: Bearer <token>` |
| Un utilisateur et un jeton | `Authorization: Basic ...` |
| Un jeton avec son propre schéma, comme `Api-Token <token>` | `Authorization: Api-Token <token>` |
| Un **En-tête du jeton** et un jeton | Le jeton seul, dans cet en-tête |

---

## Un collecteur dans l'environnement

[`OTEL_EXPORTER_OTLP_ENDPOINT`](../customization/features.html#env_OTEL_EXPORTER_OTLP_ENDPOINT) définit plutôt un collecteur dans l'environnement, et les autres variables `OTEL_*` ne concernent que celui-ci :

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4318
OTEL_SERVICE_NAME=ansibleforms-prod
```

Définissez-les sur chaque nœud contrôleur, sur le worker et sur un runner en mode base de données. Elles s'appliquent au redémarrage, et le collecteur apparaît sous **Paramètres > Connexions > Traçage**, en lecture seule.

---

## Sous forme de code

Le [config seed](../seed/) déclare les collecteurs dans sa section `tracing`, et un [dépôt git](../repositories/config-as-code.html) avec `use_for_tracing` dans une liste `controller_tracing:` avec les mêmes champs :

```yaml
credentials:
  items:
    - name: tempo-token
      credential_type: tracing
      password: ${TEMPO_TOKEN}

tracing:
  items:
    - name: tempo
      url: https://tempo.example.com:4318
      credential: tempo-token
      service_name: ansibleforms-prod
      sample_percent: 100
```

---

## Ce qui est envoyé

Une trace contient l'id, le formulaire, le type, le statut et le runner du job, sa planification et s'il a tourné en mode check, la méthode, la route et le statut de la requête qui l'a lancé, ainsi que les noms de ses tâches. Elle ne contient jamais l'utilisateur, les valeurs des champs, les identifiants, les hôtes ni la sortie : dans le nom d'une tâche, les hôtes et les valeurs du job de 3 caractères ou plus sont remplacés par `***`. Un nom entier devient `***` quand il a 500 caractères ou plus, ou quand le job a plus de 5 000 valeurs et hôtes à masquer.

Un long playbook ne montre que ses premières tâches : les 1 000 premiers événements, ses plays, ses tâches et ses échecs confondus.

Une requête de lancement avec un en-tête `traceparent` fait entrer le job dans la trace de l'appelant : un pipeline qui lance un formulaire le montre dans sa propre trace.
