---
layout: default
title: "Segreti dall'ambiente"
nav_order: 3
has_children: true
has_toc: false
translated_from: 7cabf1f4c40242061cf8395bfe9d30b452ad600b
---

# Segreti dall'ambiente
{: .no_toc }

Dare una password o un token al config seed o a un repository git senza scriverli lì
{: .fs-6 .fw-300 }

---

Per gli amministratori che tengono la configurazione di AnsibleForms in un file: come una `${VARIABLE}` al suo interno riceve il suo valore, su ogni piattaforma.

---

## Come funziona

Il [config seed](seed/) e i file di un [repository git](repositories/config-as-code.html) nominano un segreto invece di contenerlo. Il valore viene da una variabile d'ambiente del server:

```yaml
controller_credentials:
  - name: ldap-bind
    credential_type: ldap
    user: cn=ansibleforms,ou=services,dc=example,dc=com
    password: ${LDAP_BIND_PASSWORD}
```

Così inizia il file di un repository; nel config seed le stesse voci vanno sotto `credentials:` e il suo `items:`, vedi [Esempio](seed/example.html).

Un segreto richiede quindi due passi:

1. Scrivi `${LDAP_BIND_PASSWORD}` nel file, al posto della password.
2. Imposta `LDAP_BIND_PASSWORD` nell'ambiente del server, come mostrano le pagine qui sotto.

Le variabili si impostano dove gira l'**app**, su ogni nodo dell'app quando ce n'è più di uno. A un runner non servono.

---

## In questa sezione

Inizia dalla pagina della tua piattaforma:

| Pagina | Cosa tratta |
|---|---|
| [Variabili in un file](secrets-from-the-environment/variables-in-files.html) | Come scriverne una, e in cosa differiscono il seed e un repository |
| [Kubernetes](secrets-from-the-environment/kubernetes.html) | Un `Secret`, External Secrets, Sealed Secrets, SOPS e l'injector di Vault |
| [Docker e Podman](secrets-from-the-environment/docker-and-podman.html) | Compose, `docker run`, i secret di Podman e Swarm, o uno script |
| [Senza container](secrets-from-the-environment/without-a-container.html) | L'installazione nativa, un servizio tuo, o una shell |
| [Cambiare un segreto](secrets-from-the-environment/changing-a-secret.html) | Un nuovo valore, su ogni piattaforma |
| [Risoluzione dei problemi](secrets-from-the-environment/troubleshooting.html) | I messaggi, e come verificare che una variabile sia arrivata |

---

## Senza variabili d'ambiente

Un [archivio di segreti](secret-stores/) evita le variabili: AnsibleForms legge il segreto da HashiCorp Vault o CyberArk quando ne ha bisogno.

```yaml
controller_credentials:
  - name: production-db
    credential_type: database
    db_type: mysql
    host: db.example.com
    port: 3306
    secret_store: vault
    secret_ref: secret/forms/production-db
```

Il file indica allora dove si trova il segreto, e non una variabile. Un segreto cambiato viene usato senza riavvio, una volta trascorso il tempo di cache dell'archivio (60 secondi se non modificato). Solo l'accesso dell'archivio stesso richiede ancora una variabile, o viene digitato nell'app.
