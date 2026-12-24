---
layout: default
title: "Registre d'auditoria"
nav_order: 6
translated_from: b00f507feacd3aa363df714ea9be54676df1aa29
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

Cada entrada té la seva hora, l'actor (un usuari, o la mateixa aplicació per a les seves pròpies tasques), l'adreça IP del client, l'acció, el seu objectiu i el seu resultat: `success`, `failure` o `denied`. La pàgina filtra per l'actor, l'acció, el resultat i, des de la 7.7.0, un any, un mes o un dia, i **Baixa** desa les entrades en un fitxer CSV. La poden obrir els usuaris amb l'opció de rol `showSettings` o `showAuditLog`.

L'adreça IP és la que veu AnsibleForms, que és la del proxy quan s'executa darrere d'un. Posa [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) al nombre o a les adreces dels teus proxies, i AnsibleForms registra en canvi l'adreça del client que el proxy indica a `X-Forwarded-For`; vegeu [Proxy invers](../production/reverse-proxy.html).

---

## Conservar-lo fora de la instància

Per conservar el rastre d'auditoria fora de la instància, per a un SIEM, afegeix un servidor syslog que rebi les entrades d'auditoria (vegeu [Syslog](../production/logs.html#syslog)). Cada entrada s'envia en el moment que es produeix, com una línia `audit {...}` amb l'entrada en JSON, sigui quin sigui el nivell del servidor. La [retenció](../production/logs.html#retention) no elimina la còpia de syslog, ni la substitueix una restauració de la base de dades.
