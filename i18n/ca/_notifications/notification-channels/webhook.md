---
layout: default
title: "Webhook"
parent: "Canals"
nav_order: 6
translated_from: f2cd59a946033af4dd8221a4979b930cf45fd83e
---

# Webhook
{: .no_toc }

Una petició JSON a qualsevol endpoint HTTP, feta amb una plantilla
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Per a què serveix

Un canal webhook envia una petició JSON a qualsevol adreça web: una eina de tiquets, un xat que no és Slack ni Teams, o un script propi. Tu decideixes com és el JSON amb una plantilla, així que la banda receptora rep els camps que espera. Un formulari de pegats nocturns pot obrir un tiquet al teu service desk quan la seva execució falla, anomenant un canal webhook a les seves notificacions.

---

## Afegir-lo

A **Connexions > Notificacions**, **Afegeix un canal de notificació**, posa-li un nom com ara `servicedesk` i tria el tipus **Webhook**. Segueixen tres passos:

- **Credencials**: el **Token bearer**, una credencial **api** de [Connexions > Credencials](../credentials.html) la contrasenya de la qual s'envia com a `Authorization: Bearer <password>`. Deixa'l buit quan l'endpoint no necessita cap token.
- **Endpoint**: la **Url** on va la petició, el **Mètode**, `POST` per defecte o `PUT`, i **Comprova el certificat TLS**, activat per defecte. Desactiva la comprovació només per a un endpoint amb un certificat autosignat.
- **Contingut**: **Capçaleres** addicionals com un objecte JSON, com ara `{ "X-Source": "ansibleforms" }`, i el **Contingut**, la plantilla JSON del cos. Deixa el contingut buit per enviar el predeterminat que es mostra més avall.

L'endpoint té 10 segons per respondre amb un estat d'èxit; si no, el registre diu per què ha fallat, i la petició no es torna a enviar.

---

## La plantilla

{% raw %}
El contingut és JSON amb marcadors entre claus dobles, que s'omplen per a cada missatge:

- `{{title}}` i `{{text}}`: el títol i el text de la notificació.
- `{{status}}` i `{{event}}`: l'estat de la tasca, com ara `failed`, i l'esdeveniment, com ara `approval`.
- `{{statusMessage}}`: per què la tasca [requereix atenció](../jobs/statuses.html#a-job-that-needs-attention) quan el seu estat és `warning`; buit en cas contrari (des de la 7.8.0).
- `{{jobId}}`, `{{form}}` i `{{user}}`: l'id de la tasca, el seu formulari i l'usuari que l'ha iniciada.
- `{{link}}`: l'enllaç a la tasca.
- `{{approveLink}}` i `{{rejectLink}}`: per a una sol·licitud d'aprovació, els [enllaços Aprova i Rebutja](../notifications/approvals.html#deciding-from-the-message); buits en cas contrari (des de la 7.12.0).

Un marcador que és tota una cadena JSON, com ara `"{{text}}"`, se substitueix pel valor com a JSON. Dins d'una cadena més llarga, el seu text s'escapa per a JSON. Un marcador que l'aplicació no coneix es deixa tal com està escrit. Un contingut buit envia aquesta plantilla:

```json
{
  "title": "{{title}}",
  "text": "{{text}}",
  "status": "{{status}}",
  "event": "{{event}}",
  "job": { "id": "{{jobId}}", "form": "{{form}}", "user": "{{user}}" },
  "link": "{{link}}"
}
```
{% endraw %}

---

## Com a codi

En un repositori o al config seed, el canal anomena la seva credencial:

```yaml
controller_notifications:
  - name: servicedesk
    type: webhook
    url: https://servicedesk.example.com/api/tickets
    method: POST
    token_credential: servicedesk-token
```

Vegeu [Com a codi](../notifications/as-code.html).

---

## Provar

**Envia una prova**, a la pàgina del canal o al menú de la fila, envia una petició de prova a l'endpoint. La prova fa servir el canal tal com està desat, així que desa primer els canvis, i funciona en un canal desactivat. Si falla, el diàleg diu per què.
