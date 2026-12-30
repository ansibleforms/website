---
layout: default
title: "Registre d'auditoria"
nav_order: 9
translated_from: bdb04ff06dd60805a4f67120f2e20acd570a69e1
---

# Registre d'auditoria
{: .no_toc }

Qui ha canviat què, i si estava permès
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Rastre d'auditoria

La pàgina **Registre d'auditoria** (a **Observabilitat > Registres**) registra qui ha canviat què, cosa que els fitxers de registre no responen bé. Hi queda registrat:

* cada canvi fet a través de l'API (`POST`, `PUT`, `PATCH`, `DELETE`), inclosos els intents rebutjats amb 401 o 403
* els inicis de sessió, amb el nom d'usuari que s'ha provat
* els esdeveniments de la mateixa aplicació, com ara les còpies de seguretat nocturnes, les còpies eliminades, les tasques purgades i les aplicacions del config seed

Cada entrada té la seva hora, l'actor (un usuari, o la mateixa aplicació per a les seves pròpies tasques), l'adreça IP del client, l'acció, el seu objectiu i el seu resultat: `success`, `failure` o `denied`. La fletxa d'una fila mostra el seu objectiu i els seus detalls tal com estan desats. Les entrades no es poden canviar ni suprimir des de la pàgina. La poden obrir els usuaris amb l'opció de rol `showSettings` o `showAuditLog`.

L'adreça IP és la que veu AnsibleForms, que és la del proxy quan s'executa darrere d'un. Posa [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) al nombre o a les adreces dels teus proxies, i AnsibleForms registra en canvi l'adreça del client que el proxy indica a `X-Forwarded-For`; vegeu [Proxy invers](../production/reverse-proxy.html).

---

## Com es llegeix

Des de la 7.14.0 la pàgina mostra les entrades del [període](./#the-period) triat al costat del títol, avui quan s'obre. Les seves targetes comparen el període amb l'anterior:

| Targeta | Què mostra |
|---|---|
| **Entrades** | Les entrades del període |
| **Usuaris** | De quants usuaris diferents són |
| **Error** | Les accions que han fallat |
| **Denegat** | Les accions que s'han rebutjat |

El gràfic mostra les entrades per resultat, i un clic en un dia mostra només aquell dia. Els dies i les hores són a la zona horària de les teves [preferències](../profile/preferences.html).

La cerca troba les entrades que tenen cadascuna de les seves paraules en una de les columnes. Un clic a la capçalera d'una columna ordena per ella, o filtra: **Hora** per un primer i un últim dia, que llavors substitueixen el període, i **Usuari**, **Acció** i **Resultat** per un valor.

**Columnes** amaga columnes, i **Exporta a CSV** desa totes les entrades que deixen la cerca i els filtres, no només la pàgina que es mostra. Fins a la 7.13 els filtres eren a sobre de la taula, amb un any, un mes i un dia en lloc del període, i el botó s'anomenava **Baixa**.

Un script obté el mateix fitxer de `/api/v2/audit/download`, i els recomptes de les targetes i del gràfic, des de la 7.14.0, de `/api/v2/audit/summary`.

---

## Conservar-lo fora de la instància

Per conservar el rastre d'auditoria fora de la instància, per a un SIEM, afegeix un servidor syslog que rebi les entrades d'auditoria (vegeu [Syslog](../production/logs.html#syslog)). Cada entrada s'envia en el moment que es produeix, com una línia `audit {...}` amb l'entrada en JSON, sigui quin sigui el nivell del servidor. La [retenció](../production/logs.html#retention) no elimina la còpia de syslog, ni la substitueix una restauració de la base de dades.
