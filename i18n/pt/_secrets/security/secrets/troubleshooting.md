---
layout: default
title: "Resolução de problemas"
parent: "Chaves de cifragem"
nav_order: 4
translated_from: 0884dd258a26616ebd85c82aa661328a3f40d89b
---

# Resolução de problemas
{: .no_toc }

As mensagens no arranque, e o que fazer
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: as mensagens sobre a chave estão no registo do servidor, o do worker quando `AF_ROLE` divide o servidor. A maioria começa por `[SECURITY]`.

---

## As mensagens

Cada uma diz se algo foi alterado:

| Mensagem | O que fazer |
|---|---|
| `ENCRYPTION_SECRET is not set. Stored passwords are encrypted with the default key` | Só um aviso. [Defina uma chave](encryption-secret.html#setting-it): os segredos guardados são cifrados de novo com ela |
| `The stored secrets were encrypted with a key that is not ENCRYPTION_SECRET` | O servidor não arranca, e nada foi alterado. Defina `ENCRYPTION_SECRET_PREVIOUS` com a chave antiga, ou volte a pôr a chave antiga |
| `Could not re-encrypt the stored secrets with ENCRYPTION_SECRET, nothing was changed` | O resto da mensagem diz porquê. Os segredos ainda têm a chave antiga |
| `Re-encrypted 14 stored secrets from the default key with ENCRYPTION_SECRET` | Nada: funcionou |

---

## A chave não foi alterada, mas o servidor recusa-se a arrancar

O valor que chega ao servidor não é então o que pensa:

| O que verificar | Porquê |
|---|---|
| Aspas à volta do valor | `docker run --env-file` torna-as parte da chave |
| Um `$` no valor | O Docker Compose substitui-o: ponha o valor entre plicas |
| Uma quebra de linha no fim | Um `Secret` feito com `echo` contém uma: use `printf '%s'` |
| Outro ficheiro ou `Secret` | O contentor novo lê um diferente do anterior |

Mais sobre isto em [Segredos do ambiente](../../secrets-from-the-environment/troubleshooting.html).

---

## Todos os inícios de sessão noutros sistemas falham

O LDAP, os runners e os repositórios recusam todos a sua palavra-passe ao mesmo tempo quando um nó lê os segredos com outra chave:

- **Só num nó**: não tem o mesmo `ENCRYPTION_SECRET` que os outros.
- **Depois de um restauro**: a cópia de segurança foi feita com outra chave, consulte [Restaurá-la](backups-and-loss.html#restoring-it).
- **`Invalid key length` no registo**: a chave tem uma letra acentuada, consulte [Criar um bom segredo](encryption-secret.html#making-a-good-one).
