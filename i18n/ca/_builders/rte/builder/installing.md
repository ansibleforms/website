---
layout: default
title: "Instal·lar-lo i unir-lo"
parent: "Builder d'AnsibleForms"
nav_order: 1
translated_from: 191ae315b00f9db3a2974023d2f024902171a685
---

# Instal·lar-lo i unir-lo
{: .no_toc }

Tres maneres d'instal·lar un builder, i tres maneres d'admetre'l
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: posa un builder en un amfitrió i connecta'l al controlador.

---

## Instal·lar-lo

Un builder truca al controlador i als registres on puja; res no ha d'arribar-hi. Instal·la'l d'una d'aquestes tres maneres:

| Com | On es descriu |
|---|---|
| L'instal·lador | [Un builder](../../installation/installer.html#a-builder): `--role builder`, a Docker, Podman, Kubernetes o directament al servidor, amb BuildKit com a servei root |
| El chart de Helm | [Un builder a Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes): el mode builder del chart, `builder.enabled` |
| A mà | [Docker](docker.html#docker), [Docker Compose](docker.html#docker-compose) o [Podman](docker.html#podman) |

L'instal·lador i el chart donen al builder un token propi i el deixen demanar unir-se, o unir-se amb un token d'unió: vegeu [Unir-se al controlador](#joining-the-controller).

---

## Unir-se al controlador

El controlador admet un builder d'una d'aquestes tres maneres, com fa amb un [runner](../../runners/list.html#asking-to-join).

| Manera | Com |
|---|---|
| Afegit primer | Obre **Configuració > Connexions > Builders** i fes clic a **Afegeix un builder**: dona-li un nom i una credencial AnsibleForms (**Afegeix una credencial** sota la llista en crea una, amb un token d'almenys 16 caràcters). Inicia el builder amb aquest nom com a `RTE_NAME` i el token de la credencial com a `RTE_TOKEN`: es connecta a l'instant |
| Aprovat per un admin | Iniciat amb un nom i un token propis, el builder demana unir-se i espera. Un admin l'aprova a l'avís de sobre la llista a **Builders**, després de comprovar que l'empremta que s'hi mostra és la que va imprimir l'instal·lador |
| Amb un token d'unió | Un [token d'unió](../../runners/list.html#join-tokens), creat amb `POST /api/v2/runner/jointoken` (`maxUses: 1` per a un sol builder), donat com a `RTE_JOIN_TOKEN`: aprova el builder la primera vegada. Després inicia sessió amb el seu propi `RTE_TOKEN` |

Des de la 7.12.0 els builders pendents d'aprovació també compten a la [campana](../../notifications/in-the-app.html#the-bell) de la capçalera, per als usuaris que els poden veure. Per afegir, aprovar i eliminar un builder cal un admin.

Un cop aprovat, el builder inicia sessió amb el seu propi `RTE_TOKEN`, que el controlador guarda a la seva credencial: conserva aquest token amb el builder.
