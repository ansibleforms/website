---
layout: default
title: "La pàgina de tasques desades"
parent: "Tasques desades"
nav_order: 2
translated_from: 16e22dc0b82ec264d3b7252c3514d4fe7b552eba
---

# La pàgina de tasques desades
{: .no_toc }

Trobar, canviar, obrir i suprimir les tasques desades
{: .fs-6 .fw-300 }

---

Per a tothom el rol del qual té `allowStoredJobs`: la llista, i què ofereix cada fila.

**Tasques > Desats** llista les teves tasques desades amb el seu formulari, usuari, visibilitat (**Privada** o **Compartida**), i dates de creació i de caducitat. Un usuari amb `showSettings` veu les de tothom. El que altres han compartit amb tu no és aquí: ho trobes a **Carrega des de les desades** del seu formulari.

Des de la 7.6.0 n'hi ha prou amb `allowStoredJobs` per obrir **Tasques > Desats** i el seu botó **Nova tasca desada**, que abans també necessitaven `showSettings` o `allowScheduledJobs`. La seva llista **Formulari** ofereix els formularis que obren els teus rols; els usuaris amb `showSettings` o amb `allowScheduledJobs` hi tenen tots els formularis.

Des de la 7.7.0 la llista té una columna ordenable **Últim ús**, que separa les tasques desades en ús de les abandonades.

- **Edita** obre la pàgina pròpia de la tasca desada: els seus **Detalls** (nom, descripció, formulari, usuari, si és compartida, quan es va crear i fer servir per última vegada, i quan s'elimina), els seus **Valors**, els valors dels camps desats en YAML, que s'hi poden canviar i desar, i les seves **Execucions**.
- **Obre al formulari** obre el seu formulari amb els valors desats emplenats; no s'executa res fins que l'envies.
- **Suprimeix** l'elimina. Pots canviar i suprimir les teves pròpies tasques desades; els usuaris amb `showSettings` ho poden fer amb qualsevol.
