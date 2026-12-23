---
layout: default
title: "Risoluzione dei problemi"
parent: "Segreti dall'ambiente"
nav_order: 6
translated_from: 8020a36256fc9828ddf526c5c29a19e751d6b625
---

# Risoluzione dei problemi
{: .no_toc }

Una variabile che manca, che viene rifiutata o che non è quella attesa
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: i messaggi del seed sono nel log del server, quelli di un repository nell'output del suo pull.

---

## I messaggi

Il messaggio nomina la variabile o il campo:

| Messaggio | Cosa fare |
|---|---|
| `Seed file references undefined environment variables: LDAP_BIND_PASSWORD` | Nel seed: imposta la variabile dove gira l'app, e riavviala. Un valore vuoto conta come impostato |
| `it references undefined environment variables: LDAP_BIND_PASSWORD` | Lo stesso, per una voce di un repository: impostala, riavvia, e fai di nuovo il pull |
| `password must be an ${ENV} reference: a secret is never written plain in git` | Sostituisci il segreto in chiaro con una variabile, e cambia quel segreto, perché git conserva la sua cronologia |
| `it references DB_PASSWORD, the server's own` | Usa una variabile con un altro nome: un repository non legge mai quelle proprie del server |

---

## La variabile c'è?

Questi comandi dicono se una variabile è arrivata al server, senza mostrarne il valore:

```bash
docker exec <container> sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
kubectl -n ansibleforms exec deployment/<name> -- sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
```

---

## Il valore è impostato, ma l'accesso fallisce

Il valore arrivato probabilmente non è quello che hai digitato:

| Dove è impostato | Cosa verificare |
|---|---|
| Un `env_file` di Compose | Un `$` nel valore viene sostituito: metti il valore tra apici singoli |
| Un file per `docker run --env-file` | Virgolette e apici diventano parte del valore: omettili |
| Un `Secret` di Kubernetes creato da un file o con `base64` | Un a capo alla fine fa parte del valore: usa `--from-literal`, o `printf '%s'` invece di `echo` |
| Ovunque, dopo una modifica | Il server ha ancora il vecchio valore: [riavvialo](changing-a-secret.html#restarting-the-server) |
