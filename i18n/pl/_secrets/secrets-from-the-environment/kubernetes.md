---
layout: default
title: "Kubernetes"
parent: "Sekrety ze środowiska"
nav_order: 2
translated_from: c331ecb81d105ebf998b3ef53ec4f5017fd038fc
---

# Kubernetes
{: .no_toc }

Secret, External Secrets Operator, Sealed Secrets, SOPS lub injector Vault
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: na Kubernetes zmienne pochodzą z obiektu `Secret`, który pod odczytuje przez `envFrom`. Poniższe sposoby różnią się tylko tym, kto zapisuje ten `Secret`.

---

## Przekaż Secret serwerowi

Z [chartem Helm](../installation/kubernetes.html) wymień `Secret` w swoich wartościach. Każdy z jego kluczy staje się zmienną serwera:

```yaml
containers:
  server:
    extraEnvFrom:
      - secretRef:
          name: ansibleforms-seed-secrets
```

`secrets.existingSecret` to inne ustawienie: wskazuje `Secret` z własnymi sekretami serwera, takimi jak `DB_PASSWORD` i `ENCRYPTION_SECRET`. We własnym manifeście użyj `envFrom` w kontenerze, jak w [Deployment config seeda](../seed/kubernetes.html).

---

## Secret utworzony ręcznie

Najkrótszy sposób, na test lub małą instalację:

```bash
kubectl -n ansibleforms create secret generic ansibleforms-seed-secrets \
  --from-literal=LDAP_BIND_PASSWORD='<password>' \
  --from-literal=GIT_BOT_TOKEN='<token>'
```

---

## External Secrets Operator

[External Secrets Operator](https://external-secrets.io) odczytuje twój menedżer sekretów i utrzymuje `Secret` w aktualnym stanie. `ExternalSecret` nie zawiera sekretu, więc może być w git i być stosowany przez `kubectl`, Helm, Argo CD lub Flux:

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
    name: vault                    # twoje połączenie z menedżerem sekretów
  target:
    name: ansibleforms-seed-secrets
  data:
    - secretKey: LDAP_BIND_PASSWORD
      remoteRef:
        key: ansibleforms/ldap
        property: password
```

---

## Sealed Secrets lub SOPS

Z [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) lub [SOPS](https://getsops.io) sam `Secret` jest przechowywany w git, zaszyfrowany, i odszyfrowywany przy stosowaniu. Serwer odczytuje powstały `Secret` w ten sam sposób.

---

## Vault Agent Injector

Injector HashiCorp Vault zapisuje w podzie plik zamiast obiektu `Secret`, a AnsibleForms czyta zmienne, nie pliki. Niech agent zapisze wiersze `export`, a ty wczytaj je przed startem serwera:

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

Hasło z apostrofem psuje ten wiersz. External Secrets Operator i [magazyn sekretów](../secret-stores/) nie mają takiego ograniczenia.
