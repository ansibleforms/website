---
layout: default
title: "Editar funções na aplicação"
parent: "Funções"
nav_order: 5
translated_from: 170073701a8428dd15a2deed7ea583d7c32f66e6
---

# Editar funções na aplicação
{: .no_toc }

A página Funções, o seu assistente, e quem as pode alterar
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: adicione e altere funções sem tocar num ficheiro.

As funções editam-se em **Definições > Acesso > Funções**, e uma gravação escreve-as de volta onde são lidas.

---

## Adicionar uma função

**Adicionar função** abre o assistente **Nova função**, em quatro passos desde a 7.8.0:

| Passo | O que pede |
|---|---|
| **Detalhes** | O nome, único entre as funções, e a descrição. **Seguinte** espera por um nome que nenhuma outra função tenha |
| **Permissões** | As [opções de função](../role-options.html), nos seus cinco grupos, a partir das predefinições de todos |
| **Utilizadores** | Os utilizadores que a função nomeia, cada um escolhido com **Adicionar utilizador** |
| **Grupos** | Os grupos que a função nomeia, cada um escolhido com **Adicionar grupo** |

**Guardar**, no último passo, adiciona a função e guarda as funções; quando a gravação é recusada, o assistente fica aberto e nada é adicionado. Uma linha da lista abre a página da função, com os separadores **Detalhes** (nome, descrição e permissões), **Utilizadores**, **Grupos** e **Formulários**. **Detalhes** é gravado com **Guardar**; adicionar ou remover um utilizador ou um grupo fica guardado de imediato. **Adicionar função** fica desativado enquanto as funções não puderem ser guardadas a partir da página, por exemplo quando vêm de um template ytt.

---

## Quem as pode alterar

Um utilizador com a opção de função `showSettings` altera as funções; só com `showAccessSettings`, a partir da 7.13.0, são só de leitura. Só um administrador altera quem é administrador, através da função `admin` ou de uma função com a opção `admin`, ou tira uma opção aos administradores. Nenhuma gravação pode tirar a administração, o início de sessão (`allowLogin`) ou as definições (`showSettings`) ao administrador que a faz. Uma gravação é recusada enquanto alguém detém o [bloqueio do designer](../../designer/lock.html).

---

## Com um repositório

Com um repositório para as funções, uma gravação escreve só as funções que alterou, cada uma no seu próprio ficheiro, mantendo os comentários e as outras entradas, e a alteração espera pelo **Push** do repositório. É recusada enquanto o repositório não está clonado, enquanto as suas funções são um template ytt, ou enquanto o git contém uma função que a aplicação recusa: corrija-a primeiro no git.
