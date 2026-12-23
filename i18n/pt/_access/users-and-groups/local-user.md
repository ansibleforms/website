---
layout: default
title: "Utilizadores locais"
parent: "Utilizadores e grupos"
nav_order: 1
redirect_from:
  - /users-and-groups/several-groups.html
translated_from: 31fa39f025b29f151d306796cc7c86582222942f
---

# Utilizadores locais
{: .no_toc }

Adicionar um utilizador, a sua página e os seus grupos
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: os utilizadores que iniciam sessão com uma palavra-passe guardada no AnsibleForms.

---

## Adicionar um utilizador

**Adicionar utilizador** abre o assistente **Novo utilizador** em quatro passos:

| Passo | O que pede |
|---|---|
| **Utilizador** | O nome de utilizador, a descrição e o email; só o nome de utilizador é obrigatório |
| **Palavra-passe** | A palavra-passe, escrita duas vezes: **Seguinte** espera até que ambas sejam iguais. Consulte as [regras de uma palavra-passe](../security/hardening.html#sign-in-limits-and-passwords) |
| **Grupo** | O grupo local a que o utilizador pertence, e que lhe dá as funções do grupo |
| **Funções** | As funções dadas ao próprio utilizador, cada uma escolhida com **Adicionar função**; nenhuma é necessária |

O passo **Funções** e a palavra-passe escrita duas vezes são novos na 7.8.0. **Guardar**, no último passo, cria o utilizador e depois dá-lhe as funções escolhidas: uma função que não lhe pôde ser dada é indicada numa mensagem, e o utilizador é criado na mesma.

---

## A página de um utilizador

A página de um utilizador, `/settings/users/<id>`, tem estes separadores:

| Separador | O que mostra |
|---|---|
| **Detalhes** | O interruptor **Permitir início de sessão**, o nome de utilizador, a descrição, o email e, a partir da 7.3.0, o **Último início de sessão** |
| **Grupos** | Os grupos a que o utilizador pertence |
| **Funções** | As funções que o utilizador tem, e o que dá cada uma: **Diretamente**, **Através de** um grupo, ou **Todos**. **Adicionar função** dá uma ao próprio utilizador, **Remover da função** retira-a |
| **Formulários** | Os formulários que essas funções abrem |
| **Tarefas** | As tarefas que o utilizador lançou, as mais recentes primeiro |
| **Tarefas guardadas** | Os valores de formulário que o utilizador guardou para voltar a executar |
| **Agendamentos** | As tarefas que o utilizador planeou com Executar mais tarde |
| **Atividade** | O que o registo de auditoria registou que o utilizador fez |
| **Tokens de API** | Os tokens de API do utilizador, com quando cada um foi criado, quando expira e quando foi usado pela última vez; **Revogar** termina um de imediato |

A partir da 7.3.0, os inícios de sessão de um utilizador local são registados, como já eram os de um utilizador LDAP ou SSO: **Último início de sessão** mostra o mais recente, e a lista de utilizadores tem uma coluna ordenável **Último início de sessão** para todas as origens, por isso uma conta que ninguém usa salta à vista. Um início de sessão recusado não é registado, e um utilizador local que não iniciou sessão desde a atualização mostra `–`.

**Alterar palavra-passe** e **Eliminar** estão no canto superior direito. O que alterar em **Detalhes**, incluindo o interruptor **Permitir início de sessão**, é gravado com **Guardar**. O nome de utilizador continua a ser aquele com que o utilizador foi criado, e o utilizador `admin` nunca pode ser eliminado.

---

## Vários grupos

Um utilizador local pode pertencer a vários grupos, e recebe as funções de todos eles: as funções nomeiam um grupo como `local/<group>`.

No separador **Grupos**, **Adicionar grupo** adiciona o utilizador a outro grupo, e o menu de uma linha ou as caixas de verificação removem um. Um utilizador mantém pelo menos um grupo. A lista de utilizadores tem **Adicionar a um grupo** no menu de cada linha para o mesmo efeito.
