---
layout: default
title: "Resolució de problemes"
parent: "Builder d'AnsibleForms"
nav_order: 6
translated_from: 9d17a2672db9f0bc5f2d01b436c45924c206af56
---

# Resolució de problemes
{: .no_toc }

Què volen dir els missatges del builder, i què has de comprovar
{: .fs-6 .fw-300 }

---

Per a administradors amb un builder que no arrenca, no s'uneix o no puja les imatges.

El log del builder diu per què no pot arrencar o unir-se; els errors d'una compilació són al log de la seva tasca.

| Què veus | Què cal comprovar |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Executa'l amb les dues opcions de seguretat, o defineix `BUILDKIT_HOST`. Amb Podman sense root, afegeix `--user 0 --privileged` |
| `violates PodSecurity`, no arrenca cap pod | El seu espai de noms no és al nivell **privileged**: etiqueta'l, o defineix `builder.buildkitHost` |
| Una trucada rebutjada amb 401 | El seu `RTE_NAME` o `RTE_TOKEN` no és el nom del builder i el token de la seva credencial, o el token d'unió s'ha esgotat, ha caducat o s'ha revocat |
| Una trucada rebutjada amb 409 | Un runner, no un builder, té el seu nom: defineix un altre `RTE_NAME` |
| `waiting for an admin to approve it` | Aprova'l a **Configuració > Connexions > Builders** |
| **Compila** diu `No builder is online` | Inicia un builder, aprova'l i activa'l a **Configuració > Connexions > Builders** |
| `cannot build linux/arm64`, o `linux/amd64` | L'amfitrió no té QEMU per a l'altra arquitectura: vegeu [amd64 i arm64](architectures.html) |
| Una compilació espera amb `Waiting for a free slot` | El builder executa totes les compilacions que pot: augmenta **Màxim de compilacions simultànies** a la seva pestanya **Configuració**, o afegeix un builder |
| Una pujada diu `unauthorized` | L'usuari, la contrasenya o el token de la credencial del registre: **Prova la connexió** al registre els comprova |
| Una pujada diu `x509: certificate signed by unknown authority` | El registre té un certificat autosignat: desactiva'n la **Comprovació TLS** |
| `server gave HTTP response to HTTPS client` | El registre respon per http pla: a un registre només s'hi arriba per https |
| **Compila** diu `The registry '<name>' is disabled` | El registre està desactivat: activa'l a **Connexions > Registres** |
| `the signing key does not open with its password` | La contrasenya de la credencial de la clau de signatura no és la de la clau; la imatge es puja, sense signar |
