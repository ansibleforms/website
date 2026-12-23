---
layout: default
title: "Dépannage"
parent: "Builder AnsibleForms"
nav_order: 6
translated_from: 9d17a2672db9f0bc5f2d01b436c45924c206af56
---

# Dépannage
{: .no_toc }

Ce que signifient les messages du builder, et ce qu'il faut vérifier
{: .fs-6 .fw-300 }

---

Pour les administrateurs dont le builder ne démarre pas, ne rejoint pas le contrôleur ou ne pousse pas.

Le log du builder dit pourquoi il ne peut pas démarrer ou rejoindre ; les erreurs d'une construction sont dans le log de son job.

| Ce que vous voyez | Ce qu'il faut vérifier |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Exécutez-le avec les deux options de sécurité, ou réglez `BUILDKIT_HOST`. Sous Podman rootless, ajoutez `--user 0 --privileged` |
| `violates PodSecurity`, aucun pod ne démarre | Son namespace n'est pas au niveau **privileged** : étiquetez-le, ou réglez `builder.buildkitHost` |
| Un appel refusé avec 401 | Son `RTE_NAME` ou son `RTE_TOKEN` ne sont pas le nom du builder et le jeton de son identifiant, ou le jeton d'adhésion est épuisé, expiré ou révoqué |
| Un appel refusé avec 409 | Un runner, et non un builder, porte son nom : choisissez un autre `RTE_NAME` |
| `waiting for an admin to approve it` | Approuvez-le dans **Paramètres > Connexions > Builders** |
| **Construire** dit `No builder is online` | Démarrer un builder, l'approuver et l'activer sous **Paramètres > Connexions > Builders** |
| `cannot build linux/arm64`, ou `linux/amd64` | L'hôte n'a pas QEMU pour l'autre architecture : voir [amd64 et arm64](architectures.html) |
| Une construction attend avec `Waiting for a free slot` | Le builder exécute autant de constructions qu'il peut : augmentez **Nombre max. de builds simultanés** dans son onglet **Paramètres**, ou ajoutez un builder |
| Un push dit `unauthorized` | L'utilisateur, le mot de passe ou le jeton de l'identifiant du registre : **Tester la connexion** sur le registre les vérifie |
| Un push dit `x509: certificate signed by unknown authority` | Le registre a un certificat auto-signé : désactivez sa **Vérification TLS** |
| `server gave HTTP response to HTTPS client` | Le registre répond en http simple : un registre ne s'atteint qu'en https |
| **Construire** dit `The registry '<name>' is disabled` | Le registre est désactivé : activez-le sous **Connexions > Registres** |
| `the signing key does not open with its password` | Le mot de passe de l'identifiant de clé de signature n'est pas celui de la clé ; l'image est poussée, non signée |
