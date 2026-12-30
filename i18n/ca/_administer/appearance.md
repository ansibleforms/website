---
layout: default
title: "Aparença"
nav_order: 2
redirect_from:
  - /appearance/defaults.html
  - /appearance/name.html
  - /appearance/logo.html
  - /appearance/icon.html
  - /appearance/links.html
  - /appearance/labels.html
  - /appearance/environment.html
permalink: /appearance.html
translated_from: 3fcf2a4084f5ac1b4f8cefcccd8b07225ca84afa
---

# Aparença
{: .no_toc }

Els valors predeterminats, el nom, el logotip, la icona del navegador, els enllaços de la capçalera i les etiquetes al costat del logotip
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: dona a la instància el teu propi aspecte, a **Configuració > Aparença**, amb l'opció de rol `showSettings`. L'opció de rol `showAppearanceSettings` tota sola també obre aquestes pàgines, anuncis inclosos, sense la resta de la configuració.

Les pàgines d'aquest grup són **Valors predeterminats**, **Marca**, **Enllaços**, **Etiquetes** i **Anuncis**; els anuncis tenen una pàgina pròpia, [Anuncis](announcements.html). Des de la 7.12.0 **Marca** conté el nom, el logotip i la icona en tres pestanyes, **Nom**, **Logotip** i **Icona**; abans, cadascun era una pàgina pròpia. Un valor predeterminat, un nom, un enllaç o una etiqueta que es desa es mostra a l'instant a tots els navegadors oberts.

Aquesta configuració també es pot desar al [config seed](seed/) o en un repositori, com a [Configuració com a codi](repositories/config-as-code.html). Un camp que el seed declara és només de lectura a la seva pàgina.

---

## Valors predeterminats

**Valors predeterminats** defineix com es veu l'aplicació per a un usuari que no ha fet cap tria pròpia a les seves [preferències](profile/preferences.html); la tria del mateix usuari sempre té prioritat:

| Camp | Opcions | Sense tria |
|---|---|---|
| **Tema predeterminat** | Segueix el navegador, Clar, Fosc o Color, amb un de 12 colors per a Color | Segueix el navegador (Clar fins a la 7.2) |
| **Idioma predeterminat** | Els idiomes de l'aplicació, desat a [`DEFAULT_LANGUAGE`](customization/server.html#env_DEFAULT_LANGUAGE) | Anglès |
| **Vista de formularis predeterminada** | Mosaics o Llista, per a la pàgina de formularis | Mosaics |
| **Amplada predeterminada del menú** | De 16 a 32 rem, per als menús de l'esquerra | 21 rem |
| **Zona horària predeterminada** | UTC, la del navegador de cada usuari o qualsevol zona pel seu nom | UTC |
| **Format de data predeterminat** | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` o `DD.MM.YYYY`, mostrat amb la data d'avui | `YYYY-MM-DD` |

L'idioma és una variable d'entorn i s'aplica sense reiniciar. Amb [`ALLOW_ENV_EDIT`](customization/configuration.html#env_ALLOW_ENV_EDIT) a `0`, la pàgina el mostra només de lectura.

L'amplada del menú és la dels menús de l'esquerra dels usuaris que no n'han fixat cap, arrossegant-ne la vora o a les seves [preferències](profile/preferences.html).

Des de la 7.11.0 la pàgina és a les pestanyes de les preferències del perfil: primer **Tema**, i després les altres en ordre alfabètic del seu títol en l'idioma de l'usuari, en català **Data i hora** (zona horària i format de data, amb una previsualització de l'hora actual), **Disposició** (vista de formularis i amplada del menú) i **Idioma**. El seu quadre de cerca llista les coincidències sota el nom de cada pestanya.

### Seguir el navegador

Des de la 7.3.0 **Segueix el navegador** mostra a cada usuari el tema clar o fosc que demana el seu navegador, i canvia amb ell.

És el valor predeterminat quan no s'ha triat cap tema predeterminat, així que una instal·lació nova segueix el navegador. En passar el punter per un dels colors de **Color**, l'aplicació es previsualitza en aquell color; el tema que tenies torna quan el punter en surt, i no es desa res fins que no prems **Desa**.

---

## Nom

**Marca > Nom** conté el **Nom de l'aplicació**, que es mostra a la pestanya del navegador i a la pàgina d'inici de sessió. Si és buit, la pestanya del navegador mostra `AnsibleForms` i la pàgina d'inici de sessió no mostra cap nom.

---

## Logotip

**Marca > Logotip** substitueix el logotip d'AnsibleForms de la capçalera per la teva pròpia imatge, que es mostra en tots els temes:

| Regla | Valor |
|---|---|
| Tipus | PNG, JPEG, WEBP, GIF i SVG |
| Mida màxima | 900 KB |
| Mida a la capçalera | Com a màxim 200 × 33 px, mantenint-ne les proporcions |

Tria un fitxer, mira'n la previsualització a **Logotip nou** i després fes clic a **Puja**. **Logotip actual** mostra el logotip en ús i la mida amb què el mostra la capçalera. **Elimina el logotip personalitzat** recupera el logotip predeterminat, que segueix el tema.

---

## Icona

**Marca > Icona** substitueix la icona d'AnsibleForms a la pestanya del navegador i a les adreces d'interès:

| Regla | Valor |
|---|---|
| Tipus | PNG, ICO, SVG, WEBP, GIF i JPEG |
| Mida màxima | 256 KB |
| Millor resultat | Una imatge quadrada d'almenys 64 × 64 px, o un SVG |

Tria un fitxer, mira'n la previsualització a **Icona nova** i després fes clic a **Puja**; **Elimina la icona personalitzada** recupera la icona predeterminada.

---

## Enllaços

**Enllaços** defineix els enllaços de la capçalera, per a tots els usuaris que han iniciat sessió, en dues pestanyes.

**Integrats** té l'interruptor **Dissenyador**, desat a [`SHOW_DESIGNER`](customization/features.html#env_SHOW_DESIGNER) i aplicat sense reiniciar. Si es desactiva, el dissenyador desapareix per a tothom: el seu enllaç, la seva pàgina i la seva API.

Des de la 7.14.0 també té l'interruptor **Observabilitat**, desat a [`SHOW_OBSERVABILITY`](customization/features.html#env_SHOW_OBSERVABILITY), activat per defecte i aplicat també sense reiniciar. Si es desactiva:

- Les [pàgines d'observabilitat](observability/) desapareixen per a tothom, també per als admins, i les seves adreces no es troben.
- El [registre d'auditoria](observability/audit-log.html) i el [registre del servidor](production/logs.html) es mantenen per a qui els pot llegir, i l'enllaç de la capçalera s'anomena **Registres**.
- No s'afegeix res a l'historial que conserven aquestes pàgines. El que s'havia conservat abans s'elimina al cap de 90 dies.
- L'API continua responent a qui té l'opció de rol.

**Personalitzats** conté els teus propis enllaços, com ara una wiki, un runbook o un portal de suport. **Afegeix enllaç** afegeix una fila amb aquests camps:

| Camp | Significat |
|---|---|
| **Icona** | La icona davant de l'etiqueta, triada d'una llista |
| **Etiqueta** | El text de l'enllaç, de 30 caràcters com a màxim |
| **Adreça** | Un lloc web (`https://…`) o una pàgina de l'aplicació (`/forms/all`) |
| **Pestanya nova** | Obre l'enllaç en una pestanya nova del navegador |

Els botons d'una fila la mouen: **→** posa l'enllaç dins de l'enllaç de dalt, que llavors s'obre com a menú a la capçalera, **←** el torna a treure a la capçalera, i les fletxes amunt i avall el mouen (un menú, amb els enllaços que conté). Un menú no necessita cap adreça pròpia.

La capçalera conté com a màxim 5 dels teus enllaços després dels integrats, i com a màxim 10 dins de cada menú.

---

## Etiquetes

Les etiquetes al costat del logotip indiquen quina instància és aquesta, com ara PRODUCTION o EU.

### La llista d'etiquetes

Des de la 7.3.0 **Configuració > Aparença > Etiquetes** conté diverses etiquetes al costat del logotip de la capçalera, com ara PRODUCTION i EU:

| Columna | Significat |
|---|---|
| **Activat** | Si l'etiqueta es mostra al costat del logotip i a la pàgina d'inici de sessió |
| **Etiqueta** | El seu text, mostrat com la píndola de color que mostra la capçalera |

Les files segueixen l'ordre de la capçalera. Un clic en una fila, o **Edita** al menú de la fila, obre la pàgina de l'etiqueta; el menú de la fila també té **Activa** o **Desactiva**, segons correspongui, **Puja** i **Baixa** per canviar l'ordre, i **Suprimeix**.

La capçalera i la pàgina d'inici de sessió mostren les etiquetes activades en el seu ordre. Passades tres, un **+N** gris agrupa les altres al seu tooltip, i un telèfon mostra la primera etiqueta i el **+N**. Una etiqueta desada es mostra a l'instant a tots els navegadors oberts.

### Afegir una etiqueta

**Afegeix una etiqueta** obre un diàleg amb els dos camps de l'etiqueta, tots dos obligatoris:

| Camp | Significat |
|---|---|
| **Etiqueta** | El text de l'etiqueta, com ara PRODUCTION, de 40 caràcters com a màxim |
| **Color** | Blau, verd, ambre, taronja, vermell o gris, com a mostres rodones; vermell al principi |

Una previsualització mostra la capçalera amb totes les etiquetes activades i la nova a mesura que s'escriu. Una etiqueta nova està activada i va després de les altres. La seva pàgina té una pestanya, **Detalls**, amb els mateixos camps, el seu **Ordre** entre les etiquetes (el més baix primer), l'interruptor **Activat** i la previsualització, tots escrits per **Desa**.

### L'etiqueta d'entorn de la 7.2

Fins a la 7.2, **Configuració > Aparença > Entorn** definia una sola etiqueta al costat del logotip.

Amb una sola etiqueta, PRODUCTION EU i PRODUCTION US es llegeixen totes dues com a PRODUCTION quan hi ha diverses instàncies obertes alhora. Des de la 7.3.0 l'actualització converteix aquesta etiqueta en la primera de la llista, amb el seu text, el seu color i si es mostrava, i fins a la 7.13 l'antiga adreça d'**Entorn** obre la llista.

### Etiquetes al config seed

Des de la 7.3.0 el [config seed](seed/) declara etiquetes a la seva secció `labels`, cadascuna amb el seu text i, opcionalment, el seu color:

```yaml
labels:
  items:
    - name: PRODUCTION
      color: red
    - name: EU
      color: blue
      enabled: true
      position: 2
```

`color` és un de `blue`, `green`, `amber`, `orange`, `red` o `grey`, i `position` les ordena, la més baixa primer. Una etiqueta declarada al seed és només de lectura a la seva pàgina, com qualsevol [objecte gestionat](seed/managed-objects.html).
