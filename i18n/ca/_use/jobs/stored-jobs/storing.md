---
layout: default
title: "Desar i carregar"
parent: "Tasques desades"
nav_order: 1
translated_from: 049750d9dab6cd6030f2bb7b0fb8c74a5d5522b0
---

# Desar i carregar
{: .no_toc }

Desar els valors d'un formulari, i tornar-lo a omplir amb ells
{: .fs-6 .fw-300 }

---

Per a tothom el rol del qual té `allowStoredJobs`: desar els valors d'un formulari, i carregar-los.

Les tasques desades guarden els valors d'un formulari perquè els puguis tornar a carregar, en lloc d'omplir els mateixos camps cada vegada.

Per desar, omple el formulari, obre el desplegable que hi ha al costat d'**Envia** i tria **Desa**. Al panell que s'obre, amb el títol **Desa** i el nom del formulari, introdueix un **Nom**, una **Descripció** opcional i quan s'elimina a **Eliminat** (vegeu [Quan s'elimina](removal.html)), i fes clic a **Desa**. Els camps de contrasenya i de constant no es desen mai. El diàleg d'un subformulari, com ara la fila d'una llista, té els seus propis **Carrega des de les desades** i **Desa a les desades**, i guarda els valors inacabats sense validar-los.

Per carregar, selecciona **Carrega des de les desades** a la part superior del formulari. El panell mostra les teves tasques desades per a aquest formulari, amb les seves dates de creació i de caducitat; selecciona'n una per omplir el formulari amb els seus valors. No s'executa res fins que l'envies.

Des de la 7.5.0 una tasca desada es pot compartir. Continua sent teva: els altres la poden carregar, i només tu, o un usuari amb `showSettings`, la podeu canviar o suprimir. Totes dues parts necessiten una opció de rol:

| Opció de rol | Què permet |
|---|---|
| `allowStoredJobsShare` | Activar **Comparteix amb altres usuaris** en desar, o a la pàgina de la tasca desada |
| `allowStoredJobsViewAll` | Veure les compartides d'altres usuaris a **Carrega des de les desades**, cadascuna amb el nom del seu propietari |

Per defecte només les tenen els admins. Els altres només veuen una tasca desada d'un formulari que poden obrir, sense els seus valors de contrasenya, i un formulari amb `allowStoredJobSharing: false` desactiva la compartició de les seves tasques desades.

Les tasques desades es guarden a la base de dades d'AnsibleForms (taula `stored_jobs`), amb el nom del formulari, el teu usuari com a `<type>/<username>` (per exemple `local/admin`) i els valors en JSON. Un nom ha de ser únic per usuari i formulari; desar-ne un segon amb el mateix nom falla amb "A saved form with this name already exists."
