---
layout: default
title: "Resumo"
nav_order: 2
translated_from: bd6ae0aba9aeaba5df4db0ea032d76cb6611c9f4
---

# Resumo
{: .no_toc }

O que precisa de atenção, as tarefas de um período e o sistema num relance
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## O que precisa de atenção

Estas linhas aparecem no topo da página, só enquanto há algo para ver. Um clique numa delas abre a sua página, e o × fecha-as até voltar a abrir a página:

| Linha | Aparece quando |
|---|---|
| **Tarefas terminadas hoje que requerem atenção** | Uma tarefa do período terminou com um aviso |
| **Runners à espera de aprovação** | Um runner ou um builder pediu para aderir |
| **Não ligados** | Um runner ou um builder ativado não está ligado |
| **Repositório com pull falhado** | O último pull de um repositório falhou |
| **Repositório com push falhado** | O último push de um repositório falhou |
| **Disco quase cheio** | O disco da pasta de dados está cheio a 85% ou mais |
| **Verificações com aviso** | Uma verificação da página [Estado](status.html) está a âmbar; uma a vermelho tem a sua própria linha |

---

## As tarefas

A partir da 7.14.0 a página mostra o [período](./#the-period) escolhido ao lado do título, hoje quando se abre. Os seus cartões contam as tarefas previstas, em execução, em pausa e à espera de aprovação agora, e as que tiveram êxito e falharam no período. Um clique num cartão abre o seu separador na página [Tarefas](jobs.html). Na 7.13 era a própria página que listava as tarefas de hoje.

Por baixo dos cartões estão as execuções do período, num gráfico pela forma como terminaram, com o seu número, a taxa de sucesso e as falhadas. Um clique num dia do gráfico mostra só esse dia, também nos cartões e nas últimas falhas. O título leva a [Execuções de formulários](insights.html#form-runs), para o mesmo período.

---

## O sistema

Quatro cartões mostram como está a instância agora, seja qual for o período. Cada um abre a sua página:

| Cartão | O que mostra |
|---|---|
| **Runners** | Quantos estão ligados de entre os ativados, com as tarefas que executam e as que esperam por um |
| **Computação** | A CPU em uso |
| **Memória** | A memória em uso |
| **Armazenamento** | Quão cheio está o disco da pasta de dados |

---

## As últimas falhas

As últimas cinco tarefas que falharam no período, cada uma com o host em que falhou e o motivo. Um clique numa delas abre a tarefa, e o título leva a [Falhas nos hosts](insights.html#host-failures).

---

## Quão recente é

A página lê as tarefas a cada 30 segundos, e de imediato quando uma tarefa, um runner ou um repositório muda. O gráfico acompanha a cada minuto, no máximo. As verificações da página **Estado** perguntam a outros sistemas, por isso correm com menos frequência: quando a página abre, a cada 5 minutos depois disso, e com **Atualizar**.
