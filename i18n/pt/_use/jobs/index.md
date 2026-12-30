---
layout: default
title: "Tarefas"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /jobs.html
permalink: /jobs/
translated_from: e32a5b8169c2c8fbca4c030cfb70dbe5c54a234a
---

# Tarefas
{: .no_toc }

Acompanhar, interromper, relançar, aprovar e eliminar as tarefas que os seus formulários iniciam
{: .fs-6 .fw-300 }

---

Para todos os que lançam formulários: o que é uma tarefa, onde a encontrar e quem a pode ver.

---

## O que é uma tarefa

Uma tarefa é uma execução de um formulário: o AnsibleForms regista-a com o seu estado, extravars e saída assim que o formulário é submetido. Cada tarefa guarda:

* o **formulário** que executou e o **utilizador** que a lançou (com o tipo de utilizador, como `local` ou `ldap`);
* o seu [**tipo de tarefa**](types.html) e [**estado**](statuses.html), e a sua **hora de início** e **hora de fim**;
* o seu **resultado**, as extravars e as credenciais com que foi executada, e os valores dos campos introduzidos no formulário.

Um formulário multistep cria uma tarefa para o formulário e uma tarefa por passo. Os passos estão ligados à tarefa principal e são listados por baixo dela.

As mesmas tarefas podem ser lançadas, acompanhadas e geridas através da [API REST](../api/jobs.html).

---

## A página Tarefas

A ligação **Tarefas** no cabeçalho abre a lista de todas as tarefas, das mais recentes para as mais antigas (`/jobs/all`). A página e a sua ligação são mostradas aos utilizadores cuja função define a [opção de função](../repositories/role-options.html) `showJobs`.

![A lista de tarefas](../assets/screenshots/job-log.jpg)

O menu da esquerda organiza as tarefas no tempo, com o número de tarefas em cada entrada; uma entrada de estado filtra a lista por esse estado:

| Secção | Entrada do menu | Mostra |
|---|---|---|
| **Passado** | **Bem-sucedidas** | Tarefas com o estado `success` |
|  | **Requer atenção** | Tarefas com o estado `warning`, a partir da 7.8.0 (consulte [Uma tarefa que requer atenção](statuses.html#a-job-that-needs-attention)) |
| | **Falhadas** | Tarefas com o estado `failed` |
| | **Interrompidas** | Tarefas com o estado `aborted` |
| | **Rejeitado** | Tarefas com o estado `rejected` |
| | **Abandonado** | Tarefas com o estado `abandoned` |
| **Presente** | **Em execução** | Tarefas com o estado `running` |
| | **Em pausa** | Tarefas com o estado `paused`, a partir da 7.10.0 (consulte [Pausar tarefas](pausing.html)) |
|  | **À espera de aprovação** | Tarefas com o estado `approve` |
| **Futuro** | **Agendados** | A página [Agendamentos](schedules.html) (opção de função `allowScheduledJobs`) |
| | **Guardados** | A página [Tarefas guardadas](stored-jobs.html) (opção de função `allowStoredJobs`) |
| | **Sistema** | A página [Processos do sistema](system-tasks.html), a partir da 7.8.0 (opção de função `showSettings`, administradores) |

A contagem de uma entrada de **Presente** fica laranja enquanto tiver alguma tarefa. O menu não tem uma entrada para todas as tarefas: a ligação **Tarefas** do cabeçalho mostra-as todas.

Por cima da tabela, na linha do título:

* a **caixa de pesquisa** mantém as tarefas cujas colunas visíveis contêm o texto (sem distinguir maiúsculas de minúsculas), ou que tenham um passo com esse texto como id ou destino;
* **Selecionar todos** marca todas as tarefas da lista que pode eliminar, e as que estão em pausa e pode retomar ou interromper, em todas as páginas, com a pesquisa e os filtros aplicados, e **Limpar seleção** desmarca-as;
* **Eliminar** (com o número de tarefas marcadas) elimina em conjunto as tarefas marcadas na primeira coluna;
* **Retomar** e **Interromper**, a partir da 7.10.0, atuam sobre as tarefas em pausa entre as marcadas;
* **Colunas** mostra ou esconde as colunas **ID**, **Formulário**, **Tipo de tarefa**, **Hora de início**, **Hora de fim**, **Duração**, **Estado** e **Iniciado por**; a duração de uma tarefa em execução vai aumentando;
* **Atualizar** recarrega a lista.

A partir da 7.14.0 a lista tem todas as tarefas guardadas, lidas do servidor uma página de cada vez: a sua pesquisa, os seus filtros e a sua ordem abrangem-nas todas, não só a página mostrada. O menu conta todas as tarefas que pode ver, seja o que for que se pesquise ou filtre. Até à 7.13 a lista, a sua pesquisa e as contagens do menu abrangiam só as tarefas mais recentes, `1000` salvo indicação em contrário de `JOBS_LIST_SIZE`.

Um clique no cabeçalho de uma coluna ordena por ela. A partir da 7.14.0 abre, em vez disso, um menu por baixo do cabeçalho, que ordena a lista nos dois sentidos e a filtra por essa coluna:

* **texto**: uma caixa de pesquisa e uma caixa de seleção para cada valor que a pesquisa e os outros filtros deixam, com **Selecionar tudo**;
* **números**: de e até, uma duração em minutos;
* **datas**: de e até, cada uma escolhida num calendário.

Um funil azul no cabeçalho assinala uma coluna filtrada, e **Limpar filtro** no seu menu retira o filtro. Os filtros de várias colunas somam-se. As listas das definições e das páginas de registo têm os mesmos menus, tal como o [registo de auditoria](../observability/audit-log.html).

Uma tarefa multistep tem uma seta mesmo antes do seu formulário que expande os seus passos; um clique no resto de uma linha abre a tarefa, ou a sua revisão quando aguarda a sua aprovação.

---

## O sino

O sino do cabeçalho, e o que conta, está descrito em [Na aplicação](../notifications/in-the-app.html#the-bell).

---

## Quem vê que tarefas

As tarefas que um utilizador vê dependem das suas funções:

| Utilizador | Vê |
|---|---|
| Administrador (função `admin`) | Todas as tarefas |
| Opção de função `showAllJobLogs` | Todas as tarefas |
| Opção de função `manageAllJobs` (a partir da 7.3.0) | Todas as tarefas, e pode interrompê-las, eliminá-las e relançá-las; a partir da 7.14.0 não pode interromper uma de um formulário com `abortable: false` |
| Qualquer outro utilizador | As suas próprias tarefas, e as que aguardam uma aprovação que podem dar: pela sua função e, a partir da 7.12.0, por grupo, por utilizador ou como [delegado](../profile/approvals/delegating.html) |

Até à 7.2, qualquer utilizador podia abrir qualquer tarefa à espera de aprovação, incluindo as suas extravars e a sua saída; a partir da 7.3.0 só o seu dono e os seus aprovadores o podem fazer. Ver uma tarefa não concede todas as ações sobre ela: interromper, eliminar e relançar a tarefa de outro utilizador exige ser administrador ou ter `manageAllJobs`, e `showAllJobLogs` só mostra as tarefas. A partir da 7.14.0 só um administrador interrompe as tarefas de um formulário com `abortable: false`. Eliminar também precisa de `allowJobDeletion` e relançar de `allowJobRelaunch`.

---

## Nesta secção

Cada tema tem a sua própria página:

| Página | O que abrange |
|---|---|
| [Estados das tarefas](statuses.html) | Todos os estados que uma tarefa pode ter, e o que pode fazer com uma tarefa em cada um |
| [Tipos de tarefa](types.html) | Os tipos de tarefa que há, e o que cada um executa |
| [Acompanhar uma tarefa](following.html) | Saída em direto, extravars, filtros e transferências |
| [Ações sobre tarefas](actions.html) | Lançar, interromper, relançar, aprovar ou rejeitar, e eliminar uma tarefa |
| [Pausar tarefas](pausing.html) | Suspender uma tarefa em execução entre dois passos, e deixá-la continuar mais tarde |

Páginas relacionadas:

| Página | O que abrange |
|---|---|
| [Agendamentos](schedules.html) | Executar um formulário mais tarde, segundo um cron ou uma rrule, e gerir todos os agendamentos |
| [Tarefas guardadas](stored-jobs.html) | Guardar os dados de um formulário para os carregar de novo mais tarde |
| [Limpeza](cleanup.html) | Tarefas interrompidas por um reinício, e durante quanto tempo se guardam as tarefas terminadas |
| [Processos do sistema](system-tasks.html) | Os processos de manutenção que o AnsibleForms executa sozinho, e quando correm |
