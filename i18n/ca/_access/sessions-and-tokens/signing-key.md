---
layout: default
title: "La clau de signatura"
parent: "Sessions i tokens"
nav_order: 4
translated_from: b3697637875334d93040c8ca44a03ca398ba8cc2
---

# La clau de signatura
{: .no_toc }

La clau que hi ha darrere de cada token, en un node o en diversos
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: `ACCESS_TOKEN_SECRET` signa totes les sessions i tots els tokens d'API, així que qui el té se'n pot fabricar de propis.

---

## Definir-la

Posa a [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) un text llarg i aleatori abans de fer servir la instància:

```bash
openssl rand -hex 32
```

Només es defineix a l'entorn: les pàgines de configuració no el mostren ni el canvien mai, i les còpies de seguretat no l'inclouen. Desa'n una còpia al teu gestor de secrets, al costat del [secret de xifratge](../security/secrets.html).

---

## Quan no està definida

AnsibleForms crea llavors una clau aleatòria a cada arrencada, i registra un avís `[SECURITY]`:

- Cada reinici tanca la sessió de tothom.
- Tots els tokens d'API deixen de funcionar amb el reinici, també els que no caduquen mai.
- Un node amb `AF_ROLE=controller` es nega a arrencar.

---

## Diversos nodes

Tots els nodes del controlador necessiten el mateix `ACCESS_TOKEN_SECRET`, perquè els altres acceptin un token donat per un d'ells. La llista de tokens acabats és a la base de dades: un tancament de sessió o una revocació en un node val per a tots. Vegeu [Escalat](../production/scaling.html).

---

## Canviar-la

1. Posa el valor nou a tots els nodes d'aplicació.
2. Reinicia'ls.
3. Els usuaris tornen a iniciar sessió, i els propietaris de tokens d'API en creen de nous.

No afecta les contrasenyes ni les credencials desades a la base de dades: aquestes les protegeix `ENCRYPTION_SECRET`.
