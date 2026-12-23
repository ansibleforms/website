---
layout: default
title: "Canviar-lo"
parent: "Claus de xifratge"
nav_order: 2
translated_from: a7cd3875c1107a49754255c8ee082f2be4f34eb9
---

# Canviar-lo
{: .no_toc }

Definir-lo per primera vegada, o substituir-lo, sense perdre cap secret desat
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: des de la 7.3.0 un `ENCRYPTION_SECRET` nou torna a xifrar tots els secrets desats a la següent arrencada. En versions anteriors, cal tornar a introduir cada secret.

---

## Com funciona

Ho fa el worker en arrencar, abans que cap altra cosa escrigui un secret:

1. Esbrina amb quina clau es van xifrar els secrets desats: la nova, l'anterior o la pública per defecte.
2. Desxifra cada secret amb aquesta clau, i el xifra amb la nova.
3. Els desa tots de cop: si alguna cosa falla, no canvia res i el servidor no arrenca.

Una instància sense `AF_ROLE` és el seu propi worker, així que n'hi ha prou amb reiniciar-la.

---

## Què cal definir

Depèn de la clau que es feia servir fins ara:

| Fins ara | Què cal definir |
|---|---|
| Cap `ENCRYPTION_SECRET`, és a dir, la clau pública per defecte | Només `ENCRYPTION_SECRET`, amb la clau nova |
| Una clau pròpia | `ENCRYPTION_SECRET` amb la clau nova, i [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) amb l'antiga, durant una arrencada |

---

## Pas a pas

Per a un sol servidor, amb la clau antiga a mà:

1. Fes una [còpia de seguretat](../../production/backups.html), i guarda la clau antiga al teu gestor de secrets: la còpia només es pot llegir amb aquesta.
2. Deixa que acabin els playbooks en pausa. El que han desat no es torna a xifrar, així que no poden continuar després d'un reinici amb la clau nova.
3. Defineix les variables com s'indica més amunt, per exemple:

   ```bash
   ENCRYPTION_SECRET=<the new key>
   ENCRYPTION_SECRET_PREVIOUS=<the old key>
   ```

4. Reinicia el servidor, i busca aquesta línia al seu registre:

   ```
   [SECURITY] Re-encrypted 14 stored secrets from ENCRYPTION_SECRET_PREVIOUS with ENCRYPTION_SECRET
   ```

5. Treu `ENCRYPTION_SECRET_PREVIOUS`, i reinicia un cop més.
6. Guarda la clau nova al teu gestor de secrets.

---

## Amb diversos nodes

Un node del controlador amb la clau antiga no pot llegir un secret xifrat amb la nova, i un que desés una credencial l'escriuria amb la clau antiga. Per tant, canvia'ls tots alhora:

1. Atura els nodes del controlador i el worker.
2. Defineix el nou `ENCRYPTION_SECRET` a tots, i `ENCRYPTION_SECRET_PREVIOUS` al worker.
3. Inicia el worker, i espera la línia al seu registre.
4. Inicia els nodes del controlador.
5. Dona la clau nova a cada [runner de Node](../../rte/run.html) en mode database que es registra ell mateix. Un runner en un mode de socket no necessita res.

---

## Si la clau s'ha filtrat

Una clau nova protegeix el que es desa a partir d'ara, no el que ja s'ha copiat. Quan algú pot haver tingut tant la clau antiga com la base de dades o una còpia de seguretat, canvia també les contrasenyes i els tokens mateixos, als sistemes a què pertanyen.
