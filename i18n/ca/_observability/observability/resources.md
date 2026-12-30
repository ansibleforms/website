---
layout: default
title: "Recursos"
nav_order: 7
translated_from: 9c6d9a72b982f205e70143c3009dfb767ccd4318
---

# Recursos
{: .no_toc }

La CPU, la memòria, les peticions i l'espai al disc que fa servir el servidor
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Des de la 7.14.0 els recursos són quatre pàgines, cadascuna amb l'ús d'ara i un historial de 90 dies. A la 7.13 eren una sola pàgina, només amb els últims 10 minuts. El [període, el gràfic i la taula](./#the-period) funcionen igual a totes.

---

## Còmput

La CPU del servidor, mesurada cada 5 segons. L'historial la conserva per hores:

| Targeta | Què mostra |
|---|---|
| **CPU ara** | Quina part dels seus nuclis fa servir ara el servidor, i la part del mateix AnsibleForms. El seu tooltip té el fil principal, la càrrega i des de quan s'executa AnsibleForms |
| **CPU mitjana** | La mitjana del període |
| **CPU màxima** | El minut més carregat del període |
| **Temps > 90 %** | Quant de temps ha estat així de carregada la CPU |

El fil principal respon totes les peticions: quan és a prop del 100%, AnsibleForms va lent per molts nuclis lliures que hi hagi.

Al gràfic, la part blava d'una barra és la mitjana i la part grisa arriba fins al màxim. La taula té una fila per a cada hora, o per a cada node quan n'hi ha diversos.

---

## Memòria

La memòria del servidor, mesurada i conservada com la CPU. La memòria cau de fitxers del sistema no compta com a usada:

| Targeta | Què mostra |
|---|---|
| **Memòria ara** | La memòria en ús, del total. El seu tooltip té la part d'AnsibleForms, el seu heap de JavaScript i l'intercanvi |
| **Memòria mitjana** | La mitjana del període |
| **Memòria màxima** | El minut del període amb més memòria en ús |
| **Part d'AnsibleForms** | La part de la memòria del servidor que ocupa AnsibleForms |

El heap té un límit propi, i AnsibleForms s'atura quan és ple. El gràfic i la taula són els de **Còmput**.

---

## Xarxa

Les peticions HTTP que el servidor rep i fa. La base de dades, LDAP i el correu per SMTP no són HTTP, així que no compten:

| Targeta | Què mostra |
|---|---|
| **Peticions entrants** | Les peticions que rep AnsibleForms, per exemple d'un navegador o d'un script, i quantes per minut ara |
| **Peticions sortints** | Les que fa AnsibleForms, per exemple a un runner, a un magatzem de secrets o a un canal de notificació |
| **Peticions fallides** | Les entrants que el servidor ha respost amb un error propi (500 o més), i les sortints rebutjades (400 o més) o sense resposta |
| **Resposta mitjana** | Quant ha trigat el servidor a respondre una petició entrant, i la més lenta |

La taula té una fila per a cada hora i camí, o host per a una petició sortint, amb les seves peticions, les fallides i el temps mitjà. Els ids d'un camí es mostren com a `:id`, i la consulta d'una adreça no es conserva mai. La taula conté les últimes 5000 files del període.

---

## Emmagatzematge

El disc de la carpeta de dades, el que conté [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), i la mida de cada carpeta persistent:

| Targeta | Què mostra |
|---|---|
| **Espai total al disc** | La mida del disc |
| **Espai usat** | El que hi ha en ús, sigui per què sigui |
| **Espai lliure** | El que queda |
| **Totes les carpetes** | El que ocupen juntes les carpetes persistents |

El gràfic mostra com de ple era el disc cada dia, i un clic en un dia mostra les targetes i les carpetes d'aquell dia. Cada targeta es compara amb l'últim dia mesurat abans.

La taula té una fila per a cada carpeta, amb la seva mida, la seva part del disc, els seus fitxers i quan n'ha canviat un per última vegada. Les carpetes es tornen a mesurar quan obres la pàgina, cada 5 minuts com a màxim, i amb **Actualitza**.

---

## Què es mesura

En un contenidor amb un límit propi de CPU o de memòria, l'ús es mesura respecte d'aquest límit, i sense límit respecte de tota la màquina. La CPU, la memòria i el disc es marquen com a **Alt** a partir del 85% i **Molt alt** a partir del 95%.

Amb diversos nodes controladors, el que es diu d'ara és sobre el node que respon. L'historial de **Còmput**, **Memòria** i **Xarxa** té tots els nodes.
