---
layout: default
title: "Versões"
parent: "Aviso legal"
nav_order: 2
translated_from: 66d7c98c1172f84b9672c6ce1d9c295b3d5338e7
---

# Versões
{: .no_toc }

Adicionar, ativar, alterar e eliminar uma versão do aviso legal
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: cada versão guarda um texto tal como foi aceite, para que se saiba sempre o que um utilizador aceitou.

---

## A lista de versões

A partir da 7.3.0, **Definições > Acesso > Aviso legal** lista as versões, a mais recente primeiro:

| Coluna | Significado |
|---|---|
| **Ativada** | Se esta é a versão que os utilizadores aceitam; no máximo uma está ativada |
| **Versão** | O seu número, contado a partir de 1 |
| **Título** | O título da sua caixa de diálogo |
| **Publicado por** | Quem a adicionou |
| **Publicado** | Quando |
| **Aceitações** | Quantos utilizadores a aceitaram |

Um clique numa linha, ou **Editar** no menu da sua linha, abre a [página da versão](#a-versions-page). O menu tem também **Ativar** ou **Desativar**, e **Eliminar**.

---

## Adicionar uma versão

**Adicionar aviso** abre uma caixa de diálogo para uma versão nova, com o número seguinte, que não fica ativada até a ativar:

| Campo | Significado |
|---|---|
| **Título** | O título da caixa de diálogo, como Termos de utilização, com 200 caracteres no máximo |
| **Texto** | Aquilo com que os utilizadores concordam, no máximo 20000 caracteres. Texto simples: as quebras de linha são mantidas |
| **Caixa** | O que os utilizadores marcam antes de poderem aceitar, de início "Li e aceito estes termos.", com 200 caracteres no máximo |

Os três são obrigatórios. A versão ativada até então continua a ser a que os utilizadores aceitam, por isso um texto novo pode ser preparado com antecedência.

---

## A página de uma versão

A partir da 7.3.0, cada versão tem uma página própria, com dois separadores:

| Separador | O que contém |
|---|---|
| **Detalhes** | O título, o texto, a etiqueta da caixa de verificação e o interruptor **Ativada**, todos gravados com **Guardar** |
| **Aceitações** | Quem aceitou esta versão, consulte [Aceitações](acceptances.html) |

**Pré-visualizar** mostra a caixa de diálogo tal como os utilizadores a verão, com as suas alterações antes de serem guardadas. A caixa de pesquisa acima dos separadores pesquisa em ambos ao mesmo tempo: os campos em **Detalhes** e as linhas em **Aceitações**.

---

## Ativar uma versão

**Ativar** no menu de uma linha, ou o interruptor **Ativada** na página da versão, faz dessa versão a que os utilizadores aceitam e desliga as outras.

Aos utilizadores que já aceitaram essa versão não se pede de novo, por isso uma versão anterior pode voltar a ser ativada sem pedir a todos.

**Desativar** na versão ativada desliga o aviso legal até uma versão voltar a ser ativada; as versões e as aceitações ficam.

---

## Alterar o texto

**Guardar** num título, texto ou texto da caixa alterado que os utilizadores já aceitaram pergunta **Pedir de novo a todos?**:

| Resposta | O que acontece |
|---|---|
| **Pedir de novo a todos** | As aceitações desta versão são apagadas, e todos os utilizadores a aceitam de novo |
| **Manter como correção** | O texto é reescrito, por exemplo por causa de uma gralha, e as aceitações continuam a contar: ninguém é solicitado de novo |

Uma versão que ainda ninguém aceitou é guardada sem perguntar.

As duas respostas substituem o texto com que os utilizadores concordaram. Quando precisar de o manter, e de saber quem o aceitou, [adicione uma nova versão](#adding-a-version) e ative essa.

---

## Eliminar uma versão

**Eliminar**, no menu da linha ou na página da versão, remove a versão **e o registo de quem a aceitou**. Eliminar a versão ativada desliga o aviso legal.

Para deixar de pedir aos utilizadores mas manter o registo, desative antes a versão.
