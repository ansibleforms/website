---
layout: default
title: "Installation et adhésion"
parent: "Builder AnsibleForms"
nav_order: 1
translated_from: 191ae315b00f9db3a2974023d2f024902171a685
---

# Installation et adhésion
{: .no_toc }

Trois façons d'installer un builder, et trois façons de l'admettre
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : mettez un builder sur un hôte, et connectez-le au contrôleur.

---

## L'installer

Un builder appelle le contrôleur et les registres vers lesquels il pousse ; rien n'a besoin de l'atteindre. Installez-le de l'une de trois façons :

| Comment | Où c'est décrit |
|---|---|
| L'installateur | [Un builder](../../installation/installer.html#a-builder) : `--role builder`, sur Docker, Podman, Kubernetes ou directement sur le serveur, avec BuildKit comme service root |
| Le chart Helm | [Un builder sur Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes) : le mode builder du chart, `builder.enabled` |
| À la main | [Docker](docker.html#docker), [Docker Compose](docker.html#docker-compose) ou [Podman](docker.html#podman) |

L'installateur et le chart donnent au builder un jeton à lui et le laissent demander à rejoindre l'instance, ou rejoindre avec un jeton d'adhésion : voir [Rejoindre le contrôleur](#joining-the-controller).

---

## Rejoindre le contrôleur

Le contrôleur admet un builder de l'une de trois façons, comme il le fait pour un [runner](../../runners/list.html#asking-to-join).

| Façon | Comment |
|---|---|
| Ajouté d'abord | Ouvrez **Paramètres > Connexions > Builders** et cliquez sur **Ajouter un builder** : donnez-lui un nom et un identifiant AnsibleForms (**Ajouter un identifiant** sous la liste en crée un, avec un jeton d'au moins 16 caractères). Démarrez le builder avec ce nom comme `RTE_NAME` et le jeton de l'identifiant comme `RTE_TOKEN` : il se connecte aussitôt |
| Approuvé par un admin | Démarré avec un nom et un jeton à lui, le builder demande à rejoindre l'instance et attend. Un admin l'approuve dans l'avis au-dessus de la liste sous **Builders**, après avoir vérifié que l'empreinte affichée est celle qu'a imprimée l'installateur |
| Avec un jeton d'adhésion | Un [jeton d'adhésion](../../runners/list.html#join-tokens), créé avec `POST /api/v2/runner/jointoken` (`maxUses: 1` pour un seul builder), passé comme `RTE_JOIN_TOKEN` : il approuve le builder la première fois. Ensuite, celui-ci se connecte avec son propre `RTE_TOKEN` |

Depuis la 7.12.0, les builders en attente d'approbation comptent aussi dans la [cloche](../../notifications/in-the-app.html#the-bell) de l'en-tête, pour les utilisateurs qui peuvent les voir. Ajouter, approuver et retirer un builder demande un admin.

Une fois approuvé, le builder se connecte avec son propre `RTE_TOKEN`, que le contrôleur garde dans son identifiant : gardez ce jeton avec le builder.
