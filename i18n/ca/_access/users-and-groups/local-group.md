---
layout: default
title: "Grups locals"
parent: "Usuaris i grups"
nav_order: 2
translated_from: f0cae634a85840cbd926079e5c82ecf181a87d8c
---

# Grups locals
{: .no_toc }

Afegir un grup, els seus usuaris i els seus rols
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: dona els mateixos rols a diversos usuaris locals alhora.

---

## Afegir un grup

Des de la 7.8.0, **Afegeix un grup** obre l'assistent **Nou grup** en tres passos: **Detalls** (el nom i la descripció), **Usuaris** (els usuaris locals que es posen al grup) i **Rols** (els rols que se li donen, perquè els seus usuaris els tinguin). Només el nom és obligatori. **Desa**, a l'últim pas, crea el grup, després hi afegeix els usuaris i li dona els rols: el que falla s'anomena en un missatge, i el grup es queda.

---

## La pàgina d'un grup

La pàgina d'un grup, `/settings/groups/<id>`, té aquestes pestanyes:

| Pestanya | Què mostra |
|---|---|
| **Detalls** | El nom i la descripció |
| **Usuaris** | Els usuaris del grup; **Afegeix un usuari** n'afegeix un, el menú d'una fila o les caselles en treuen un |
| **Rols** | Els rols que nomenen el grup; **Afegeix un rol** n'hi dona un, **Treu del rol** l'hi treu |
| **Formularis** | Els formularis que obren aquests rols |

Un grup amb usuaris no es pot suprimir: primer treu-ne els usuaris. El grup `admins` no es pot suprimir ni reanomenar mai.
