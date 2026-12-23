---
layout: default
title: "Builder AnsibleForms"
nav_order: 1
has_children: true
has_toc: false
translated_from: 684ff8237c7efdac3c9cbbac6a0586f60816a259
---

# Builder AnsibleForms
{: .no_toc }

Exécuter le builder qui construit les environnements d'exécution du concepteur
{: .fs-6 .fw-300 }

---

## Ce qu'il est

Le builder AnsibleForms est un petit produit à part, [ansibleforms/builder](https://github.com/ansibleforms/builder), publié avec chaque version d'AnsibleForms, au même numéro. Il s'ajoute comme un runner, sous **Paramètres > Connexions > Builders**, et appelle le contrôleur avec son nom et son jeton. Quand quelqu'un construit un environnement d'exécution, le contrôleur écrit son Dockerfile et confie la construction à un builder en ligne, avec l'accès au registre et la clé de signature scellés pour ce builder. Le builder construit son image avec BuildKit, la pousse, la signe si on le demande, et renvoie le log de la construction sous forme de job sur la page **Jobs**.

Il pousse vers le registre que nomme l'environnement d'exécution, l'un des [Connexions > Registres](../registries.html), avec l'adresse de ce registre et l'accès de son identifiant. Avec la **Vérification TLS** du registre désactivée, il pousse et signe sans vérifier le certificat du registre, pour un certificat auto-signé.

Un builder demande un contrôleur doté des environnements d'exécution, AnsibleForms 7.9.0 ou ultérieur. Il ne lit jamais la base de données du contrôleur ni ses dépôts, et n'exécute aucun playbook.

---

## Dans cette section

Chaque sujet a sa propre page :

| Page | Contenu |
|---|---|
| <span id="installing-it"></span><span id="joining-the-controller"></span>[Installation et adhésion](builder/installing.html) | Trois façons d'installer un builder, et trois façons de l'admettre |
| <span id="docker"></span><span id="docker-compose"></span><span id="podman"></span>[Docker et Podman](builder/docker.html) | Exécuter le builder avec Docker, Docker Compose ou Podman |
| <span id="kubernetes"></span>[Kubernetes](builder/kubernetes.html) | Exécuter le builder dans un cluster, avec le chart Helm |
| <span id="amd64-and-arm64"></span>[amd64 et arm64](builder/architectures.html) | Construire des images pour les deux architectures depuis un seul hôte |
| <span id="settings"></span>[Paramètres](builder/settings.html) | Les variables d'environnement du builder, et les constructions en parallèle |
| <span id="troubleshooting"></span>[Dépannage](builder/troubleshooting.html) | Ce que signifient les messages du builder, et ce qu'il faut vérifier |
