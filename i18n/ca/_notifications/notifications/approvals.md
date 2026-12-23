---
layout: default
title: "Sol·licituds d'aprovació"
nav_order: 3
translated_from: 7141b3c80d8dfe51f975d9fc7707a3d260a313f5
---

# Sol·licituds d'aprovació
{: .no_toc }

Demanar una aprovació per correu o xat, i decidir des del missatge
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Com funciona

Quan una tasca arriba a un [punt d'aprovació](../forms/approval.html), s'atura i espera una decisió. Llavors AnsibleForms envia una sol·licitud d'aprovació a les persones que poden decidir, per correu, en un xat o totes dues coses. Llegeixen què vol fer la tasca i responen des del mateix missatge.

Un canvi en una base de dades de producció, per exemple:

1. L'Ann llança el formulari; la tasca s'atura a la seva aprovació.
2. L'equip de DBA rep un correu i un missatge al seu canal de Teams.
3. La Maria toca **Aprova** al mòbil, ho confirma, i la tasca s'executa.
4. El canal de Teams rep una nota breu: "Job 42: approved by maria at 10:42".

---

## A qui es pregunta

L'aprovació indica on va la seva sol·licitud, en dues llistes:

- `notifications`: adreces de correu que reben el correu d'aprovació.
- `channels`: [canals de notificació](../notification-channels.html) que la reben com a missatge.

```yaml
approval:
  title: Production database change
  message: Change $(db_name) on $(environment)
  notifications:
    - dba-team@example.com
  channels:
    - dba-teams
    - dba-slack
  roles:
    - dba
```

Alguns detalls:

- Un canal de correu a `channels` envia el correu d'aprovació per aquest servidor.
- Qui pot decidir ve de `roles`, `groups` i `users`, no d'aquestes llistes.
- Enviar una sol·licitud a algú no el converteix en aprovador.

### Amb etapes

Quan l'aprovació té [etapes](../forms/approval.html), cada etapa pregunta quan comença:

- El seu títol diu quina etapa és: "Production database change: DBAs (stage 2 of 2)".
- Una etapa pot anomenar les seves pròpies `notifications` i `channels`.
- Una etapa que no n'anomena cap fa servir les de l'aprovació.

Així es pot preguntar per correu al cap d'equip, i més tard als DBA al seu propi canal.

---

## Decidir des del missatge

Des de la 7.12.0 cada sol·licitud porta tres botons:

- **Aprova**: obre la revisió de la tasca amb Aprova preparat.
- **Rebutja**: obre la revisió de la tasca amb Rebutja preparat.
- **Obre la tasca**: obre la pàgina de la tasca.

On apareixen:

- **Correu, Microsoft Teams i Slack**: com a botons.
- **Telegram**: com a enllaços al text.
- **Webhook**: com a {% raw %}`{{approveLink}}`{% endraw %} i {% raw %}`{{rejectLink}}`{% endraw %}, per al seu contingut.

Aprova i Rebutja porten a AnsibleForms, on l'aprovador ho confirma amb un clic. Qui no ha iniciat la sessió primer l'inicia, inici de sessió únic inclòs, i arriba al mateix diàleg. Amb una [app de Slack](../notification-channels/slack.html#voting-from-slack), els aprovadors voten des del mateix Slack.

### Per què un enllaç és segur

- L'enllaç no decideix res per si sol: l'aprovador encara ho confirma.
- El vot es comprova com qualsevol altre, així que només un aprovador d'aquella etapa el pot fer.
- Un escàner de correu o una previsualització de xat que obri l'enllaç no canvia res.
- Un enllaç d'una etapa que ja ha acabat diu que l'aprovació ja està decidida.

Un enllaç és com `https://af.example.com/jobs/42?decide=approve&round=89c3...`.

### Què necessiten els enllaços

Els enllaços es construeixen amb l'adreça de la mateixa aplicació, l'**URL arrel pública** de **Sistema > General**, a la pestanya **Servidor** (vegeu [Darrere d'un proxy invers](../production/reverse-proxy.html)). Sense ella no s'envia cap correu d'aprovació, i les sol·licituds a Teams, Telegram i Slack no porten enllaços. Només una [aplicació de Slack](../notification-channels/slack.html#voting-from-slack) conserva els botons Aprova i Rebutja, que voten a Slack.

---

## Un cop decidida una etapa

Des de la 7.12.0 els canals també saben com ha acabat cada etapa, així que ningú no obre una sol·licitud que algú altre ja ha respost.

- **Microsoft Teams i Slack**: un breu seguiment quan acaba l'etapa.
- **Telegram**: el seu missatge s'edita a cada vot, i perd els enllaços al final.
- **App de Slack**: el seu missatge s'edita a cada vot, i perd els botons al final.
- **Correu i webhooks**: res més després de la sol·licitud.

Un seguiment diu com ha acabat l'etapa i qui l'ha decidida:

- "Job 42: approved by maria at 10:42"
- "Job 42: rejected by tom at 11:05"
- el mateix per a una etapa que ha caducat, s'ha avortat o la tasca de la qual s'ha eliminat.

Arriba un cop per etapa, per molta gent que voti, així que una etapa que necessita tres aprovacions no omple el canal. Les hores són a la zona horària de l'aplicació (**Configuració > Aparença > Valors predeterminats**). El vot d'un delegat diu per a qui: "approved by john, for ldap/maria" (vegeu [Delegació](../forms/approval.html)).
