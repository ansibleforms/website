---
layout: default
title: "Execuções planeadas"
parent: "Agendamentos"
nav_order: 5
translated_from: 0024423cf160796d590e61f88e396ad3f231f69b
---

# Execuções planeadas
{: .no_toc }

O que faz Executar mais tarde: uma execução de um formulário, como o utilizador que a planeou
{: .fs-6 .fw-300 }

---

Para administradores: as execuções que os utilizadores planeiam para si próprios, e como são verificadas.

**Executar mais tarde (única)** cria uma execução planeada: um agendamento único ligado ao utilizador que o escolheu. A partir da 7.2.0 isto aplica-se a todos os utilizadores, incluindo um administrador ou alguém com `allowScheduledJobs`.

- **Quando é planeada**, o servidor verifica que o utilizador pode executar o formulário (os seus `roles`), e o modo verbose precisa de `allowVerboseMode`. Uma execução planeada é sempre única; uma expressão cron ou uma rrule é recusada. A partir da 7.13.0, o [modo check](../actions.html#check-mode) precisa de `allowCheckMode`.
- **Com a validação no lançamento em `enforce`**, os valores dos campos são verificados quando é planeada, para que uma execução que seria recusada seja recusada enquanto o utilizador ainda está a olhar.
- **Quando corre**, a tarefa corre como esse utilizador, pertencendo-lhe, passando pelas mesmas verificações que um lançamento a partir do navegador: as funções do formulário tal como estão nesse momento, as extravars reservadas retiradas, e a validação no lançamento. `ansibleforms_user` descreve-o.

Quem planeia sem `allowScheduledJobs` não vê **Tarefas > Agendados**; a tarefa aparece no seu próprio histórico de tarefas. Uma execução planeada é sempre removida após a sua execução.
