---
layout: default
title: "Quando é removida"
parent: "Tarefas guardadas"
nav_order: 4
translated_from: b5850a37b7666bc90b83b16ed26629af6a56fff7
---

# Quando é removida
{: .no_toc }

Numa data, depois de dias sem uso, ou nunca
{: .fs-6 .fw-300 }

---

Para os utilizadores que guardam tarefas, e para o administrador que define um limite para todas elas.

Cada tarefa guardada indica quando é removida: nunca, numa data ou quando fica alguns dias sem uso.

| Opção | O que faz |
|---|---|
| **Nunca** | Mantém-na até alguém a eliminar. Não é oferecida enquanto `STORED_JOB_UNUSED_DAYS` estiver definida |
| **Numa data** | Remove-a nessa data |
| **Se não for usado em N dias** | Remove-a quando nenhuma tarefa foi lançada a partir dela durante esses dias |

Um administrador pode definir [`STORED_JOB_UNUSED_DAYS`](../../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) (**Definições > Sistema > Geral**, separador **Retenção**). Então remove todas as tarefas guardadas sem uso durante esses dias, os dias próprios de uma tarefa guardada só podem ser menos, a caixa de diálogo Guardar começa com eles, e uma removida numa data também é removida quando fica esse tempo sem uso. Os dias contam desde a última utilização ou, para uma tarefa guardada nunca usada, desde que foi guardada. O seu valor predefinido, 0, nunca remove uma por não ser usada.

O [processo do sistema](../system-tasks.html) **Remover tarefas guardadas sem uso** remove-as, todos os dias às 04:00 por predefinição (em `LOG_TZ`), no que chegar primeiro: a sua data ou os seus dias.
