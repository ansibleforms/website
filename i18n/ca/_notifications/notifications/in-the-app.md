---
layout: default
title: A l'aplicació
nav_order: 5
translated_from: 460abec2df77506e99752d3f166aab2216ec6bdd
---

# A l'aplicació
{: .no_toc }

La campana de la capçalera i les notificacions del teu escriptori
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La campana

La campana de la capçalera aplega el que t'espera, perquè vegis d'un cop d'ull si alguna cosa et necessita. Des de la 7.11.0 mostra un comptador vermell de tot el que espera, i un clic obre un menú que només llista els tipus de coses que esperen, cadascun amb el seu comptador taronja. Un clic en una fila obre la pàgina on te n'ocupes.

Les files, en l'ordre en què les mostra el menú:

- **Feines en pausa**: jobs en pausa que esperen continuar. Obre **Tasques > En pausa**.
- **Feines pendents d'aprovació**: jobs que esperen una aprovació que pots donar. Obre **Tasques > Esperant aprovació**.
- **Runners pendents d'aprovació**: [runners](../runners/list.html#approving-a-runner) que han demanat unir-se. Obre **Connexions > Runners**.
- **Builders pendents d'aprovació**: [builders](../rte/builder.html#joining-the-controller) que han demanat unir-se. Obre **Connexions > Builders**.
- **Repositoris amb un pull fallit**: [repositoris](../repositories/adding.html#the-repositories-page) l'últim pull dels quals ha fallat. Obre **Connexions > Repositoris**.
- **Repositoris amb un push fallit**: repositoris l'últim push dels quals ha fallat. Obre **Connexions > Repositoris**.

Un admin compta els jobs de tots els usuaris, igual que un rol amb `showAllJobLogs` o `manageAllJobs`; qualsevol altre compta els seus. Un job multipas compta un cop, no cadascun dels seus passos. Les files de jobs es mostren als usuaris que veuen la pàgina Tasques; les de runners, builders i repositoris, als rols amb `showSettings` o `showConnectionsSettings`. L'etiqueta segueix el seu comptador, **Feina en pausa** per a un i **Feines en pausa** per a més.

Una fila surt del menú tota sola quan se n'atén la causa: el job represo o avortat, el runner aprovat, el pull següent correcte. Els comptadors s'actualitzen en directe, sense recarregar. Si no hi ha res en espera, la campana no mostra cap comptador i el seu menú diu **Res pendent**.

Fins a la 7.10, la campana només comptava els jobs i els runners pendents d'aprovació.

---

## Notificacions d'escriptori

Les notificacions d'escriptori apareixen a l'ordinador, fora del navegador, perquè sàpigues com van els teus jobs mentre treballes en una altra cosa. Des de la 7.12.0 tenen la seva pròpia vista, **Perfil > Notificacions**; abans eren la pestanya **Notificacions** de **Perfil > Preferències** (des de la 7.3.0).

Activa **Notificacions d'escriptori** per a aquest navegador i tria què en genera una. Les opcions apareixen sota l'interruptor quan està activat, i esperen **Desa**.

### Què en genera una

- **Fi de les tasques**: quan acaba una tasca, sigui com sigui. Les programades tenen la seva pròpia opció.
- **Tasques fallides**: quan una tasca falla, s’avorta o es rebutja, o acaba amb un avís.
- **Tasques pendents d’aprovació**: quan una tasca s’atura per a una aprovació.
- **Inici de les tasques programades**: quan una programació o Executa més tard llança una tasca.
- **Fi de les tasques programades**: quan acaba una tasca llançada per una programació o Executa més tard.

Cada opció és **Desactivat**, els teus, o els de tothom:

- **Les meves tasques**: els jobs que has llançat. És l'opció per defecte de **Fi de les tasques**.
- **Per aprovar per mi**: els jobs que pots aprovar, l'opció per defecte per a les aprovacions.
- **Les meves programacions**: els jobs que has programat amb Executa més tard.
- **Tasques de tothom**, **Totes les programacions** i **De tothom**: els de qualsevol usuari, programacions recurrents incloses.

Un job que encaixa en diverses opcions avisa només una vegada. Un clic en una notificació obre aquell job; un clic en una aprovació obre els jobs pendents d'aprovació.

### Abans de començar

- El teu rol t'ha de permetre veure jobs (`showJobs`).
- Les opcions **Tasques de tothom** i semblants necessiten un rol que vegi tots els jobs (`showAllJobLogs` o `manageAllJobs`).
- El navegador demana permís la primera vegada; permet-ho.
- Les opcions es desen en aquest navegador; una tria anterior a la 7.12.0 es conserva.
- Si el navegador bloqueja el lloc, l'interruptor es queda desactivat i explica com permetre-ho.
- El lloc ha d'estar en `https`: amb `http` sense xifrar no es poden mostrar notificacions.

### Aprova i Rebutja a la notificació

- Chrome i Edge mostren els botons **Aprova** i **Rebutja** en una notificació d'aprovació.
- Firefox i Safari mostren la notificació sense ells.
- Un lloc amb un certificat autosignat tampoc no mostra botons.

### Quan arriben

- Només mentre hi ha una pestanya d'AnsibleForms oberta, encara que sigui en segon pla.
- Un sol cop, per moltes pestanyes que hi hagi obertes.
- No per als passos d'un job multipas, només per al job mateix.
- No per al job que estàs mirant.
- Una notificació d'aprovació es tanca sola quan el job ja no espera el teu vot (des de la 7.12.0).
