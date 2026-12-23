---
layout: default
title: "Sem contentor"
parent: "Segredos do ambiente"
nav_order: 4
translated_from: b467281525878a3c52b54d2c8228a67c18346e6b
---

# Sem contentor
{: .no_toc }

A instalação nativa, um serviço seu, ou uma shell
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: um servidor que corre como um processo próprio recebe as suas variáveis do seu serviço, ou da shell que o arranca.

---

## A instalação nativa

A [instalação nativa](../installation/native.html) corre a aplicação como um serviço systemd com as definições de `app.env`. Acrescente lá as variáveis e reinicie o serviço:

```bash
sudo systemctl restart ansibleforms
```

---

## Um serviço seu

Numa unit escrita por si, guarde os segredos num ficheiro que só o root possa ler:

```ini
[Service]
EnvironmentFile=/etc/ansibleforms/secrets.env
```

---

## A partir de uma shell

Quando arranca o servidor [a partir do código-fonte](../installation/from-source.html), exporte primeiro a variável:

```bash
export LDAP_BIND_PASSWORD='<password>'
npm start
```
