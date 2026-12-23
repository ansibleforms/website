---
layout: default
title: "A chave de assinatura"
parent: "Sessões e tokens"
nav_order: 4
translated_from: b3697637875334d93040c8ca44a03ca398ba8cc2
---

# A chave de assinatura
{: .no_toc }

A chave por trás de cada token, num nó ou em vários
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: `ACCESS_TOKEN_SECRET` assina cada sessão e cada token de API, por isso quem a tiver pode criar os seus.

---

## Defini-la

Defina [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) com um texto aleatório longo antes de a instância ser usada:

```bash
openssl rand -hex 32
```

Define-se só no ambiente: as páginas de definições nunca a mostram nem a alteram, e as cópias de segurança deixam-na de fora. Guarde uma cópia no seu gestor de segredos, ao lado do [segredo de cifragem](../security/secrets.html).

---

## Quando não está definida

O AnsibleForms cria então uma chave aleatória em cada arranque, e regista um aviso `[SECURITY]`:

- Cada reinício termina a sessão de todos.
- Todos os tokens de API deixam de funcionar no reinício, incluindo os que nunca expiram.
- Um nó com `AF_ROLE=controller` recusa-se a arrancar.

---

## Vários nós

Todos os nós do controlador precisam do mesmo `ACCESS_TOKEN_SECRET`, para que um token dado por um seja aceite pelos outros. A lista dos tokens terminados está na base de dados: um fim de sessão ou uma revogação num nó vale em todos. Consulte [Escalabilidade](../production/scaling.html).

---

## Alterá-la

1. Defina o novo valor em todos os nós da aplicação.
2. Reinicie-os.
3. Os utilizadores voltam a iniciar sessão, e os donos dos tokens de API criam novos.

Isto não toca nas palavras-passe nem nas credenciais guardadas na base de dados: essas são protegidas por `ENCRYPTION_SECRET`.
