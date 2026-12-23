---
layout: default
title: "Claus de xifratge"
nav_order: 4
has_children: true
has_toc: false
translated_from: 46e0b6ec365155cbfb80583e0e825c6fc50ba93f
---

# Claus de xifratge
{: .no_toc }

Els dos secrets mestres, què protegeixen, i com canviar-los
{: .fs-6 .fw-300 }

---

Per a administradors: les claus que necessita AnsibleForms mateix. Els secrets amb què inicia sessió en altres sistemes són [credencials](../credentials.html), i com els arriba un secret s'explica a [Secrets des de l'entorn](../secrets-from-the-environment.html).

---

## Els dos secrets mestres

Dos secrets protegeixen tota la resta, i cadascun fa la seva feina:

| Secret | Què protegeix | Si no està definit | Si canvia |
|---|---|---|---|
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | Les contrasenyes i els tokens desats a la base de dades | Es fa servir una clau predeterminada, que és pública al codi font | Els secrets desats es [tornen a xifrar](secrets/changing.html), si també dones la clau antiga |
| [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) | Les sessions i els tokens d'API | Es genera una clau aleatòria a cada arrencada, de manera que cada reinici tanca la sessió de tothom | Totes les sessions i tots els tokens d'API acaben |

Defineix-los tots dos abans que la instància contingui dades reals:

1. Genera dos valors aleatoris diferents, un per a cadascun.
2. Posa'ls a l'entorn del servidor, mai en un fitxer del qual facis commit.
3. Guarda una còpia de tots dos al teu gestor de secrets: AnsibleForms no els mostra mai, i els deixa fora de les seves còpies de seguretat.

Mentre en falta un, cada arrencada registra un avís `[SECURITY]`, i la comprovació **Secrets** de [Supervisió](../production/monitoring.html) és de color ambre.

---

## En aquesta secció

Cada tema té la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| [El secret de xifratge](secrets/encryption-secret.html) | Què xifra, com fer-ne un de bo, i quins servidors el necessiten |
| [Canviar-lo](secrets/changing.html) | Definir-lo per primera vegada, o substituir-lo, sense perdre cap secret desat |
| [Còpies de seguretat i una clau perduda](secrets/backups-and-loss.html) | Restaurar en un altre amfitrió, o començar de nou sense la clau antiga |
| [Resolució de problemes](secrets/troubleshooting.html) | Els missatges en arrencar, i què cal fer |
| [La clau de signatura](../sessions-and-tokens/signing-key.html) | `ACCESS_TOKEN_SECRET`, a la secció Sessions i tokens |
