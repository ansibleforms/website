---
layout: default
title: "Grupos locais"
parent: "Utilizadores e grupos"
nav_order: 2
translated_from: f0cae634a85840cbd926079e5c82ecf181a87d8c
---

# Grupos locais
{: .no_toc }

Adicionar um grupo, os seus utilizadores e as suas funções
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: dê as mesmas funções a vários utilizadores locais de uma vez.

---

## Adicionar um grupo

Desde a 7.8.0, **Adicionar grupo** abre o assistente **Novo grupo** em três passos: **Detalhes** (o nome e a descrição), **Utilizadores** (os utilizadores locais a colocar no grupo) e **Funções** (as funções a dar-lhe, para que os seus utilizadores as tenham). Só o nome é obrigatório. **Guardar**, no último passo, cria o grupo, depois adiciona os utilizadores e dá as funções: o que falhar é indicado numa mensagem, e o grupo mantém-se.

---

## A página de um grupo

A página de um grupo, `/settings/groups/<id>`, tem estes separadores:

| Separador | O que mostra |
|---|---|
| **Detalhes** | O nome e a descrição |
| **Utilizadores** | Os utilizadores do grupo; **Adicionar utilizador** adiciona um, o menu de uma linha ou as caixas de verificação removem um |
| **Funções** | As funções que nomeiam o grupo; **Adicionar função** dá-lhe uma, **Remover da função** retira-a |
| **Formulários** | Os formulários que essas funções abrem |

Um grupo com utilizadores não pode ser eliminado: remova primeiro os seus utilizadores. O grupo `admins` nunca pode ser eliminado nem renomeado.
