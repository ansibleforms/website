---
layout: default
title: "Preferències"
parent: "El teu perfil"
nav_order: 2
translated_from: 89502d773e4c3c8559cc71c6f8f4f4a1199408ec
---

# Preferències
{: .no_toc }

Idioma, tema, dates i amplada del menú
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Les preferències

La vista Preferències canvia com veus AnsibleForms. Cada opció es desa al navegador on la tries, de manera que un altre navegador o un altre ordinador comença amb els valors per defecte.

| Opció | Valors | També es defineix des de |
|---|---|---|
| Idioma | Català, Deutsch, English, Español, Français, Italiano, Nederlands, Polski, Português, 日本語 (japonès), 简体中文 (xinès simplificat) | la bandera de la capçalera |
| Tema | Segueix el navegador, Clar, Fosc, o Color (una capçalera del color que triïs) | la icona del sol de la capçalera |
| Vista dels formularis | Mosaic o Llista | el botó de la pàgina Formularis |
| Amplada del menú | De 16 a 32 rem | arrossegant la vora d'un menú |
| Zona horària | UTC, la zona d'aquest navegador, o qualsevol zona pel nom | només aquí |
| Format de data | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` o `DD.MM.YYYY` | només aquí |

A partir de la 7.11.0, la vista està en pestanyes, cadascuna amb la seva pròpia adreça (`/profile/preferences/<tab>`): primer **Tema**, i després les altres en ordre alfabètic del seu títol en el teu idioma, en català **Data i hora** (zona horària i format de data), **Disposició** (vista dels formularis i amplada del menú, a `/profile/preferences/appearance`) i **Idioma**. El quadre de cerca que hi ha a sobre mostra les opcions que coincideixen sota el nom de la seva pestanya. Una opció és un esborrany fins que fas **Desa**, i si surts de la vista amb un canvi sense desar, primer t'ho pregunta.

**Segueix el navegador** canvia a clar o fosc segons el navegador, i canvia quan ell canvia. És el tema per defecte a partir de la 7.3.0, tret que el teu administrador en triï un altre. En passar el ratolí per sobre d'un color del tema **Color**, aquí o al menú de temes de la capçalera, es previsualitza l'aplicació amb aquell color, i el tema anterior torna quan el punter surt de la paleta; no canvia res fins que fas clic.

---

## Els menús de l'esquerra

A partir de la 7.11.0, els menús de l'esquerra del Dissenyador, de Configuració, de Tasques i del teu perfil, i la llista de categories de la pàgina de formularis, es poden redimensionar i amagar.

Arrossega la vora dreta d'un menú de l'esquerra per fer-lo d'entre 16 i 32 rem d'ample, 21 rem si l'administrador no ha definit un altre valor per defecte: tots els menús de l'esquerra prenen la nova amplada. Un doble clic a la vora torna a l'amplada per defecte.

El botó del menú, tres línies abans del logotip a la capçalera, amaga el menú de l'esquerra i el torna a mostrar. En passar-hi el ratolí, les línies es tornen una fletxa que apunta cap on el clic porta el menú: a l'esquerra mentre es veu, a la dreta mentre està amagat. El botó només surt a les pàgines amb menú a l'esquerra, i a partir de l'amplada d'una tauleta, ja que en un mòbil el menú queda damunt la pàgina.

L'amplada, i si el menú està amagat, es desen en aquest navegador com les altres preferències.

---

## Notificacions d'escriptori

Des de la 7.12.0 les notificacions d'escriptori tenen la seva pròpia vista, **Perfil > Notificacions**, descrita a [Notificacions](notifications.html); abans eren una pestanya aquí.

---

## Zona horària

Les dates i les hores de tot AnsibleForms es mostren a la zona horària que seleccionis. Això inclou les hores d'inici i de finalització de les tasques, el registre d'auditoria, la pàgina d'estat, les còpies de seguretat, les tasques desades i la caducitat d'un token d'API. Un cop desada, la nova zona horària s'aplica a totes les pàgines a l'instant, sense recarregar. Una hora mostra al darrere el nom curt de la seva zona, com ara `2026-10-12 09:00:00 CEST`.

Fins que en triïs una, s'aplica la zona horària que el teu administrador ha definit per a tothom (**Configuració > Aparença > Valors predeterminats**, vegeu [Aparença](../appearance.html)), **UTC** si no s'ha canviat. **Aquest navegador** segueix la zona horària del teu ordinador, i la llista conté totes les zones pel nom, com ara `Europe/Madrid`. La targeta mostra l'hora actual a la zona i el format seleccionats.

---

## Format de data

El format de data defineix com es llegeix la part de data de cada data, i cada opció es mostra amb la data d'avui: `YYYY-MM-DD` (2026-10-12), `DD/MM/YYYY`, `MM/DD/YYYY` o `DD.MM.YYYY`. Fins que en triïs un, s'aplica el format de data per defecte del teu administrador, `YYYY-MM-DD` si no s'ha canviat. Com les altres opcions, es desa en aquest navegador.

---

## Què conserva les hores del servidor

Dues excepcions conserven les hores pròpies del servidor:

- **El registre del servidor i la sortida de les tasques** són text que conté les hores que hi va escriure el servidor.
- **Les hores que introdueixes tu**, com ara quan s'ha d'executar una tasca planificada, i les programacions cron, funcionen com abans.
