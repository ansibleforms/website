---
layout: default
title: "Funções"
nav_order: 4
has_children: true
has_toc: false
redirect_from:
  - /config/roles.html
translated_from: 2cdda9447ad48e93cfc1ee81813f99b13d4ea1e4
---

# Funções
{: .no_toc }

Que formulários os utilizadores veem, e o que podem fazer na aplicação
{: .fs-6 .fw-300 }

---

Para administradores: as funções dizem quem pode iniciar sessão, que formulários cada utilizador vê e executa, e o que mais pode fazer na aplicação.

---

## Como funcionam as funções

Uma função nomeia utilizadores e grupos, e todos os que nomeia recebem o que ela dá. Um formulário lista as funções que o podem executar no seu `roles`.

```yaml
controller_roles:
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators          # quem recebe a função
    options:
      allowJobRelaunch: true     # o que lhes permite fazer
```

| Pergunta | Onde está a resposta |
|---|---|
| Que formulários vê um utilizador? | Os que listam uma das suas funções, consulte [Formulários](../forms/) |
| Que mais pode fazer na aplicação? | As `options` da função: [Opções de função](role-options.html) |
| E se um utilizador tiver várias funções? | Vê os formulários de todas elas; uma opção que uma delas desliga fica desligada: [Como se combinam várias funções](role-options.html#how-several-roles-combine) |
| E se nenhuma função nomear um utilizador? | Tem na mesma a [função `default`](roles/admin-and-default.html#the-default-role), como qualquer utilizador com sessão iniciada |

---

## Nesta secção

Cada tema tem a sua própria página:

| Página | O que abrange |
|---|---|
| [Quem recebe uma função](roles/members.html) | Nomear utilizadores e grupos, locais ou externos, numa função |
| [As funções admin e default](roles/admin-and-default.html) | As duas funções que existem sempre |
| [Campos de uma função](roles/fields.html) | Tudo o que uma função pode conter |
| [Opções de função](role-options.html) | O que uma função deixa os seus membros fazer, e como se combinam várias funções |
| [Editar funções na aplicação](roles/editing.html) | A página Funções, o seu assistente, e quem as pode alterar |
| [Onde se guardam as funções](roles/files.html) | Num repositório git, ou numa pasta local |
