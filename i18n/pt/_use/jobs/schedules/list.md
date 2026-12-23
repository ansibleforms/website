---
layout: default
title: "A página de agendamentos"
parent: "Agendamentos"
nav_order: 2
translated_from: d70617aa49be61ec3f27e6c22414ae83d41da6dd
---

# A página de agendamentos
{: .no_toc }

Todos os agendamentos numa só lista, e a página de cada um
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para utilizadores com `allowScheduledJobs`: encontrar, alterar, executar e desligar os agendamentos.

---

## A lista de agendamentos

**Tarefas > Agendados** lista todos os agendamentos e precisa de `allowScheduledJobs`; uma linha abre a página própria do agendamento.

| Coluna | Mostra |
|---|---|
| **Ativado** | Se o agendamento corre segundo a sua própria temporização |
| **Nome** e **Formulário** | O agendamento, e o formulário que executa |
| **Agendamento** | A sua temporização em linguagem corrente, como *At 02:00 AM*; passe o rato por cima para ver o cron ou a própria regra |
| **Última execução** | Quando executou pela última vez |
| **Próxima execução** | Quando executa a seguir, um traço quando não tem execução pela frente |
| **Estado** | O seu último lançamento: se iniciou uma tarefa, ou **A iniciar…** enquanto lança uma |

A coluna **Agendamento** indica um agendamento único como **Execução única**. Uma rrule que a linguagem corrente não consegue descrever é mostrada tal como está. O menu de cada linha oferece:

| Ação | O que faz |
|---|---|
| **Editar** | Abre a página do agendamento |
| **Executar agora** | Executa o agendamento agora, sem esperar pela sua temporização |
| **Ativar** ou **Desativar** | Liga ou desliga o agendamento, conforme o caso, como mostra a sua coluna **Ativado** |
| **Eliminar** | Remove o agendamento; deixa de correr de imediato |

**Novo agendamento** cria um de raiz, em três passos: **Detalhes** (o seu **Nome**, **Descrição** e **Formulário**), **Agendamento** (a sua temporização e o seu fim) e **Extra vars**. **Extra vars** é YAML sem formulário que o preencha, por isso acrescente manualmente os valores de que o playbook precisa, como um dicionário (pares chave: valor).

---

## A página de um agendamento

A página de um agendamento apresenta os passos do seu diálogo como separadores, com **Executar agora**, **Eliminar** e **Guardar** no canto superior direito.

| Separador | O que contém |
|---|---|
| **Detalhes** | **Nome**, **Descrição**, **Formulário**, depois **Último lançamento**, **Tarefa iniciada**, **Última execução**, **Próxima execução** e **Ativado** |
| **Agendamento** | Como é temporizado (consulte [Temporizar um agendamento](timing.html#timing-a-schedule)) e como termina (consulte [O fim de um agendamento](timing.html#the-end-of-a-schedule)) |
| **Extra vars** | O YAML que a tarefa recebe; para um agendamento guardado no git, também as perguntas do seu ficheiro |
| **Execuções** | As tarefas que iniciou, a mais recente primeiro; uma linha abre a tarefa |

**Último lançamento** diz como correu o seu último lançamento, como um estado: um que falhou diz porquê ao passar o rato por cima. **Tarefa iniciada** liga à tarefa que iniciou, para que a possa abrir e ver como terminou. O separador **Execuções** lista as tarefas que pode ver, com o utilizador com que correram, o seu início, fim, duração e estado; o seu número está no título do separador.

O interruptor **Ativado** pausa um agendamento sem o eliminar, e é guardado com **Guardar**, como todos os campos da página. Um agendamento desligado continua listado com as suas definições, mas não corre sozinho: um recorrente salta as suas execuções, e um único espera para além do seu momento até ser ligado de novo. **Executar agora** continua a executá-lo a pedido. Um agendamento novo está ligado.
