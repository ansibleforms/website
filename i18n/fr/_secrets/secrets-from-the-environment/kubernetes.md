---
layout: default
title: "Kubernetes"
parent: "Secrets depuis l'environnement"
nav_order: 2
translated_from: c331ecb81d105ebf998b3ef53ec4f5017fd038fc
---

# Kubernetes
{: .no_toc }

Un Secret, External Secrets Operator, Sealed Secrets, SOPS ou l'injecteur Vault
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : sur Kubernetes, les variables viennent d'un `Secret`, que le pod lit avec `envFrom`. Les méthodes ci-dessous ne diffèrent que par ce qui écrit ce `Secret`.

---

## Donner le Secret au serveur

Avec le [chart Helm](../installation/kubernetes.html), listez le `Secret` dans vos values. Chacune de ses clés devient une variable du serveur :

```yaml
containers:
  server:
    extraEnvFrom:
      - secretRef:
          name: ansibleforms-seed-secrets
```

`secrets.existingSecret` est un autre paramètre : il nomme le `Secret` contenant les secrets du serveur lui-même, comme `DB_PASSWORD` et `ENCRYPTION_SECRET`. Avec un manifeste à vous, utilisez `envFrom` sur le conteneur, comme dans le [Deployment du seed de configuration](../seed/kubernetes.html).

---

## Un Secret créé à la main

La méthode la plus courte, pour un test ou une petite installation :

```bash
kubectl -n ansibleforms create secret generic ansibleforms-seed-secrets \
  --from-literal=LDAP_BIND_PASSWORD='<password>' \
  --from-literal=GIT_BOT_TOKEN='<token>'
```

---

## External Secrets Operator

L'[External Secrets Operator](https://external-secrets.io) lit votre gestionnaire de secrets et tient le `Secret` à jour. L'`ExternalSecret` ne contient aucun secret : il peut donc être conservé dans git et appliqué avec `kubectl`, Helm, Argo CD ou Flux :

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
    name: vault                    # votre connexion au gestionnaire de secrets
  target:
    name: ansibleforms-seed-secrets
  data:
    - secretKey: LDAP_BIND_PASSWORD
      remoteRef:
        key: ansibleforms/ldap
        property: password
```

---

## Sealed Secrets ou SOPS

Avec [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) ou [SOPS](https://getsops.io), le `Secret` lui-même est conservé dans git, chiffré, et déchiffré quand il est appliqué. Le serveur lit le `Secret` obtenu de la même façon.

---

## Vault Agent Injector

L'injecteur de HashiCorp Vault écrit un fichier dans le pod au lieu d'un `Secret`, et AnsibleForms lit des variables, pas des fichiers. Faites écrire à l'agent des lignes `export`, et chargez-les avant le démarrage du serveur :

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

Un mot de passe contenant un guillemet simple casse cette ligne. L'External Secrets Operator et un [coffre de secrets](../secret-stores/) n'ont pas cette limite.
