---
layout: default
title: "Registre del servidor"
nav_order: 10
translated_from: 5a21053e013038afa1d7b7b60663d9c86a2ee0c2
---

# Registre del servidor
{: .no_toc }

Fitxers de registre, syslog, i quant de temps es conserven les tasques i les entrades d'auditoria
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Fitxers de registre

AnsibleForms escriu dos registres amb rotació diària a [`LOG_PATH`](../customization/logging.html#env_LOG_PATH) (`%PERSISTENT_FOLDER%/logs`), comprimeix els dies anteriors i els conserva durant [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS) (90 per defecte des de la 7.6.0, 30 abans; `0` conserva tots els fitxers; un canvi a la pàgina de configuració s'aplica a l'instant):

* `ansibleforms.<date>.log` : tot el que és de nivell [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL) o superior
* `ansibleforms.errors.<date>.log` : només els errors

La consola, que es llegeix amb `docker logs` o `kubectl logs`, també segueix `LOG_LEVEL` des de la 7.14.0; fins a la 7.13 tenia un nivell propi, `LOG_CONSOLE_LEVEL`. El valor per defecte, `notice`, és l'adequat per a producció; fes servir `info` o `debug` només mentre investigues un problema, i deixa [`ENABLE_DB_QUERY_LOGGING`](../customization/features.html#env_ENABLE_DB_QUERY_LOGGING) desactivat. El nivell es pot canviar a les pàgines de configuració sense reiniciar.

Des de la 7.14.0 el que encara funciona però s'elimina en una versió posterior, com ara un ajust o una variable antics, es registra amb un nivell propi, `deprecated`, en lloc de `warning`. Tot `LOG_LEVEL` que conserva les advertències el conserva. Una variable que AnsibleForms ja no llegeix, com ara `LOG_CONSOLE_LEVEL`, s'hi anomena en arrencar mentre encara està definida.

---

## La pàgina Registre del servidor

La pàgina, a **Observabilitat > Registres**, mostra el registre als usuaris amb l'opció de rol `showLogs`. Des de la 7.14.0 és una taula de totes les línies del [període](../observability/#the-period) triat al costat del títol, avui quan s'obre, les més noves primer. Les seves targetes comparen el període amb l'anterior:

| Targeta | Què compta |
|---|---|
| **Entrades** | Totes les línies del període |
| **Errors** | Les línies de nivell `error` i les més greus |
| **Advertències** | Les línies de nivell `warning` |
| **Obsolet** | Les línies de nivell `deprecated` |

El gràfic mostra el mateix per dies, i un clic en un dia mostra només aquell dia. La taula es torna a llegir cada 2 segons mentre inclou el dia d'avui. Les línies noves esperen mentre en llegeixes de més antigues, i **Línies noves** t'hi porta.

La cerca troba un text a l'hora, al nivell o al missatge, en majúscules o minúscules. Una part de l'id d'una petició dona totes les línies d'aquella petició. Un clic a la capçalera d'**Hora** filtra per un primer i un últim dia, que llavors substitueixen el període, i a la de **Nivell**, pels nivells.

**Columnes** amaga columnes, i **Exporta a CSV** desa totes les línies que deixen la cerca i els filtres, no només la pàgina que es mostra. Les hores són a la zona horària de les teves [preferències](../profile/preferences.html), però els dies i les hores del període i del gràfic són els del registre, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

Fins a la 7.13 la pàgina mostrava un dia cada vegada com a text, les seves últimes `LOG_VIEW_LINES` línies, amb una cerca per expressió regular i **Baixa** per a tot el dia. Un script encara obté el fitxer d'un dia de `/api/v2/log/download?date=2026-12-24`, el d'avui sense data.

---

## Línies JSON

Per a un col·lector de registres com ara Loki, ELK o Splunk, posa [`LOG_FORMAT`](../customization/logging.html#env_LOG_FORMAT) a `json`. Cada línia, a la consola i als fitxers, és llavors un objecte JSON en lloc de `<time> <level>: <message>`:

```json
{"time":"2026-10-12T08:15:02.113Z","level":"notice","message":"App running on port 8000!","role":"all","host":"forms01"}
```

| Camp | Contingut |
|-------|---------|
| `time` | L'hora, en ISO 8601 UTC |
| `level` | El nivell de registre, inclòs `deprecated` (des de la 7.14.0) |
| `message` | El missatge |
| `requestId` | La petició a la qual pertany la línia, quan s'ha escrit mentre se'n servia una |
| `traceId` | La [traça](tracing.html) de la tasca a la qual pertany la línia, a les línies del llançament d'una tasca traçada (des de la 7.13.0) |
| `role` | El rol del procés, [`AF_ROLE`](scaling.html), o `all` quan no està definit |
| `host` | El nom de host de la màquina o del contenidor on s'executa el procés |

Cada petició rep un id: la capçalera `X-Request-Id` que ha enviat un proxy invers, o un de nou. Es retorna a la capçalera `X-Request-Id` de la resposta i el porten totes les línies escrites mentre se serveix la petició (com a `[req <id>]` a les línies de text), de manera que una petició es pot seguir pel registre i relacionar amb les del proxy. Un canvi a la pàgina de configuració s'aplica a l'instant.

---

## Syslog

Els servidors syslog es gestionen a **Configuració > Connexions > Syslog**, de manera que un servidor syslog o un SIEM rep el registre a mesura que s'escriu. Pots afegir diversos servidors, i cadascun té els seus propis ajustos:

| Ajust | Què fa |
|---------|--------------|
| Activat | Només els servidors activats reben alguna cosa, de manera que un servidor es pot aturar sense suprimir-lo; **Activa** i **Desactiva** al seu menú de fila també el canvien |
| Protocol | `udp4` (predeterminat), `udp6`, `tcp4`, `tcp6`, `tls4`, `tls6`, `unix` o `unix-connect` |
| Amfitrió i port | El servidor al qual s'envia, port `514` per defecte; un protocol `unix` pren en canvi un camí de socket |
| Rep | El registre del servidor, les entrades d'auditoria, o tots dos (el predeterminat per a un servidor nou) |
| Nivell | El nivell més baix del registre del servidor que rep, `info` per defecte; les entrades d'auditoria s'envien sempre. Una línia `deprecated` s'envia com a advertència |
| Format | `BSD` (RFC 3164, el predeterminat) o `RFC 5424` |
| Nom de l'aplicació | El nom que porten les línies, `AnsibleForms` per defecte |
| Amfitrió d'origen | El nom d'amfitrió que porten les línies, `localhost` per defecte |

Un canvi s'aplica a tots els nodes sense reiniciar, i la pàgina del servidor té un botó **Envia un missatge de prova** que li envia un missatge de prova. Un servidor al qual no es pot arribar mai no atura l'aplicació: l'error s'escriu a la consola.

Des de la 7.3.0 els servidors syslog necessiten tots els permisos de configuració, l'opció de rol [`showSettings`](../repositories/role-options.html): l'accés només a la configuració de connexions no n'hi ha prou, ja que un servidor syslog rep el registre del servidor i les entrades d'auditoria.

Les variables `LOG_SYSLOG_*` de versions anteriors estan obsoletes des de la 7. La primera arrencada que troba [`LOG_SYSLOG_HOST`](../customization/logging.html#env_LOG_SYSLOG_HOST) definida les importa una sola vegada com el servidor `syslog`, que rep el registre del servidor com abans, i a partir d'aleshores les ignora. Treu-les de l'entorn després d'aquesta primera arrencada, i gestiona el servidor a la pàgina de configuració.

---

## Retenció

Dues tasques diàries amb un ajust eviten que la base de dades creixi sense límit:

| Variable | Predeterminat | S'executa a les | Elimina |
|----------|---------|---------|---------|
| [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS) | `365` | 3:30 | Les entrades d'auditoria més antigues que això |
| [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS) | `90` | 2:30 | Les tasques acabades més antigues que això, amb la seva sortida |

`0` ho conserva tot en tots dos casos. Dos processos diaris més fan neteja: a les 3:00 s'eliminen els refresh tokens desats de més de 30 dies, les revocacions de tokens caducades i els tokens d'API caducats, i a les 4:00 les [tasques desades](../jobs/stored-jobs.html) que han passat la seva caducitat, o que ningú no ha fet servir durant [`STORED_JOB_UNUSED_DAYS`](../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) (des de la 7.7.0, `0` per defecte: mai). Les hores són a la zona horària de [`LOG_TZ`](../customization/logging.html#env_LOG_TZ), i els executa el worker.

Aquestes són les hores predeterminades. Des de la 7.8.0 cadascun d'aquests processos és un [procés del sistema](../jobs/system-tasks.html) a **Tasques > Sistema**, on un administrador canvia quan s'executa, el desactiva (des de la 7.9.0) i en veu cada execució amb el seu resultat.

La sortida de les tasques sol ser la taula que creix més de pressa: la pàgina **Estat** n'indica la mida i avisa quan passa d'1 GB sense cap retenció definida. Les tasques en execució i les que esperen aprovació no s'eliminen mai. Decideix una retenció de tasques que s'ajusti als teus requisits d'auditoria, i conserva el rastre d'auditoria almenys el mateix temps.
