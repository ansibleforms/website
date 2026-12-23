---
layout: default
title: "Segredos do ambiente"
nav_order: 3
has_children: true
has_toc: false
translated_from: 7cabf1f4c40242061cf8395bfe9d30b452ad600b
---

# Segredos do ambiente
{: .no_toc }

Fazer chegar uma palavra-passe ou um token ao config seed ou a um repositório git sem o escrever lá
{: .fs-6 .fw-300 }

---

Para administradores que guardam a configuração do AnsibleForms num ficheiro: como uma `${VARIABLE}` nele recebe o seu valor, em cada plataforma.

---

## Como funciona

O [config seed](seed/) e os ficheiros de um [repositório git](repositories/config-as-code.html) nomeiam um segredo em vez de o conterem. O valor vem de uma variável de ambiente do servidor:

```yaml
controller_credentials:
  - name: ldap-bind
    credential_type: ldap
    user: cn=ansibleforms,ou=services,dc=example,dc=com
    password: ${LDAP_BIND_PASSWORD}
```

É assim que começa o ficheiro de um repositório; no config seed, as mesmas entradas ficam em `credentials:` e nos seus `items:`, consulte [Exemplo](seed/example.html).

Assim, um segredo precisa de dois passos:

1. Escreva `${LDAP_BIND_PASSWORD}` no ficheiro, no lugar da palavra-passe.
2. Defina `LDAP_BIND_PASSWORD` no ambiente do servidor, como mostram as páginas abaixo.

As variáveis são definidas onde corre a **aplicação**, em cada nó da aplicação quando há vários. Um runner não precisa delas.

---

## Nesta secção

Comece pela página da sua plataforma:

| Página | O que abrange |
|---|---|
| [Variáveis num ficheiro](secrets-from-the-environment/variables-in-files.html) | Como escrever uma, e em que diferem o seed e um repositório |
| [Kubernetes](secrets-from-the-environment/kubernetes.html) | Um `Secret`, External Secrets, Sealed Secrets, SOPS e o Vault injector |
| [Docker e Podman](secrets-from-the-environment/docker-and-podman.html) | Compose, `docker run`, segredos do Podman e do Swarm, ou um script |
| [Sem contentor](secrets-from-the-environment/without-a-container.html) | A instalação nativa, um serviço seu, ou uma shell |
| [Alterar um segredo](secrets-from-the-environment/changing-a-secret.html) | Um valor novo, em cada plataforma |
| [Resolução de problemas](secrets-from-the-environment/troubleshooting.html) | As mensagens, e como verificar que uma variável chegou |

---

## Sem variáveis de ambiente

Um [cofre de segredos](secret-stores/) evita as variáveis: o AnsibleForms lê o segredo do HashiCorp Vault ou do CyberArk quando precisa dele.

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

O ficheiro nomeia então onde está o segredo, e não uma variável. Um segredo alterado é usado sem reiniciar, assim que passa o tempo de cache do cofre (60 segundos, salvo alteração). Só o acesso do próprio cofre continua a precisar de uma variável, ou é escrito na aplicação.
