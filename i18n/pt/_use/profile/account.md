---
layout: default
title: Conta
parent: O seu perfil
nav_order: 1
translated_from: f70bede1728efd0d7cc26efcef2d4ff341ef5ca6
---

# Conta
{: .no_toc }

Com que utilizador iniciou sessão
{: .fs-6 .fw-300 }

---

A vista Conta mostra com que utilizador iniciou sessão e o que determina o seu acesso. A partir da 7.12.0 tem três separadores, cada um uma tabela só de leitura como a sua lista em **Definições > Acesso**, que só o mostra a si:

- **Utilizador**: a sua linha da lista de utilizadores, com o nome de utilizador, a origem (conta local, LDAP, Microsoft Entra ID ou OpenID Connect), o email e o último início de sessão.
- **Grupos**: os grupos que vêm com o seu início de sessão, como `local/admins` ou `ldap/Domain Admins`.
- **Funções**: as [funções](../repositories/roles.html) que correspondem a esses grupos e ao seu utilizador. Determinam que formulários vê e que opções tem.

Cada separador tem o seu próprio endereço (`/profile/account/groups`, `/profile/account/roles`) e a sua própria pesquisa, colunas e exportação, como qualquer lista. Antes da 7.12.0 a vista era um cartão de linhas.
