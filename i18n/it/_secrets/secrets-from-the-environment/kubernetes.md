---
layout: default
title: "Kubernetes"
parent: "Segreti dall'ambiente"
nav_order: 2
translated_from: c331ecb81d105ebf998b3ef53ec4f5017fd038fc
---

# Kubernetes
{: .no_toc }

Un Secret, l'External Secrets Operator, Sealed Secrets, SOPS o l'injector di Vault
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: su Kubernetes le variabili vengono da un `Secret`, che il pod legge con `envFrom`. I modi qui sotto differiscono solo in chi scrive quel `Secret`.

---

## Dare il Secret al server

Con il [chart Helm](../installation/kubernetes.html), elenca il `Secret` nei tuoi valori. Ognuna delle sue chiavi diventa una variabile del server:

```yaml
containers:
  server:
    extraEnvFrom:
      - secretRef:
          name: ansibleforms-seed-secrets
```

`secrets.existingSecret` è un'altra impostazione: nomina il `Secret` con i segreti propri del server, come `DB_PASSWORD` e `ENCRYPTION_SECRET`. Con un tuo manifest, usa `envFrom` sul container, come nel [Deployment del config seed](../seed/kubernetes.html).

---

## Un Secret creato a mano

Il modo più breve, per una prova o una piccola installazione:

```bash
kubectl -n ansibleforms create secret generic ansibleforms-seed-secrets \
  --from-literal=LDAP_BIND_PASSWORD='<password>' \
  --from-literal=GIT_BOT_TOKEN='<token>'
```

---

## External Secrets Operator

L'[External Secrets Operator](https://external-secrets.io) legge il tuo gestore di segreti e tiene aggiornato il `Secret`. L'`ExternalSecret` non contiene nessun segreto, quindi può stare in git ed essere applicato con `kubectl`, Helm, Argo CD o Flux:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: ansibleforms-seed-secrets
  namespace: ansibleforms
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: vault                    # la tua connessione al gestore di segreti
  target:
    name: ansibleforms-seed-secrets
  data:
    - secretKey: LDAP_BIND_PASSWORD
      remoteRef:
        key: ansibleforms/ldap
        property: password
```

---

## Sealed Secrets o SOPS

Con [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) o [SOPS](https://getsops.io) è il `Secret` stesso a essere tenuto in git, cifrato, e viene decifrato quando lo si applica. Il server legge il `Secret` risultante allo stesso modo.

---

## Vault Agent Injector

L'injector di HashiCorp Vault scrive nel pod un file invece di un `Secret`, e AnsibleForms legge variabili, non file. Fai scrivere all'agent delle righe `export`, e caricale prima che il server si avvii:

{% raw %}
```yaml
containers:
  server:
    podAnnotations:
      vault.hashicorp.com/agent-inject: "true"
      vault.hashicorp.com/role: ansibleforms
      vault.hashicorp.com/agent-inject-secret-env: secret/data/ansibleforms/ldap
      vault.hashicorp.com/agent-inject-template-env: |
        {{- with secret "secret/data/ansibleforms/ldap" -}}
        export LDAP_BIND_PASSWORD='{{ .Data.data.password }}'
        {{- end }}
    customCommand:
      command: ["/bin/sh", "-c"]
      args:
        - ". /vault/secrets/env && exec /usr/bin/tini -- node ./index.js"
```
{% endraw %}

Una password che contiene un apice singolo rompe quella riga. L'External Secrets Operator e un [archivio di segreti](../secret-stores/) non hanno questo limite.
