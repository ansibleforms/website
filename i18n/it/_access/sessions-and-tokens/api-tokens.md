---
layout: default
title: "Token API"
parent: "Sessioni e token"
nav_order: 2
translated_from: 130e30fa23b75fc1d1ecb6446aa7b8e172ac40fd
---

# Token API
{: .no_toc }

Chi può crearne uno, quanto dura, e di chi ha i ruoli
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: decidi quali utenti possono creare token API, e tienili d'occhio. Come un utente ne crea uno è descritto in [Token API](../profile/api-token.html).

---

## Chi può crearne uno

Lo decidono due [opzioni dei ruoli](../repositories/role-options.html). Dalla 7.7.0 gli admin hanno `allowApiTokens` a meno che uno dei loro ruoli non la disattivi; a tutti gli altri serve un ruolo che la conceda:

| Opzione di ruolo | Cosa permette |
|---|---|
| `allowApiTokens` | Token API che durano un certo numero di giorni |
| `extendedTokenExpiration` | Insieme alla precedente, anche token che non scadono mai |

Concedile solo ai ruoli che usano l'API dagli script, come un ruolo per l'automazione:

```yaml
controller_roles:
  - name: automation
    groups:
      - local/automation
    options:
      allowApiTokens: true
```

Un admin non può creare un token per qualcun altro: un token viene sempre creato dal suo stesso utente. Per una pipeline, crea un utente locale apposito, con solo i ruoli che gli servono, e accedi come quell'utente per creare il token.

---

## Quanto dura

L'utente sceglie i giorni, fino a [`API_TOKEN_MAX_DAYS`](../customization/security.html#env_API_TOKEN_MAX_DAYS) (`90` per impostazione predefinita); una richiesta più lunga viene ridotta a quel valore.

Un token che non scade mai dura 50 anni, e si può terminare come ogni altro. Abbassare `API_TOKEN_MAX_DAYS` non accorcia i token già creati: revoca quelli che durano troppo.

---

## Cosa ne protegge la creazione

Un token API dura più della sessione da cui viene creato, quindi per crearne uno non basta aver effettuato l'accesso:

| Regola | Perché |
|---|---|
| Un utente locale o LDAP digita di nuovo la sua password; un utente SSO accede di nuovo presso il provider, al massimo 10 minuti prima | Un browser lasciato aperto non si può trasformare in un token che dura mesi |
| Un token API non può crearne un altro | Un token non può sopravvivere a se stesso |
| Il token viene mostrato una sola volta | AnsibleForms non può mostrarlo di nuovo: un token perso si revoca, e se ne crea uno nuovo |

---

## Di chi ha i ruoli

Un token API agisce come il suo utente, con i ruoli che l'utente ha adesso, non quelli del giorno in cui è stato creato. Una modifica gli arriva entro 30 secondi:

- **Un ruolo** modificato nell'app o in git.
- **I gruppi di un utente locale**, come li imposta un admin.
- **I gruppi di un utente LDAP o SSO**, come li ha registrati il suo ultimo accesso. Un gruppo modificato nella directory arriva al token quando l'utente accede di nuovo.

Ciò che uno script fa con il token viene registrato nel registro di audit con il nome dell'utente. Al token non viene chiesto di accettare il [disclaimer](../disclaimer.html).

---

## Vedere chi ne ha uno

La scheda **Token API** della pagina di un utente, in **Impostazioni > Accesso > Utenti**, elenca i suoi token, con quando ciascuno è stato creato, quando scade e quando è stato usato l'ultima volta. Un token che non viene usato da molto è un buon candidato alla revoca, con **Revoca** nel menu della sua riga.
