---
layout: default
title: "O que os utilizadores veem"
parent: "Aviso legal"
nav_order: 1
translated_from: f0d26642fb81d856bdeb0bcbf1ecef246d679254
---

# O que os utilizadores veem
{: .no_toc }

A caixa de diálogo, quando volta a aparecer, e o que a API responde até lá
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: o que um aviso legal ativado muda para os utilizadores e para os scripts.

---

## A caixa de diálogo

Com uma versão ativada, todos os utilizadores que iniciam sessão recebem-na numa caixa de diálogo antes de qualquer outra coisa, admins incluídos:

1. Leem o seu título e o seu texto.
2. Marcam a caixa de verificação e clicam em **Aceitar**. **Recusar**, a vermelho, termina-lhes a sessão.

A partir da 7.3.0, a página por trás da caixa de diálogo fica desfocada até responderem.

---

## Quando se pede de novo aos utilizadores

Um utilizador aceita cada versão uma vez, por isso o início de sessão seguinte não volta a pedir. Estas ações voltam a pedir:

| O que um administrador faz | A quem se pede de novo |
|---|---|
| Ativa [outra versão](versions.html#enabling-a-version) | Todos os utilizadores que não aceitaram essa |
| Guarda um [texto alterado](versions.html#changing-the-text) com **Pedir de novo a todos** | Todos os utilizadores |
| Usa [**Pedir novamente**](acceptances.html#asking-users-again) em aceitações | Esses utilizadores |

A caixa de diálogo aparece-lhes na página ou ação seguinte, sem iniciarem sessão de novo.

---

## O que a API responde

Até o utilizador aceitar, a API responde às chamadas da sua sessão com o estado `403` e o código `disclaimer_required`. Três coisas continuam a funcionar:

- `/api/v2/disclaimer`, para o ler, aceitar ou recusar.
- `/api/v2/profile`, o perfil do próprio utilizador.
- Os eventos em direto que o navegador segue.

A um [token de API](../profile/api-token.html) nunca se pede, pois um script não tem ninguém para clicar.
