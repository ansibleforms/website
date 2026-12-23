---
layout: default
title: "Última utilização e execuções"
parent: "Tarefas guardadas"
nav_order: 3
translated_from: 6fb75afa213169f189dbf21109b9ff674ce335e5
---

# Última utilização e execuções
{: .no_toc }

Quando uma tarefa guardada foi usada pela última vez, e as tarefas lançadas a partir dela
{: .fs-6 .fw-300 }

---

Para quem mantém a lista arrumada: que tarefas guardadas ainda estão em uso.

A partir da 7.7.0 uma tarefa guardada regista a última utilização e as tarefas lançadas a partir dela, para saber quais ainda se usam.

Estes lançamentos contam como uma utilização de uma tarefa guardada:

| Lançamento | Quando conta |
|---|---|
| O formulário aberto a partir dela (**Abrir no formulário**), ou preenchido com **Carregar dos guardados** | Quando a tarefa é lançada |
| **Executar mais tarde** a partir desse formulário | Quando a execução planeada dispara, não quando é planeada |
| Um **relançamento** de uma tarefa lançada a partir dela | Quando o relançamento começa, com os mesmos valores ou com valores alterados |
| O `launch_job` ou `plan_job` do MCP com ela | Como acima |

As execuções de um agendamento nunca contam, nem mesmo as de um criado a partir de uma tarefa guardada: um agendamento mantém a sua própria cópia dos valores. Um lançamento só conta se o utilizador puder ver a tarefa guardada; uma eliminada ou ocultada entretanto é ignorada e a tarefa corre na mesma.

A página da tarefa indica a tarefa guardada a partir da qual foi lançada, com uma ligação, quando a pode ver. O separador **Execuções** da página da tarefa guardada lista as tarefas lançadas a partir dela que pode ver, com o seu estado, início, fim e duração.
