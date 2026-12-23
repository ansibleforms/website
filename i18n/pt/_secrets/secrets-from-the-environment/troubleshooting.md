---
layout: default
title: "Resolução de problemas"
parent: "Segredos do ambiente"
nav_order: 6
translated_from: 8020a36256fc9828ddf526c5c29a19e751d6b625
---

# Resolução de problemas
{: .no_toc }

Uma variável que falta, é recusada ou não é o que espera
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: as mensagens do seed estão no registo do servidor, as de um repositório na saída do seu pull.

---

## As mensagens

A mensagem nomeia a variável ou o campo:

| Mensagem | O que fazer |
|---|---|
| `Seed file references undefined environment variables: LDAP_BIND_PASSWORD` | No seed: defina a variável onde a aplicação corre, e arranque-a de novo. Um valor vazio conta como definido |
| `it references undefined environment variables: LDAP_BIND_PASSWORD` | O mesmo, para uma entrada de um repositório: defina-a, reinicie, e faça pull de novo |
| `password must be an ${ENV} reference: a secret is never written plain in git` | Substitua o segredo em claro por uma variável, e altere esse segredo, pois o git guarda o seu histórico |
| `it references DB_PASSWORD, the server's own` | Use uma variável com outro nome: um repositório nunca lê as do próprio servidor |

---

## A variável está lá?

Estes comandos dizem se uma variável chegou ao servidor, sem mostrar o seu valor:

```bash
docker exec <container> sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
kubectl -n ansibleforms exec deployment/<name> -- sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
```

---

## O valor está definido, mas o início de sessão falha

O valor que chegou provavelmente não é o que escreveu:

| Onde está definido | O que verificar |
|---|---|
| Um `env_file` do Compose | Um `$` no valor é substituído: ponha o valor entre plicas |
| Um ficheiro para `docker run --env-file` | As aspas passam a fazer parte do valor: não as ponha |
| Um `Secret` do Kubernetes feito a partir de um ficheiro ou com `base64` | Uma quebra de linha no fim faz parte do valor: use `--from-literal`, ou `printf '%s'` em vez de `echo` |
| Em qualquer lado, depois de uma alteração | O servidor ainda tem o valor antigo: [reinicie-o](changing-a-secret.html#restarting-the-server) |
