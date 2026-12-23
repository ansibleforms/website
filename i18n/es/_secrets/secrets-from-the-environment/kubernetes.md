---
layout: default
title: "Kubernetes"
parent: "Secretos desde el entorno"
nav_order: 2
translated_from: c331ecb81d105ebf998b3ef53ec4f5017fd038fc
---

# Kubernetes
{: .no_toc }

Un Secret, External Secrets Operator, Sealed Secrets, SOPS o el inyector de Vault
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: en Kubernetes las variables vienen de un `Secret`, que el pod lee con `envFrom`. Las formas de abajo solo se diferencian en quién escribe ese `Secret`.

---

## Dar el Secret al servidor

Con el [chart de Helm](../installation/kubernetes.html), indica el `Secret` en tus valores. Cada una de sus claves se convierte en una variable del servidor:

```yaml
containers:
  server:
    extraEnvFrom:
      - secretRef:
          name: ansibleforms-seed-secrets
```

`secrets.existingSecret` es otro ajuste: nombra el `Secret` con los secretos del propio servidor, como `DB_PASSWORD` y `ENCRYPTION_SECRET`. Con un manifiesto propio, usa `envFrom` en el contenedor, como en el [Deployment de la semilla de configuración](../seed/kubernetes.html).

---

## Un Secret creado a mano

La forma más corta, para una prueba o una instalación pequeña:

```bash
kubectl -n ansibleforms create secret generic ansibleforms-seed-secrets \
  --from-literal=LDAP_BIND_PASSWORD='<password>' \
  --from-literal=GIT_BOT_TOKEN='<token>'
```

---

## External Secrets Operator

[External Secrets Operator](https://external-secrets.io) lee tu gestor de secretos y mantiene el `Secret` al día. El `ExternalSecret` no contiene ningún secreto, así que puede estar en git y aplicarse con `kubectl`, Helm, Argo CD o Flux:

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
    name: vault                    # tu conexión con el gestor de secretos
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

Con [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) o [SOPS](https://getsops.io), el propio `Secret` se guarda en git, cifrado, y se descifra al aplicarlo. El servidor lee el `Secret` resultante de la misma forma.

---

## Vault Agent Injector

El inyector de HashiCorp Vault escribe un archivo en el pod en lugar de un `Secret`, y AnsibleForms lee variables, no archivos. Haz que el agente escriba líneas `export`, y cárgalas antes de que arranque el servidor:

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

Una contraseña con una comilla simple rompe esa línea. External Secrets Operator y un [almacén de secretos](../secret-stores/) no tienen ese límite.
