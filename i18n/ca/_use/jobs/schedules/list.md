---
layout: default
title: "La pàgina de programacions"
parent: "Programacions"
nav_order: 2
translated_from: d70617aa49be61ec3f27e6c22414ae83d41da6dd
---

# La pàgina de programacions
{: .no_toc }

Totes les programacions en una llista, i la pàgina de cadascuna
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a usuaris amb `allowScheduledJobs`: trobar, canviar, executar i desactivar les programacions.

---

## La llista de programacions

**Tasques > Programats** mostra totes les programacions i necessita `allowScheduledJobs`; una fila obre la pàgina pròpia de la programació.

| Columna | Mostra |
|---|---|
| **Activat** | Si la programació s'executa segons la seva pròpia temporització |
| **Nom** i **Formulari** | La programació, i el formulari que executa |
| **Programació** | La seva temporització en llenguatge planer, com ara *At 02:00 AM*; passa-hi el ratolí per sobre per veure el cron o la regla mateixa |
| **Darrera execució** | Quan es va executar per última vegada |
| **Propera execució** | Quan s'executarà la propera vegada, un guió quan no té cap execució per davant |
| **Estat** | El seu últim llançament: si ha iniciat una tasca, o **Iniciant…** mentre n'inicia una |

La columna **Programació** mostra una programació d'una sola vegada com a **Execució única**. Una rrule que el llenguatge planer no pot descriure es mostra tal com és. El menú de cada fila ofereix:

| Acció | Què fa |
|---|---|
| **Edita** | Obre la pàgina de la programació |
| **Executa ara** | Executa la programació ara, sense esperar la seva temporització |
| **Activa** o **Desactiva** | Activa o desactiva la programació, segons correspongui, tal com mostra la seva columna **Activat** |
| **Suprimeix** | Elimina la programació; deixa d'executar-se immediatament |

**Nova programació** en crea una des de zero, en tres passos: **Detalls** (el seu **Nom**, **Descripció** i **Formulari**), **Programació** (la seva temporització i el seu final) i **Extra vars**. **Extra vars** és YAML sense cap formulari que l'ompli, així que afegeix-hi tu mateix els valors que necessita el playbook, com a diccionari (parelles clau: valor).

---

## La pàgina d'una programació

La pàgina d'una programació conté els passos del seu diàleg com a pestanyes, amb **Executa ara**, **Suprimeix** i **Desa** a dalt a la dreta.

| Pestanya | Què conté |
|---|---|
| **Detalls** | **Nom**, **Descripció**, **Formulari**, després **Últim llançament**, **Tasca iniciada**, **Darrera execució**, **Propera execució** i **Activat** |
| **Programació** | Com es temporitza (vegeu [Temporitzar una programació](timing.html#timing-a-schedule)) i com acaba (vegeu [El final d'una programació](timing.html#the-end-of-a-schedule)) |
| **Extra vars** | El YAML que rep la tasca; per a una programació guardada a git, també els prompts del seu fitxer |
| **Execucions** | Les tasques que ha iniciat, la més recent primer; una fila obre la tasca |

**Últim llançament** diu com ha anat el seu últim llançament, com a estat: un de fallit diu per què quan s'hi passa el ratolí per sobre. **Tasca iniciada** enllaça a la tasca que ha iniciat, perquè la puguis obrir i veure com ha acabat. La pestanya **Execucions** mostra les tasques que pots veure, amb l'usuari amb què s'han executat, el seu inici, final, durada i estat; el seu nombre és al títol de la pestanya.

L'interruptor **Activat** posa en pausa una programació sense suprimir-la, i es desa amb **Desa**, com tots els camps de la pàgina. Una programació desactivada es queda a la llista amb la seva configuració, però no s'executa sola: una de recurrent se salta les seves execucions, i una d'única espera passat el seu moment fins que es torna a activar. **Executa ara** encara l'executa a demanda. Una programació nova està activada.
