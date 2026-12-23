---
layout: default
title: "Conta e palavra-passe"
parent: "O seu perfil"
nav_order: 1
redirect_from:
  - /profile/password.html
translated_from: ab3c7e87b08637f36762e4741aa481ed45ae19be
---

# Conta e palavra-passe
{: .no_toc }

Com que utilizador iniciou sessão, e como alterar a palavra-passe de uma conta local
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos os utilizadores: as vistas **Conta** e **Palavra-passe** do seu [perfil](./).

---

## Conta

A vista Conta mostra com que utilizador iniciou sessão e o que determina o seu acesso. A partir da 7.12.0 tem três separadores, cada um uma tabela como a sua lista em **Definições > Acesso**, que só o mostra a si:

- **Utilizador**: a sua linha da lista de utilizadores, com o seu nome de utilizador, a sua origem (uma conta local, LDAP, Microsoft Entra ID ou OpenID Connect), email e último início de sessão. Um clique nela abre a sua própria página, onde altera a sua descrição e, numa conta local, o email para onde o AnsibleForms envia as suas mensagens. O email de uma conta LDAP, Entra ID ou OpenID Connect vem do seu diretório em cada início de sessão.
- **Grupos**: os grupos que vêm com o seu início de sessão, como `local/admins` ou `ldap/Domain Admins`.
- **Funções**: as [funções](../repositories/roles.html) que correspondem a esses grupos e ao seu utilizador. Determinam que formulários vê e que opções tem.

Cada separador tem o seu próprio endereço (`/profile/account/groups`, `/profile/account/roles`) e a sua própria pesquisa, colunas e exportação, como qualquer lista. Antes da 7.12.0 a vista era um cartão de linhas.

---

## Palavra-passe

Introduza a sua palavra-passe atual e a nova duas vezes, e clique em **Alterar palavra-passe**. Isto termina todas as suas sessões, por isso inicia sessão de novo com a palavra-passe nova.

As contas LDAP, Entra ID e OpenID Connect alteram antes a sua palavra-passe junto desse fornecedor.
