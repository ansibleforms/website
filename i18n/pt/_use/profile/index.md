---
layout: default
title: "O seu perfil"
nav_order: 7
has_children: true
has_toc: false
description: "A sua conta, preferências, notificações, palavra-passe, permissões, aprovações e tokens de API"
permalink: /profile/
translated_from: d9704a397d1d0b9e30bbd3e9813cdeb5a2ab9aff
---

# O seu perfil
{: .no_toc }

A sua conta, preferências, notificações, palavra-passe, permissões, aprovações e tokens de API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos os utilizadores: a sua própria conta, preferências, notificações, palavra-passe, permissões, aprovações e tokens de API.

Abra o seu perfil a partir do avatar no canto superior direito: **Perfil**.

---

## Abrir uma vista

O menu da esquerda lista as vistas do perfil por ordem alfabética. Cada vista tem o seu próprio endereço, pelo que pode ligar diretamente para ela:

| Vista | Endereço |
|---|---|
| Conta | `/profile/account` |
| Tokens de API | `/profile/token` |
| Aprovações | `/profile/approvals` |
| Notificações | `/profile/notifications` |
| Palavra-passe | `/profile/password` |
| Permissões | `/profile/permissions` |
| Preferências | `/profile/preferences` |

`/profile` sozinho abre a primeira vista do menu. As vistas que as suas funções não permitem ficam ocultas; o seu endereço abre antes a primeira vista. **Tokens de API** só é mostrado quando uma das suas funções tem a opção de função `allowApiTokens`, e **Notificações** só quando uma tem `showJobs`.

**Aprovações** e **Notificações** são novas na 7.12.0. **Aprovações** passa as suas aprovações a outra pessoa na sua ausência: consulte [Delegar as suas aprovações](approvals/delegating.html).

---

## Nesta secção

Cada tema está descrito na sua própria página:

| Página | O que abrange |
|---|---|
| [Conta e palavra-passe](account.html) | Com que utilizador iniciou sessão, e como alterar a palavra-passe de uma conta local |
| [Preferências](preferences.html) | Idioma, tema, datas e largura do menu |
| [Notificações](notifications.html) | Notificações no ambiente de trabalho sobre as suas tarefas, e que tarefas fazem aparecer uma |
| [Permissões](permissions.html) | O que as suas funções lhe permitem fazer |
| [Aprovações](approvals.html) | Aprovar tarefas, e passar as suas aprovações a outros na sua ausência |
| [Token de API](api-token.html) | Criar um token para scripts e agentes de IA |
