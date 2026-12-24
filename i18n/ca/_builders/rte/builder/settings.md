---
layout: default
title: "Configuració"
parent: "Builder d'AnsibleForms"
nav_order: 5
translated_from: 48742da6fd1ff62030af7363fa4c8a296e0b99aa
---

# Configuració
{: .no_toc }

Les variables d'entorn del builder, i les compilacions en paral·lel
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: què llegeix un builder quan arrenca, i quantes compilacions executa alhora.

---

## Configuració

Cada ajust és una variable d'entorn del contenidor del builder; només `CONTROLLER_URL` i `RTE_TOKEN` són obligatòries.

| Variable | Què defineix |
|---|---|
| `CONTROLLER_URL` | L'adreça del controlador, tal com l'obre la gent |
| `RTE_NAME` | El seu nom a **Builders** (per defecte `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | El token de la seva credencial, d'almenys 16 caràcters |
| `RTE_JOIN_TOKEN` | Només per a un builder que no s'ha afegit abans a **Builders**: un token d'unió que l'aprova la primera vegada |
| `CONTROLLER_TLS_VERIFY` | `0` accepta el certificat autosignat del controlador, només dins d'una xarxa de confiança |
| `NODE_EXTRA_CA_CERTS` | Un fitxer PEM amb la CA que ha signat el certificat del controlador, quan és privada |
| `BUILDKIT_HOST` | Un altre BuildKit amb què construir; buit, el seu propi sense root |
| `BUILDKIT_SNAPSHOTTER` | Només amb Podman sense root: el snapshotter del seu buildkitd (`overlayfs`), `native` o `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | El seu spool, els fitxers de les seves compilacions i la memòria cau de BuildKit (`/home/node/work`) |
| `BUILDER_MAX_JOBS` | Quantes compilacions executa alhora (1), mentre **Màxim de compilacions simultànies** de la seva pàgina no es canviï |
| `HTTPS_PROXY`, `NO_PROXY` | El proxy pel qual truca al controlador. Els passos d'una compilació (`apt-get`, `pip`, `ansible-galaxy`) no el reben: necessiten una sortida pròpia |
| `PORT` | El seu `/live` i `/ready` (8000) |
| `LISTEN_HOST` | L'adreça on escolten `/live` i `/ready` (totes, `0.0.0.0`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (per defecte), `warning` o `error` |

---

## Compilacions en paral·lel

Per defecte un builder executa una compilació alhora; les altres esperen com a tasques en curs que s'alliberi un lloc, i fallen després de `RTE_QUEUE_MINUTES` (60 per defecte). Per compilar en paral·lel, afegeix builders, o augmenta **Màxim de compilacions simultànies** a la pestanya **Configuració** del builder (Connexions > Builders > el builder), en un amfitrió amb la CPU, la memòria i el disc que calen: cada compilació baixa les seves imatges base i instal·la les seves col·leccions i paquets, i l'altra arquitectura s'executa sota QEMU, molt més lenta. El camp mostra 1, o el `BUILDER_MAX_JOBS` propi del builder quan en defineix un; un nombre desat allà preval sobre `BUILDER_MAX_JOBS` i arriba al builder a l'instant, sense reiniciar-lo.

---

## La pàgina del builder

Un builder de **Configuració > Connexions > Builders** s'obre en una pàgina pròpia, amb **Prova la connexió**, **Suprimeix** i **Desa** a dalt:

| Pestanya | Què conté |
|---|---|
| Detalls | El seu nom, la seva descripció, la seva connexió i la seva versió, i després **Activat**: si es desactiva, no hi va cap compilació, i continua connectat |
| Configuració | **Màxim de compilacions simultànies** |
| Credencials | La credencial AnsibleForms amb el token de la qual inicia sessió |
| Compilacions | Les compilacions que ha executat, cadascuna amb la seva imatge, la referència amb què s'ha pujat i el seu estat; una fila obre la tasca de la compilació |

Una compilació va al builder en línia que té menys compilacions en curs, i es rebutja quan no n'hi ha cap en línia.
