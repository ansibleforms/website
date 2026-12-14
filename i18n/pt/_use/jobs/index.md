---
layout: default
title: Tarefas
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /jobs.html
permalink: /jobs/
translated_from: cb77eb500e01b9b74f09797e0a0f0908211abafd
---

# Tarefas
{: .no_toc }

Acompanhar, interromper, relançar, aprovar e eliminar as tarefas que os seus formulários iniciam
{: .fs-6 .fw-300 }

---

Para todos os que lançam formulários: o que é uma tarefa, onde a encontrar e quem a pode ver.

---

## O que é uma tarefa

Uma tarefa é uma execução de um formulário: o AnsibleForms regista-a com o seu estado, extravars e resultado assim que o formulário é submetido. Cada tarefa guarda:

* o **formulário** que executou e o **utilizador** que a lançou (com o tipo de utilizador, como `local` ou `ldap`);
* o seu **tipo de tarefa** e **estado**, e a sua **hora de início** e **hora de fim**;
* o seu **resultado**, as extravars e as credenciais com que foi executada, e os valores dos campos introduzidos no formulário.

Um formulário multistep cria uma tarefa para o formulário e uma tarefa por passo. Os passos estão ligados à tarefa principal e são listados por baixo dela.

As mesmas tarefas podem ser lançadas, acompanhadas e geridas através da [API REST](../api/jobs.html).

---

## A página Tarefas

A ligação **Tarefas** no cabeçalho abre a lista de todas as tarefas, das mais recentes para as mais antigas (`/jobs/all`). A página e a sua ligação são mostradas aos utilizadores cuja função define a [opção de função](../repositories/roles.html#role-options) `showJobs`.

![A lista de tarefas](../assets/screenshots/job-log.jpg)

O menu da esquerda organiza as tarefas no tempo, com o número de tarefas em cada entrada; uma entrada de estado filtra a lista por esse estado:

| Secção | Entrada do menu | Mostra |
|---|---|---|
| **Passado** | **Bem-sucedidas** | Tarefas com o estado `success` |
| | **Falhadas** | Tarefas com o estado `failed` |
| | **Interrompidas** | Tarefas com o estado `aborted` |
| | **Rejeitado** | Tarefas com o estado `rejected` |
| | **Abandonado** | Tarefas com o estado `abandoned` |
| **Presente** | **Em execução** | Tarefas com o estado `running` |
| | **Em pausa** | Tarefas com o estado `paused`, a partir da 7.10.0 (ver [Pausar tarefas](pausing.html)) |
| | **À espera de aprovação** | Tarefas com o estado `approve`; a contagem fica laranja quando há uma à espera |
| **Futuro** | **Agendados** | A página [Agendamentos](schedules.html) (opção de função `allowScheduledJobs`) |
| | **Guardados** | A página [Tarefas guardadas](stored-jobs.html) (opção de função `allowStoredJobs`) |
| | **Sistema** | A página [Processos do sistema](system-tasks.html), a partir da 7.8.0 (opção de função `showSettings`, administradores) |

O menu não tem nenhuma entrada para todas as tarefas: a ligação **Tarefas** do cabeçalho mostra-as todas, incluindo as tarefas `warning`.

Por cima da tabela, na linha do título:

* a **caixa de pesquisa** mantém as tarefas cujas colunas visíveis contêm o texto (sem distinguir maiúsculas de minúsculas), ou que tenham um passo com esse texto como id ou destino;
* **Eliminar** (com o número de tarefas marcadas) elimina em conjunto as tarefas marcadas na primeira coluna;
* **Colunas** mostra ou oculta as colunas `id`, `form`, `job type`, `status`, `start time`, `end time`, `duration` e `user`; a duração de uma tarefa em execução vai aumentando;
* **Atualizar** recarrega a lista.

A lista carrega as tarefas mais recentes, tantas quantas indica a definição [`JOBS_LIST_SIZE`](../customization/features.html#env_JOBS_LIST_SIZE) (**Definições > Sistema > Geral**, separador **Tarefas**, `1000` por predefinição); as suas páginas, a pesquisa e os filtros abrangem essas tarefas.

Cada coluna pode ser ordenada e tem o seu próprio campo de filtro. Uma tarefa multistep tem uma seta mesmo antes do seu `form` que expande os seus passos; um clique no resto de uma linha abre a tarefa.

---

## O sino

A partir da 7.12.0 o sino do cabeçalho reúne o que está à sua espera, com uma contagem vermelha do total.

Um clique abre sempre o seu menu, que só lista as linhas com algo à espera, cada uma com uma contagem laranja, por esta ordem:

| Linha | Conta | Mostrada a | Um clique abre |
|---|---|---|---|
| **Tarefas em pausa** | As tarefas em pausa que vê em **Em pausa**: todas para um administrador ou uma função com `showAllJobLogs` ou `manageAllJobs`, senão as suas. Uma tarefa multistep conta uma vez, não os seus passos | Os utilizadores que veem a página Tarefas | **Tarefas > Em pausa** |
| **Tarefas a aguardar aprovação** | As tarefas que aguardam uma aprovação que uma das suas funções pode dar, todas para um administrador | Os utilizadores que veem a página Tarefas | **Tarefas > À espera de aprovação** |
| **Runners a aguardar aprovação** | Os [runners que pediram para se juntar](../runners/list.html#approving-a-runner) | As funções com `showSettings` ou `showConnectionsSettings` | **Ligações > Runners** |
| **Builders a aguardar aprovação** | Os [builders que pediram para se juntar](../rte/builder.html#joining-the-controller) | As mesmas | **Ligações > Builders** |
| **Repositórios com pull falhado** | Os [repositórios](../repositories/adding.html#the-repositories-page) cujo último pull falhou | As mesmas | **Ligações > Repositórios** |
| **Repositórios com push falhado** | Os repositórios cujo último push falhou | As mesmas | **Ligações > Repositórios** |

O rótulo de uma linha segue a sua contagem: **Tarefa em pausa** para uma, **Tarefas em pausa** para várias, e assim em cada linha.

Uma linha sai do menu sozinha assim que a sua causa é tratada: a tarefa retomada ou abortada, a tarefa, o runner ou o builder aprovado ou rejeitado, o pull ou push seguinte bem-sucedido. As contagens atualizam-se em direto, sem recarregar.

Sem nada à espera, o sino não mostra contagem e o seu menu mostra uma só linha cinzenta com um visto, **Nada pendente**.

Até à 7.11 o sino só contava as tarefas e os runners a aguardar aprovação, e abria a sua lista quando só esperava um dos dois.

---

## Quem vê que tarefas

As tarefas que um utilizador vê dependem das suas funções:

| Utilizador | Vê |
|---|---|
| Administrador (função `admin`) | Todas as tarefas |
| Opção de função `showAllJobLogs` | Todas as tarefas |
| Opção de função `manageAllJobs` (a partir da 7.3.0) | Todas as tarefas, e pode interrompê-las, eliminá-las e relançá-las |
| Qualquer outro utilizador | As suas próprias tarefas, e as tarefas que aguardam uma aprovação que indique uma das suas funções |

Até à 7.2, qualquer utilizador podia abrir qualquer tarefa à espera de aprovação, incluindo as suas extravars e o seu resultado; a partir da 7.3.0 só o seu dono e os seus aprovadores o podem fazer. Ver uma tarefa não concede todas as ações sobre ela: interromper, eliminar e relançar a tarefa de outro utilizador exige ser administrador ou ter `manageAllJobs`, e `showAllJobLogs` só mostra as tarefas. Eliminar também precisa de `allowJobDeletion` e relançar de `allowJobRelaunch`.

---

## Nesta secção

Cada tema tem a sua própria página:

| Página | O que abrange |
|---|---|
| [Estados e tipos](statuses.html) | Todos os estados que uma tarefa pode ter, e os tipos de tarefa |
| [Acompanhar uma tarefa](following.html) | Resultado em direto, extravars, filtros e transferências |
| [Ações sobre tarefas](actions.html) | Lançar, interromper, relançar, aprovar ou rejeitar, e eliminar uma tarefa |
| [Pausar tarefas](pausing.html) | Suspender uma tarefa em execução entre dois passos, e deixá-la continuar mais tarde |
| [Agendamentos](schedules.html) | Executar um formulário mais tarde, segundo um cron ou uma rrule, e gerir todos os agendamentos |
| [Tarefas guardadas](stored-jobs.html) | Guardar os dados de um formulário para os carregar de novo mais tarde |
| [Limpeza](cleanup.html) | Tarefas interrompidas por um reinício, e durante quanto tempo se guardam as tarefas terminadas |
| [Processos do sistema](system-tasks.html) | Os processos de manutenção que o AnsibleForms executa sozinho, e quando correm |
