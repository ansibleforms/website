---
layout: default
title: "Supervision"
nav_order: 11
translated_from: eb4051fff9881653c2faae1c2c889e57a29a4add
---

# Supervision
{: .no_toc }

Les sondes de santé pour un répartiteur de charge ou Kubernetes, et les métriques Prometheus
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Sondes de santé

Deux endpoints indiquent à un répartiteur de charge, à un healthcheck de conteneur ou à Kubernetes si un processus peut recevoir du trafic. Aucun ne nécessite de connexion, et aucun ne renvoie quoi que ce soit sur la configuration :

| Endpoint | Répond | À utiliser pour |
|----------|---------|------------|
| `/api/v2/live` | `200` avec `{"status":"live"}` tant que le processus tourne | Une sonde de vivacité (liveness) : redémarrer le processus quand il ne répond plus |
| `/api/v2/ready` | `200` avec `{"status":"ready"}`, ou `503` avec `{"status":"not ready","reason":"..."}` | Une sonde de disponibilité (readiness) : n'envoyer du trafic qu'aux processus prêts |

Un processus est prêt quand toutes ces conditions sont réunies :

* il n'est pas en cours d'arrêt (`stopping`)
* la base de données répond (`database unreachable`)
* le schéma existe (`schema not provisioned`) et est complet, avec chaque table, colonne et index de cette version (`schema not upgraded`) ; cette dernière vérification est mise en cache 30 secondes, si bien qu'une sonde toutes les quelques secondes reste peu coûteuse

Sous un [`BASE_URL`](../customization/server.html#env_BASE_URL), les chemins commencent par celui-ci, par exemple `/ansibleforms/api/v2/ready`. Un [runner AnsibleForms](../rte/runner/), runner Node compris, répond aux mêmes sondes sur `/live` et `/ready`, sans la vérification de complétude du schéma ; il n'est pas prêt pendant qu'il vide ses jobs à l'arrêt, si bien qu'aucun nouveau job ne lui est envoyé. Un runner sortant n'est pas non plus prêt (`not connected to the controller`) tant que son socket vers le contrôleur n'est pas ouvert. Un processus démarré avec `AF_ROLE=worker` n'a pas d'interface web : il ne répond qu'à `/api/v2/version` et `/health` pour le healthcheck de son conteneur. Voir [Mise à l'échelle](scaling.html) pour les rôles.

---

## Métriques Prometheus

Mettez [`METRICS_TOKEN`](../customization/features.html#env_METRICS_TOKEN) à une longue chaîne aléatoire pour servir des métriques Prometheus. Un processus qui sert l'application web répond sur `/api/v2/metrics`, un [runner Node](../rte/run.html) sur `/metrics` ; le runner AnsibleForms ne sert aucune métrique :

```yaml
scrape_configs:
  - job_name: ansibleforms
    metrics_path: /api/v2/metrics
    authorization:
      type: Bearer
      credentials: <METRICS_TOKEN>
    static_configs:
      - targets: ['forms01.example.com:8000']
```

Sans `METRICS_TOKEN`, les endpoints répondent `404`, comme s'ils n'existaient pas, et une requête sans le bon en-tête `Authorization: Bearer <token>` reçoit `401`. Chaque processus rapporte ses propres chiffres, collectez donc chacun d'eux :

| Métrique | Ce qu'elle mesure |
|--------|------------------|
| `af_process_*`, `af_nodejs_*` | Le processus : CPU, mémoire, latence de la boucle d'événements, ramasse-miettes |
| `af_http_requests_total{route,method,status}` | Les requêtes servies |
| `af_http_request_duration_seconds{route}` | Leur durée |
| `af_jobs{status}` | Les jobs en cours (`running`) ou en attente d'approbation (`approve`) en ce moment |
| `af_jobs_ended_24h{status}` | Les jobs terminés au cours des dernières 24 heures, par statut |
| `af_nodes{role,alive}` | Les processus enregistrés dans la base de données, par rôle, vivants ou non |
| `af_login_failures_total`, `af_login_lockouts_total` | Les connexions échouées et les verrouillages de compte |
| `af_rte_running_jobs`, `af_rte_max_jobs` | Sur un runner Node : les playbooks qu'il exécute en ce moment, et combien il peut en exécuter à la fois |
| `af_rte_socket_connected` | Sur un runner Node dans un mode socket : `1` tant que son socket est ouvert, `0` sinon |

Les chiffres des jobs et des nœuds sont lus dans la base de données à chaque collecte. Quand la base de données ne répond pas, ils sont omis, et la collecte réussit quand même avec les autres métriques.
