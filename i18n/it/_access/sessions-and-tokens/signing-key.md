---
layout: default
title: "La chiave di firma"
parent: "Sessioni e token"
nav_order: 4
translated_from: b3697637875334d93040c8ca44a03ca398ba8cc2
---

# La chiave di firma
{: .no_toc }

La chiave dietro ogni token, su uno o più nodi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: `ACCESS_TOKEN_SECRET` firma ogni sessione e ogni token API, quindi chi lo possiede può crearsene di propri.

---

## Impostarla

Imposta [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) con un testo casuale lungo prima che l'istanza venga usata:

```bash
openssl rand -hex 32
```

Si imposta solo nell'ambiente: le pagine delle impostazioni non lo mostrano né lo cambiano mai, e i backup lo escludono. Conservane una copia nel tuo gestore di segreti, accanto al [segreto di cifratura](../security/secrets.html).

---

## Quando non è impostata

AnsibleForms crea allora una chiave casuale a ogni avvio, e registra nel log un avviso `[SECURITY]`:

- Ogni riavvio disconnette tutti.
- Ogni token API smette di funzionare al riavvio, compresi quelli che non scadono mai.
- Un nodo con `AF_ROLE=controller` si rifiuta di avviarsi.

---

## Più nodi

Ogni nodo del controller ha bisogno dello stesso `ACCESS_TOKEN_SECRET`, così che un token emesso da uno venga accettato dagli altri. La lista dei token terminati è nel database: una disconnessione o una revoca su un nodo vale su tutti. Vedi [Scalabilità](../production/scaling.html).

---

## Cambiarla

1. Imposta il nuovo valore su ogni nodo dell'app.
2. Riavviali.
3. Gli utenti accedono di nuovo, e i proprietari di token API ne creano di nuovi.

Non tocca le password e le credenziali salvate nel database: quelle le protegge `ENCRYPTION_SECRET`.
