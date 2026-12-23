---
layout: default
title: "Terminarli prima"
parent: "Sessioni e token"
nav_order: 3
translated_from: 1b3a237aea98cb224921e6dbe9581edaa9acf61a
---

# Terminarli prima
{: .no_toc }

Disconnettere un utente, revocare un token, o terminare tutte le sessioni insieme
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: un token normalmente termina alla scadenza. Questi eventi lo terminano subito, su ogni nodo dell'app.

---

## Cosa li termina prima

Ogni evento termina un accesso, un token API, o tutto ciò che ha l'utente:

| Evento | Cosa termina |
|-------|-----------|
| **Esci** | Solo quell'accesso: il suo token di accesso e il suo refresh token. Gli altri browser e token API dell'utente continuano |
| Un cambio di password, da parte dell'utente o di un admin | Ogni sessione e token API dell'utente, su ogni dispositivo |
| L'interruttore **Consenti accesso** di un utente disattivato, o un utente locale eliminato | Ogni sessione e token API dell'utente |
| **Termina sessioni** nella pagina di un [utente esterno](../users-and-groups/external.html) (LDAP o SSO) | Ogni sessione e token API dell'utente; può accedere di nuovo a meno che non sia bloccato |
| **Revoca** su un token API | Solo quel token API |

Un token di un provider di [Autenticazione JWT](../authentication/jwt.html) non è uno di quelli di AnsibleForms: né **Termina sessioni** né una revoca lo terminano. Disattivare **Consenti accesso** per l'utente lo fa rifiutare entro 30 secondi; altrimenti dura fino alla scadenza stabilita dal provider.

---

## Quale usare

Scegli quello più limitato che basta allo scopo:

| Situazione | Cosa fare |
|---|---|
| Un utente ha lasciato un browser aperto da qualche parte | Un utente LDAP o SSO: **Termina sessioni**. Un utente locale: imposta una nuova password, nella sua pagina |
| Un utente lascia l'azienda | Disattiva **Consenti accesso**: vedi [Bloccare un accesso](../users-and-groups/blocking-a-sign-in.html) |
| Un token API è trapelato | **Revoca** il token, nella scheda **Token API** dell'utente, e creane uno nuovo |
| Non sai cosa è trapelato | [Termina tutte le sessioni insieme](#ending-every-session-at-once) |

Solo un admin può farlo su un account indicato dal ruolo admin: vedi [Account che concedono l'admin](../users-and-groups/admin-accounts.html).

---

## Da uno script

Uno script termina il proprio token API disconnettendosi con esso, per esempio alla fine di una pipeline:

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/auth/logout
```

Lo script di un admin elenca e revoca i token di un utente, o ne termina le sessioni, con queste chiamate:

| Chiamata | Cosa fa |
|---|---|
| `GET /api/v2/user/<id>/tokens` | Elenca i token API di un utente locale, ciascuno con il suo `sid` |
| `DELETE /api/v2/user/<id>/tokens/<sid>` | Ne revoca uno |
| `GET /api/v2/directory/users/<source>/<name>/tokens` | Lo stesso elenco per un utente esterno, con `ldap`, `azuread` o `oidc` come origine |
| `DELETE /api/v2/directory/users/<source>/<name>/tokens/<sid>` | Ne revoca uno |
| `POST /api/v2/directory/users/<source>/<name>/end-sessions` | Termina ogni sessione e token API di un utente esterno |

---

## Terminare tutte le sessioni insieme

Cambiare [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) termina ogni sessione e ogni token API dell'istanza all'avvio successivo. Tutti devono accedere di nuovo, e a ogni script serve un nuovo token API. Vedi [La chiave di firma](signing-key.html).
