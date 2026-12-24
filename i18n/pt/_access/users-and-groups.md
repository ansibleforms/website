---
layout: default
title: "Utilizadores e grupos"
nav_order: 3
has_children: true
has_toc: false
permalink: /users-and-groups.html
translated_from: c15f20cd26a116941913f8a9f532b25fb25d9503
---

# Utilizadores e grupos
{: .no_toc }

Os utilizadores e grupos locais, os de LDAP e de início de sessão único ao lado deles, e bloquear um início de sessão
{: .fs-6 .fw-300 }

---

Para administradores: gira quem pode iniciar sessão em **Definições > Acesso > Utilizadores** e **Grupos**, com a opção de função `showSettings`. A partir da 7.13.0 basta a [opção](repositories/role-options.html) `showAccessSettings`, para as contas e os grupos que não têm mais direitos do que os seus.

O administrador integrado, a ordem de início de sessão e o mapeamento para funções das contas locais estão em [Contas locais](authentication/local.html).

---

## As listas

As listas **Utilizadores** e **Grupos** mostram os utilizadores e grupos locais e, ao lado deles, os de LDAP e de início de sessão único. Um utilizador ou grupo de LDAP, Entra ID ou OIDC aparece na lista depois de ter iniciado sessão (ou de ter sido visto num início de sessão), ou quando uma função o nomeia. A coluna **Origem** diz de onde vem cada um: Local, LDAP, Microsoft Entra ID ou OIDC. A partir da 7.3.0, a lista **Utilizadores** tem também uma coluna **Último início de sessão**, que diz quando cada utilizador iniciou sessão pela última vez.

Uma linha abre a página do seu utilizador ou grupo. **Adicionar utilizador** e **Adicionar grupo** criam um local. A partir da 7.8.0, os utilizadores e grupos locais também podem ser guardados num repositório git, consulte [Configuração como código](repositories/config-types.html#users-and-groups).

---

## Nesta secção

Cada tema tem a sua própria página:

| Página | O que abrange |
|---|---|
| [Utilizadores locais](users-and-groups/local-user.html) | Adicionar um utilizador, a sua página e os seus grupos |
| [Grupos locais](users-and-groups/local-group.html) | Adicionar um grupo, os seus utilizadores e as suas funções |
| [Utilizadores e grupos externos](users-and-groups/external.html) | Os utilizadores e grupos de LDAP, Entra ID e OIDC |
| [Bloquear um início de sessão](users-and-groups/blocking-a-sign-in.html) | Impedir a entrada de um utilizador sem eliminar nada |
| [Contas que dão administração](users-and-groups/admin-accounts.html) | Os utilizadores e grupos que só um administrador pode alterar |
