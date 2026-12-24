---
layout: default
title: "Slack"
parent: "Canals"
nav_order: 3
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: bfe1e7a09fb89a8eabaa7c04bcea1c40e961a4b7
---

# Slack
{: .no_toc }

Un missatge en un canal de Slack, mitjançant un webhook d'entrada
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Per a què serveix

Un canal de Slack publica missatges en un canal del teu espai de treball de Slack, per exemple `#ops`: una execució nocturna de pegats que falla, o una sol·licitud d'aprovació que l'equip pot atendre des del mòbil. AnsibleForms publica mitjançant un webhook d'entrada, una adreça secreta que Slack et dona per a aquest canal, així que Slack mai no necessita arribar a AnsibleForms.

Publica d'una de dues maneres, el seu **Lliurament**. Un **Webhook d'entrada** és la més senzilla: els seus botons Aprova i Rebutja obren AnsibleForms, on l'aprovador ho confirma. Una **App de Slack**, des de la 7.12.0, permet als aprovadors votar des del mateix Slack, com explica [Votar des de Slack](#voting-from-slack).

---

## Crear el webhook a Slack

Un webhook d'entrada pertany a una app de Slack, que crees una vegada per al teu espai de treball:

1. A [api.slack.com/apps](https://api.slack.com/apps), tria **Create New App**, després **From scratch**, i tria el teu espai de treball.
2. A **Incoming Webhooks**, activa **Activate Incoming Webhooks**.
3. Tria **Add New Webhook to Workspace**, tria el canal, com ara `#ops`, i autoritza-ho.
4. Copia la URL del webhook. Comença per `https://hooks.slack.com/services/`.

Cada canal de Slack necessita el seu propi webhook: per a `#ops` i `#dba-approvals`, afegeix dos webhooks i dos canals a AnsibleForms.

---

## Afegir-lo

A **Connexions > Notificacions**, **Afegeix un canal de notificació**, posa-li un nom com ara `ops-slack` i tria el tipus **Slack**. Al pas **Lliurament** (des de la 7.12.0), deixa **Webhook d'entrada**. El pas **Webhook** demana una sola cosa, el **Webhook**: enganxa-hi l'URL que has copiat.

Qualsevol que tingui aquesta adreça pot publicar al teu canal, així que AnsibleForms la tracta com un secret: es desa xifrada i no es torna a mostrar un cop desada. Per canviar-la, enganxa'n una de nova.

---

## Què publica

Cada missatge té el títol en negreta, el text i botons a sota:

- Una [notificació de tasca](../notifications/jobs.html) té un botó, cap a la tasca.
- Una [sol·licitud d'aprovació](../notifications/approvals.html) té, des de la 7.12.0, **Aprova**, **Rebutja** i **Obre la tasca**. Aprova i Rebutja obren la revisió de la tasca a AnsibleForms amb aquesta opció preparada; l'aprovador encara ho confirma allà, després d'iniciar la sessió si cal.
- Quan es decideix una etapa d'aprovació, arriba un breu seguiment, com ara "Job 42: approved by maria at 10:42", amb un botó cap a la tasca (des de la 7.12.0). Un missatge publicat mitjançant un webhook no es pot canviar després, així que el seguiment és com el canal s'assabenta del resultat.

Sense **URL arrel pública** (**Sistema > General**, pestanya **Servidor**) els missatges no porten botons, ja que no hi ha cap adreça a la qual enllaçar. Només es mantenen els botons Aprova i Rebutja d'una aplicació de Slack, perquè voten a Slack mateix.

---

## Com a codi

En un repositori o al config seed, el webhook ve d'una variable d'entorn, així que mai no és a git:

```yaml
controller_notifications:
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
```

Vegeu [Com a codi](../notifications/as-code.html).

---

## Provar

**Envia una prova**, a la pàgina del canal o al menú de la fila, publica un missatge de prova al canal de Slack. La prova fa servir el canal tal com està desat, així que desa primer els canvis, i funciona en un canal desactivat. Si falla, el diàleg diu per què.

---

## Votar des de Slack

Des de la 7.12.0 un canal de Slack pot publicar mitjançant una aplicació de Slack en lloc d'un webhook. Les seves sol·licituds d'aprovació porten llavors botons **Aprova** i **Rebutja** que voten des del mateix Slack, després que Slack demani a l'aprovador que ho confirmi. El missatge s'edita a cada vot, com ara "Approved by maria at 10:42. 1 of 2 approvals.", i perd els botons un cop decidida l'etapa.

Res d'internet no necessita arribar a AnsibleForms. AnsibleForms obre ell mateix una connexió cap a Slack (Slack en diu Socket Mode), i els clics tornen per aquesta connexió.

### Crear l'app de Slack

1. A [api.slack.com/apps](https://api.slack.com/apps), tria **Create New App**, després **From an app manifest**, i tria el teu espai de treball.
2. Enganxa el manifest de sota i crea l'app.
3. A **Basic Information**, crea un **App-Level Token** amb l'abast `connections:write`. Comença per `xapp-`.
4. A **Install App**, instal·la-la al teu espai de treball i copia el **Bot User OAuth Token**. Comença per `xoxb-`.
5. Al canal de Slack, convida el bot amb `/invite @AnsibleForms`, i després copia l'ID del canal del final dels seus detalls, com ara `C0123456789`.

```yaml
display_information:
  name: AnsibleForms
features:
  bot_user:
    display_name: AnsibleForms
oauth_config:
  scopes:
    bot:
      - chat:write
      - users:read
      - users:read.email
settings:
  interactivity:
    is_enabled: true
  socket_mode_enabled: true
```

Crea una app de Slack per a cada instància d'AnsibleForms. Slack lliura cada clic a una sola connexió d'una app, així que una instància de prova i una de producció que compartissin una app perdrien clics totes dues.

### Afegir-lo a AnsibleForms

Primer guarda cada token en una credencial de tipus **API** a **Connexions > Credencials**, amb el token com a contrasenya: una per al token del bot, una per al token de l'aplicació. Després afegeix el canal amb el tipus **Slack** i el lliurament **App de Slack**. Demana la credencial **Token del bot** i la credencial **Token de l'app**, i després l'**ID del canal**.

Un cop desat, la pàgina del canal mostra la seva **Connexió**: connectat, o per què no. **Envia una prova** comprova tots dos tokens i publica un missatge de prova, així que un bot que no s'ha convidat al canal es veu de seguida.

### Qui vota

Qui fa el clic és l'usuari d'AnsibleForms amb la mateixa adreça de correu que el seu compte de Slack: un usuari local, o un usuari d'un directori o de l'inici de sessió únic que ja ha iniciat sessió alguna vegada a AnsibleForms. El seu vot compta com un vot fet a l'aplicació: s'apliquen els aprovadors de l'aprovació, les delegacions, el nombre d'aprovacions necessàries i la regla que qui sol·licita no aprova la seva pròpia tasca. La sortida de la tasca ho diu, com ara "approved by maria, in Slack".

Quan un clic no pot comptar, només qui ha fet el clic veu el motiu a Slack: el seu correu no coincideix amb cap usuari, el tenen diversos usuaris, no és aprovador d'aquesta etapa, o l'etapa ja està decidida.

### Com a codi

Un canal amb una aplicació de Slack anomena les seves dues credencials, aquí declarades al costat, amb els tokens en variables d'entorn:

```yaml
controller_credentials:
  - name: slack-bot
    credential_type: api
    password: ${SLACK_BOT_TOKEN}

  - name: slack-app
    credential_type: api
    password: ${SLACK_APP_TOKEN}
controller_notifications:
  - name: dba-slack
    type: slack
    delivery: app
    chat_id: C0123456789
    token_credential: slack-bot
    app_token_credential: slack-app
```

Un canal d'aplicació de Slack crida `https://slack.com/api`. Per a un altre Slack, com ara GovSlack, defineix-hi `api_url` amb l'adreça de la seva Web API: no té cap camp a l'aplicació.
