---
layout: default
title: "HashiCorp Vault"
parent: "Cofres de segredos"
nav_order: 1
translated_from: 85824eff7861511d5f700d2f7ed6f1201bb6fa6b
---

# HashiCorp Vault
{: .no_toc }

Ler e escrever credenciais no HashiCorp Vault KV, ler segredos dinâmicos
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Campos do cofre

Além dos [campos que todos os cofres têm](./#adding-a-store), um cofre HashiCorp Vault tem estes campos:

| Campo | Significado |
|---|---|
| Credencial | Uma credencial **HashiCorp Vault** de [Ligações > Credenciais](../credentials.html): o endereço do Vault, as suas definições de TLS, e o token como palavra-passe, com acesso de leitura aos caminhos que as suas credenciais usam. **Adicionar credencial** cria uma desse tipo. O AnsibleForms não renova o token. |
| Namespace | O namespace do Vault Enterprise, enviado como `X-Vault-Namespace`. Aparece quando **Vault Enterprise** está ligado, no passo **Tipo**, que não pode ser alterado depois de o cofre ser criado. |
| Versão KV | `2` (predefinição) ou `1`. |
| Mount predefinido | Usado para uma referência sem barra, ex. `myapp` passa a `secret/data/myapp`. |

A referência do segredo é o caminho, ex. `secret/myapp/prod`. Para KV v2, o segmento `/data/` é inserido quando o omite.

---

## Escrever credenciais

Desde 7.6.0, o utilizador e a palavra-passe de uma credencial podem ser escritos no Vault ao **Guardar** (consulte [Escrever credenciais](./#writing-credentials)).

Ligue **Permitir escrita** nas **Opções** do cofre, e indique onde pode escrever:

| Campo | Significado |
|---|---|
| Permitir escrita | Permite a uma credencial escrever o seu utilizador e a sua palavra-passe neste cofre com **Guardar**. Ligado em **Adicionar cofre de segredos** a partir da 7.8.0; desligado num cofre criado antes, ou pelo config seed ou pela API, até o ligar. |
| Prefixo de escrita | O caminho onde, ou sob o qual, as credenciais são escritas, p. ex. `secret/ansibleforms`. Uma montagem sozinha, p. ex. `secret`, permite toda a montagem. Obrigatório com a escrita ligada. |

O segredo é escrito como `username` e `password`, em KV v2 ou v1 conforme a **Versão KV** do cofre; as outras chaves de um segredo que já lá exista são mantidas. O token precisa das capacidades read, create e update sob o prefixo; read verifica se já lá existe um segredo. Para KV v2 e o prefixo `secret/ansibleforms`:

```hcl
path "secret/data/ansibleforms/*" {
  capabilities = ["read", "create", "update"]
}
```

O caminho de um motor de segredos dinâmicos, p. ex. `database/creds/readonly`, nunca é escrito: é o Vault que cria essas credenciais.

---

## Credenciais dinâmicas de base de dados

Uma referência da forma `<mount>/creds/<role>`, ex. `database/creds/readonly`, lê de um motor de segredos dinâmicos como o motor de base de dados do Vault. O Vault cria então uma nova conta de base de dados em cada leitura, válida durante a lease.

- O AnsibleForms pergunta ao Vault que motor serve o mount, e lê um mount KV como KV. Quando o token não o pode ver, nomeie os mounts dinâmicos nas **Opções extra (JSON)** do cofre, p. ex. `{ "dynamic_mounts": ["database"] }`: só esses são então lidos desta forma.
- Uma conta é reutilizada durante 80% da sua lease, não o tempo de cache; com cache `0`, cada consulta lê uma nova.
- O Vault só devolve um utilizador e uma palavra-passe: coloque o resto da ligação na linha da credencial.
- A lease nunca é revogada antecipadamente; a conta expira quando o Vault termina a lease.
