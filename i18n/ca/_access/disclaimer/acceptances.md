---
layout: default
title: "Acceptacions"
parent: "Avís legal"
nav_order: 3
translated_from: c8ca42236e07cd774ab8dac1b6a3ba7ff0a95969
---

# Acceptacions
{: .no_toc }

Qui ha acceptat quina versió, i com tornar-ho a demanar a alguns usuaris
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: el registre de la resposta de cada usuari, per a una auditoria o per tornar-ho a demanar.

---

## Qui l'ha acceptat

La pestanya **Acceptacions** de la [pàgina d'una versió](versions.html#a-versions-page) les llista, les més recents primer:

| Columna | Significat |
|---|---|
| **Usuari** | El nom d'usuari |
| **Inici de sessió** | Com ha iniciat sessió: Local, LDAP, Microsoft Entra ID o OpenID Connect |
| **Acceptat** | Quan |
| **Adreça IP** | Des d'on |
| **Navegador** | El seu navegador |

La llista es pot exportar, com totes les taules. Darrere d'un proxy invers, defineix `TRUST_PROXY` perquè l'adreça sigui la de l'usuari i no la del proxy: vegeu [Adreces dels clients](../production/reverse-proxy.html#client-addresses).

---

## Tornar-ho a demanar

Des de la 7.3.0 es pot demanar als usuaris que triïs que tornin a acceptar una versió, sense demanar-ho a tothom:

1. Obre la versió, i la seva pestanya **Acceptacions**.
2. Fes servir **Torna a demanar** al menú de la fila d'un usuari, o marca diverses files i fes servir **Torna a demanar** a sobre de la llista.
3. Confirma-ho.

Les seves acceptacions s'esborren, i reben l'avís legal a la seva propera pàgina o acció, sense tornar a iniciar sessió.

---

## Al registre d'auditoria

El [registre d'auditoria](../production/logs.html#audit-trail) també registra cada acceptació, cada rebuig i cada canvi de l'avís legal. Un rebuig es veu allà, no a la pestanya **Acceptacions**.
