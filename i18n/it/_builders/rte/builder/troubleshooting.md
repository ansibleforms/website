---
layout: default
title: "Risoluzione dei problemi"
parent: "Builder AnsibleForms"
nav_order: 6
translated_from: 9d17a2672db9f0bc5f2d01b436c45924c206af56
---

# Risoluzione dei problemi
{: .no_toc }

Cosa significano i messaggi del builder, e cosa verificare
{: .fs-6 .fw-300 }

---

Per gli amministratori il cui builder non si avvia, non si unisce o non invia le immagini.

Il log del builder dice perché non può avviarsi o unirsi; gli errori di una build sono nel log del suo job.

| Cosa vedi | Cosa verificare |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Eseguilo con le due opzioni di sicurezza, o imposta `BUILDKIT_HOST`. Con Podman rootless, aggiungi `--user 0 --privileged` |
| `violates PodSecurity`, nessun pod si avvia | Il suo namespace non è al livello **privileged**: etichettalo, o imposta `builder.buildkitHost` |
| Una chiamata rifiutata con 401 | Il suo `RTE_NAME` o `RTE_TOKEN` non sono il nome del builder e il token della sua credenziale, o il token di adesione è esaurito, scaduto o revocato |
| Una chiamata rifiutata con 409 | Un runner, non un builder, ha il suo nome: imposta un altro `RTE_NAME` |
| `waiting for an admin to approve it` | Approvalo in **Impostazioni > Connessioni > Builder** |
| **Build** dice `No builder is online` | Avvia un builder, approvalo e attivalo in **Impostazioni > Connessioni > Builder** |
| `cannot build linux/arm64`, o `linux/amd64` | L'host non ha QEMU per l'altra architettura: vedi [amd64 e arm64](architectures.html) |
| Una build attende con `Waiting for a free slot` | Il builder esegue tutte le build che può: alza **Build simultanee max** nella sua scheda **Impostazioni**, o aggiungi un builder |
| Un push dice `unauthorized` | L'utente, la password o il token della credenziale del registro: **Testa connessione** sul registro li verifica |
| Un push dice `x509: certificate signed by unknown authority` | Il registro ha un certificato autofirmato: disattiva la sua **Verifica TLS** |
| `server gave HTTP response to HTTPS client` | Il registro risponde in http semplice: un registro si raggiunge solo in https |
| **Build** dice `The registry '<name>' is disabled` | Il registro è disattivato: attivalo in **Connessioni > Registri** |
| `the signing key does not open with its password` | La password della credenziale della chiave di firma non è quella della chiave; l'immagine è inviata, non firmata |
