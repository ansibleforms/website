---
layout: default
title: "Notificacions"
parent: "El teu perfil"
nav_order: 3
translated_from: 0c0a78f481f285877b81ca554bc2f7f54db22cd4
---

# Notificacions
{: .no_toc }

Notificacions d'escriptori sobre les teves tasques, i quines tasques en generen una
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a tothom que segueix tasques: assabenta-te'n a l'escriptori mentre treballes en una altra finestra.

Des de la 7.12.0 és una vista pròpia, **Perfil > Notificacions**. Abans era una pestanya de **Perfil > Preferències** (des de la 7.3.0). Només es mostra si el teu rol et deixa veure tasques (`showJobs`).

---

## Activar-les

Activa **Notificacions d'escriptori**, tria què en genera una, i després **Desa**. Les opcions apareixen sota l'interruptor quan està activat.

- El navegador demana permís la primera vegada; permet-ho.
- Les opcions es desen en aquest navegador, així que torna-les a definir en un altre. Una tria anterior a la 7.12.0 es conserva.
- Si el navegador bloqueja el lloc, l'interruptor es queda desactivat i ho diu: permet les notificacions als ajustos del navegador per al lloc, i torna'l a activar.
- El lloc ha d'estar en `https`: amb `http` sense xifrar no es poden mostrar notificacions.

---

## Què en genera una

Cada esdeveniment té la seva pròpia opció, i és **Desactivat**, per a les teves tasques, o per a les de tothom:

| Esdeveniment | Quan | Opcions | Al principi |
|---|---|---|---|
| **Fi de les tasques** | Una tasca que no ha llançat cap programació ni **Executa més tard** acaba, hagi acabat com hagi acabat | **Les meves tasques**, **Tasques de tothom** | **Les meves tasques** |
| **Tasques fallides** | Una tasca, també una de programada, falla, s'avorta, es rebutja o s'abandona, o acaba amb un avís | **Les meves tasques**, **Tasques de tothom** | **Desactivat** |
| **Inici de les tasques programades** | Una programació o **Executa més tard** llança una tasca | **Les meves programacions**, **Totes les programacions** | **Desactivat** |
| **Fi de les tasques programades** | Acaba una tasca que ha llançat una programació o **Executa més tard** | **Les meves programacions**, **Totes les programacions** | **Desactivat** |
| **Tasques pendents d’aprovació** | Una tasca s'atura per a una aprovació | **Per aprovar per mi**, **De tothom** | **Per aprovar per mi** |

- **Les meves programacions** són les tasques que has planificat amb **Executa més tard**. Les programacions recurrents no són de ningú, així que només **Totes les programacions** les inclou.
- **Per aprovar per mi** són les tasques que pots aprovar.
- Les opcions **De tothom** només es mostren si el teu rol veu totes les tasques (`showAllJobLogs` o `manageAllJobs`).

Una tasca que encaixa en diverses opcions avisa només una vegada.

---

## Quan arriben

Les genera l'aplicació mateixa, així que ha d'estar oberta:

- Només mentre hi ha una pestanya d'AnsibleForms oberta, encara que sigui en segon pla.
- Un sol cop, per moltes pestanyes que hi hagi obertes.
- No per als passos d'una tasca multipas, només per a la tasca mateixa.
- No per a la tasca que estàs mirant, ni per a l'aprovació d'una tasca que has llançat tu mateix.

Un clic en una notificació n'obre la tasca; un clic en una aprovació obre les tasques pendents d'aprovació.

---

## Aprova i Rebutja a la notificació

A Chrome i Edge la notificació d'una aprovació té **Aprova** i **Rebutja**, que voten a l'instant, sense comentari.

- Firefox i Safari mostren la notificació sense ells.
- Un lloc amb un certificat autosignat tampoc no mostra botons.
- Des de la 7.12.0 es tanca sola quan la tasca ja no espera el teu vot.

Les altres maneres de respondre són a [Respondre una aprovació](approvals/answering.html#where-you-can-answer).
