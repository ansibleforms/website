---
layout: default
title: Sol·licituds d'aprovació
nav_order: 4
translated_from: 31b667454aa68727a0ae909452ee407818919c83
---

# Sol·licituds d'aprovació
{: .no_toc }

Demanar una aprovació per correu o canal, i decidir des del missatge
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## A qui es pregunta

Quan un job arriba a un [punt d'aprovació](../forms/approval.html), espera i surt la sol·licitud de l'aprovació:

- `notifications`: les adreces de correu que reben el correu d'aprovació;
- `channels`: els [canals de notificació](../notification-channels.html) que reben el missatge d'aprovació, Slack, Microsoft Teams, Telegram o un webhook. Un canal de correu de la llista envia el correu d'aprovació per aquest servidor en lloc del predeterminat.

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

Amb [etapes](../forms/approval.html#approvers-and-stages), cada etapa envia la seva pròpia sol·licitud en començar, titulada amb l'etapa ("Títol: DBAs (etapa 2 de 2)"). Una etapa pot anomenar les seves pròpies `notifications` i `channels`; sense, usa les de l'aprovació.

---

## Enllaços Aprova i Rebutja

Des de 7.12.0 la sol·licitud té tres botons, **Aprova**, **Rebutja** i **Obre el job**: a la targeta de Teams, al missatge de Slack, al correu, i com a enllaços al text de Telegram. Un webhook rep els dos primers com `{{approveLink}}` i `{{rejectLink}}`.

**Aprova** i **Rebutja** obren el diàleg de revisió del job amb aquesta opció marcada, després d'iniciar sessió si cal (inici de sessió únic també):

```text
https://af.example.com/jobs/42?decide=approve&round=89c33307-...
```

Un enllaç no decideix res per si sol: l'aprovador encara prem l'opció al diàleg, comprovada com qualsevol altre vot, així que un escàner de correu que l'obri no canvia res. Un enllaç d'una etapa acabada diu que l'aprovació ja està decidida, i a qui no pot decidir se li avisa. Sense **URL arrel pública** (**Sistema > General**, pestanya **Servidor**, vegeu [Proxy invers](../production/reverse-proxy.html)), els missatges no porten enllaços.

---

## Quan una etapa es decideix

Des de 7.12.0 els canals saben com ha acabat:

| Canal | Què rep |
|---|---|
| Microsoft Teams, Slack | Un breu seguiment quan acaba l'etapa: "Job 42: approved by maria at 10:42", o rebutjat, caducat, avortat, eliminat |
| Telegram | El seu missatge editat a cada vot, amb qui ha votat i quan, i sense els enllaços Aprova i Rebutja quan acaba l'etapa |
| Correu, webhook | Res més |

Les hores són a la zona horària de l'aplicació (**Configuració > Aparença > Valors predeterminats**). Un seguiment arriba un cop per etapa, votin els que votin. El vot d'un delegat diu per qui: "approved by john, for ldap/maria" (vegeu [Delegació](../forms/approval.html#delegation)).
