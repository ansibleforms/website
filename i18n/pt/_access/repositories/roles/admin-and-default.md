---
layout: default
title: "As funções admin e default"
parent: "Funções"
nav_order: 2
translated_from: 4883dd859e8747ec73cb9744254e9de5de555c0a
---

# As funções admin e default
{: .no_toc }

As duas funções que existem sempre
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: quem tem tudo, e o que todos recebem.

Cada conjunto de funções tem uma função `admin` e uma função `default`, e a página de funções mostra ambas como **Obrigatório**: uma gravação sem uma delas é recusada.

---

## A função admin

Os membros de `admin` são administradores: todos os formulários, o designer, as definições e os utilizadores. Uma função com outro nome também torna os seus membros administradores com a [opção `admin`](../role-options.html), assim uma equipa mantém a sua própria nomenclatura (`platformAdmins`, `infra_admins`). Quando as funções não podem ser lidas de todo, os membros de `local/admins` continuam a receber a função `admin`, para poderem iniciar sessão e corrigi-las.

---

## A função default

Todos os utilizadores com sessão iniciada têm a função `default`, por isso um formulário com `roles: [default]` está aberto a todos os que podem iniciar sessão. Não há acesso anónimo: ninguém recebe esta função sem iniciar sessão. Não nomeia grupos nem utilizadores, já que se aplica a todos, nem pode definir a opção `admin` ou limitar as credenciais, os cofres de segredos ou os runners. As suas `options` são as predefinições de todos, tal como descrito em [Opções de função](../role-options.html).

---

## O seu nome antigo, public

`default` chamava-se `public` antes da 7.0.0, e o nome antigo continua a funcionar:

- **Num formulário**, `roles: [public]` continua a corresponder a todos os utilizadores, sem alterações nos repositórios.
- **Na configuração base**, uma função chamada `public` é renomeada `default` ao carregar, com cópia prévia.
- **Num ficheiro de funções**, a que está na pasta local muda de nome no próprio ficheiro. A que está num repositório é servida como `default`, com um aviso no registo, até lhe mudar o nome no git.
- **Num template ytt**, a função só é renomeada no que ele produz, com um aviso; a 8.0 recusa aí `public`.

Um conjunto de funções com uma função `default` e uma função `public` é recusado, porque são a mesma função.
