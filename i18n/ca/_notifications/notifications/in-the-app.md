---
layout: default
title: A l'aplicació
nav_order: 5
translated_from: e50642331c035c5c0fdeccbd61a1e728ad0c54d9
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

Les notificacions d'escriptori apareixen a l'ordinador, fora del navegador, perquè sàpigues com van els teus jobs mentre treballes en una altra cosa. Les actives per a aquest navegador a **Perfil > Preferències**, a la pestanya **Notificacions** (des de la 7.3.0).

### Què en genera una

- **Acaba un job que has llançat**: el formulari, com ha anat i quant ha trigat.
- **Un job espera la teva aprovació**: el formulari, el número del job i qui l'ha llançat.

Un clic a la primera obre aquell job; un clic a la segona obre els jobs pendents d'aprovació.

### Abans de començar

- El teu rol t'ha de permetre veure jobs (`showJobs`).
- El navegador demana permís la primera vegada; permet-ho.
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
