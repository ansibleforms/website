---
layout: default
title: "Rellançament i auditoria"
parent: "Assistent de xat"
nav_order: 4
translated_from: fb24fe9417e868ce469a94f6e1fdf322c340b4b7
---

# Rellançament i auditoria
{: .no_toc }

Rellançar des del xat, la traça d'auditoria i les limitacions
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Rellançament

Una petició com ara "Torna a executar la tasca 1234" (l'usuari ha d'escriure l'ID de la tasca, tret que aquesta tasca l'hagi llançada el mateix xat), per a una tasca d'un formulari que hi participa, previsualitza un rellançament amb les mateixes regles que `relaunch_job` del servidor MCP, inclosa la regla de contrasenyes de la [validació del llançament](../launch-validation), i mostra un resum **Rellança**; el botó el llança una vegada. "Torna a executar la tasca 1234 amb el servidor web02" només canvia aquest camp.

---

## Auditoria

Cada llançament des del xat es registra com a **chat.launch** amb l'usuari, la tasca, el formulari, el proveïdor, el hash del payload del resum que es va aprovar i, en un rellançament, la tasca que torna a executar. Els canvis a la configuració del xat es registren com qualsevol altre canvi de configuració.

---

## Limitacions

L'assistent de xat encara no fa tot el que fa un navegador:

- Les contrasenyes i les pujades de fitxers no s'emplenen: un formulari que en necessita es llança des del navegador.
- **Els formularis d'assistent** només hi participen des de la 7.4.1. Un pas opcional per al qual l'usuari no dona cap resposta s'omet, i l'assistent de xat ho diu.
- Les respostes arriben d'una sola peça; encara no s'admet el streaming.
- El model pot entendre malament una petició. La targeta de resum mostra exactament què s'enviarà; revisa-la abans de fer clic a **Llança**.
