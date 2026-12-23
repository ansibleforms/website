---
layout: default
title: "Fer pull dels canvis"
parent: "Repositoris Git"
nav_order: 3
translated_from: 469902fad0e3bc2ac8813228079223ea338db544
---

# Fer pull dels canvis
{: .no_toc }

Pulls programats, manuals i per API, i els canvis locals
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Fer pull dels canvis

Es fa pull d'un repositori segons la seva programació, en arrencar, des de la pàgina o a través de l'API; no hi ha cap punt final de webhook. Des de la 7.9.0 un repositori desactivat no se'n fa pull per cap d'ells (vegeu [Desactivar un repositori](adding.html#turning-a-repository-off)).

| Disparador | Com |
|---|---|
| Programació | **Activa el pull programat** i una **Programació del pull**, per exemple `0 * * * *` per a cada hora |
| Arrencada | **Fes pull en iniciar l'aplicació** clona el repositori, o en fa pull quan ja està clonat |
| Pàgina de configuració | **Pull** al menú de la fila, o **Pull de tots** a sobre de la llista (al costat, des de la 7.7.0, **Push de tots** fa push de cada repositori amb canvis encara sense enviar) |
| Dissenyador | **Carrega (repositori)**, el botó Torna a carregar de Formularis, Categories i Constants, que fa pull dels repositoris de formularis i recarrega el dissenyador; obtenir el bloqueig del dissenyador també fa primer pull de tots els repositoris de formularis |
| API | `POST /api/v2/repository/<name>/pull` (`showSettings` o `showConnectionsSettings`) o `POST /api/v2/forms-repos/pull/<name>` (vegeu més avall) |

Des de la 7.11.0 un repositori l'últim pull del qual ha fallat compta a la [campana](../notifications/in-the-app.html#the-bell) de la capçalera fins que un pull funciona.

### Pull des d'un pipeline o un webhook

AnsibleForms no té cap receptor de webhooks dedicat, però una tasca de CI o un webhook del servidor git poden cridar el punt final de pull.

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/repository/forms/pull
```

Crea el token tal com es descriu a [Tokens d'API](../profile/api-token.html), per a un usuari el rol del qual tingui `showSettings` o `showConnectionsSettings`. `/api/v2/forms-repos/pull/<name>`, en canvi, necessita `showDesigner` i `allowFormDesign`, amb el dissenyador activat ([`SHOW_DESIGNER`](../customization/features.html#env_SHOW_DESIGNER)). `GET /api/v2/repository/<name>` retorna el `head`, el `pull_status` i el `pull_output`, de manera que un pipeline pot comprovar quin commit executa la instància després d'un pull.

### Canvis locals

Un pull no sobreescriu mai feina sense push: cada pull comprova primer la còpia de treball, per si hi ha canvis sense commit i commits sense push.

| Pull | Amb canvis sense push |
|---|---|
| Segons la seva programació | S'omet, i també mentre algú té el bloqueig del dissenyador |
| **Pull de tots** | S'omet, i un missatge anomena el repositori; dels altres es fa pull |
| **Pull**, o l'API | Es rebutja (`409` a l'API), amb el missatge de sota |

```
Repository '<name>' has changes not pushed yet: push them first (Push), or reset the repository to discard them
```

Fes push dels canvis, o descarta'ls amb **Restableix** al menú de la fila, que esborra la còpia de treball i la torna a clonar.
