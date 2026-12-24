---
layout: default
title: "Aviso legal"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /disclaimer/general.html
permalink: /disclaimer.html
translated_from: f577fad02296fb204a6059b8318d6bff776d9bf4
---

# Aviso legal
{: .no_toc }

Condições que cada utilizador aceita uma vez antes de usar a aplicação, registadas com quem aceitou que versão e quando
{: .fs-6 .fw-300 }

---

Para administradores: peça a todos os utilizadores que aceitem condições de utilização, em **Definições > Acesso > Aviso legal**, com a opção de função `showSettings` ou, a partir da 7.13.0, `showAccessSettings`.

---

## Como funciona

Um aviso legal é um título, um texto e uma caixa de verificação, guardados em versões numeradas:

1. [Adiciona uma versão](disclaimer/versions.html#adding-a-version) com o seu texto. Ainda ninguém a vê.
2. [Ativa-a](disclaimer/versions.html#enabling-a-version). No máximo, uma versão está ativada: a que os utilizadores aceitam.
3. Cada utilizador [aceita-a uma vez](disclaimer/what-users-see.html), depois de iniciar sessão, e até lá a aplicação não faz mais nada por ele.
4. Cada [aceitação](disclaimer/acceptances.html) fica registada: quem, que versão, quando e a partir de onde.

Sem nenhuma versão ativada, não se pede nada a ninguém.

---

## Nesta secção

Cada tema tem a sua própria página:

| Página | O que abrange |
|---|---|
| [O que os utilizadores veem](disclaimer/what-users-see.html) | A caixa de diálogo, quando volta a aparecer, e o que a API responde até lá |
| [Versões](disclaimer/versions.html) | Adicionar, ativar, alterar e eliminar uma versão |
| [Aceitações](disclaimer/acceptances.html) | Quem aceitou, e pedir de novo a alguns utilizadores |
| [No git](disclaimer/in-git.html) | Guardar as versões num repositório ou no seed |

A partir da 7.3.0, a página lista todas as versões, e cada versão tem uma página própria. Até à 7.2, tinha em vez disso três separadores (**Geral**, **Versões** e **Aceitações**); a atualização mantém todas as versões.
