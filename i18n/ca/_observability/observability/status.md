---
layout: default
title: "Estat"
nav_order: 5
translated_from: 5ef83be5b4dd529b56f7c7bb0a9b529a97eda2a8
---

# Estat
{: .no_toc }

La salut de la instància i dels sistemes dels quals depèn
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Comprovacions

La pàgina **Estat**, a **Observabilitat > Visió general**, mostra als usuaris amb l'opció de rol `showSettings` o `showObservability` com va la instància. Només llegeix, així que actualitzar-la mai no envia cap correu ni llança cap tasca. Té dues pestanyes, i el nombre de problemes es mostra a l'etiqueta de la pestanya **Comprovacions**.

Cada comprovació és verda (correcta), ambre (requereix atenció) o vermella (un problema), amb els detalls en desplegar la fila:

| Comprovació | Què examina |
|-------|------------------|
| Connexió amb la base de dades | La base de dades respon |
| Usuari de la base de dades | Ambre quan l'usuari té permisos sobre totes les bases de dades, com `root`, en lloc de només `AnsibleForms.*` |
| Esquema de la base de dades | Existeixen totes les taules, columnes i índexs d'aquesta versió, i quin pedaç ha fallat quan no és així; ambre quan només falta un índex |
| Planificador | Un worker executa les tasques del sistema, i cap no ha deixat de planificar-se |
| Nodes | Els processos de la base de dades, ambre quan executen versions diferents |
| Tasques | Tasques en execució i tasques pendents d'aprovació, ambre quan una tasca fa més de 24 hores que s'executa |
| Eines de còpia de seguretat | L'ordre de bolcat de [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) existeix, i la seva versió |
| Darrera còpia de seguretat | Ambre quan no n'hi ha cap o la més recent té més de dos dies, vermell quan no té cap bolcat utilitzable |
| Bloqueig del dissenyador | Qui té el bloqueig del dissenyador, ambre quan fa més de 8 hores que el té |
| Repositoris | Vermell quan un repositori ha fallat o no té arbre de treball al disc |
| Config seed | El fitxer del [config seed](../seed/) es pot llegir i analitzar, i la seva darrera recàrrega ha funcionat |
| Magatzems de secrets | Tots els magatzems de secrets responen, ambre quan el token d'un HashiCorp Vault caduca en 7 dies o menys |
| Runners | Tots els runners responen i poden executar tasques, ambre quan no n'hi ha cap o no hi ha cap runner d'AnsibleForms predeterminat |
| Expressions del servidor | Ambre quan [`EXPRESSION_SANITIZER`](../customization/security.html#env_EXPRESSION_SANITIZER) és `legacy` |
| Secrets | Ambre quan `ENCRYPTION_SECRET` és el valor predeterminat públic o `ACCESS_TOKEN_SECRET` no està definit |
| LDAP | Es pot arribar als servidors de tots els directoris LDAP activats, sense iniciar-hi sessió. Ambre quan un de diversos no respon o quan un certificat TLS caduca en 14 dies o menys, vermell quan ja ha caducat |
| Emmagatzematge de tasques | La mida de les taules de tasques, ambre per sobre d'1 GB quan no hi ha cap retenció de tasques definida |
| Carpetes amb permís d'escriptura | Es pot escriure a totes les carpetes configurades |
| Espai en disc | El disc que conté les còpies de seguretat, ambre a partir d'un 85% d'ús i vermell a partir d'un 95% |

Des de la 7.13.0 no es comprova un repositori, un magatzem de secrets ni un runner desactivat: els detalls de la seva fila l'anomenen.

---

## Informació

Dades de la instància que no tenen cap veredicte, les primeres coses que es demanen en una conversa de suport: la versió d'AnsibleForms, la URL base, la versió i l'amfitrió de la base de dades, l'origen de la configuració, el config seed, els ajustos de retenció, els mètodes d'autenticació, el servidor del [canal de correu](../notification-channels.html) actiu, el nivell i el camí del registre, el temps en funcionament, la zona horària, la versió de Node.js i la plataforma.

La pàgina llegeix `/api/v2/health`, que necessita un usuari amb la sessió iniciada i `showSettings` o `showObservability`. Per a un sistema de supervisió, fes servir les sondes i les mètriques de [Supervisió](../production/monitoring.html).
