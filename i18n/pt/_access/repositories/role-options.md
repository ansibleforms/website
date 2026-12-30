---
layout: default
title: "Opções de função"
parent: "Funções"
nav_order: 4
translated_from: 8bacc8464c010752d84613b4131b1f6b3129273c
---

# Opções de função
{: .no_toc }

O que uma função deixa os seus membros fazer, e como se combinam as opções de várias funções
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: todas as opções de uma [função](roles.html), o que cada uma permite e quem a tem quando nenhuma função diz o contrário.

---

## As opções

As `options` de uma função ligam ou desligam funcionalidades para os seus membros. A página da função mostra-as em cinco grupos, cada opção com um (i) que diz o que concede, o mesmo texto que a vista **Permissões** do perfil mostra:

| Opção | Permite ao utilizador | Predefinição |
|---|---|---|
| **Definições** | | |
| `showSettings` | Ver e alterar todas as páginas de definições; o registo do servidor e as cópias de segurança têm as suas próprias opções | Só admins |
| `showAppearanceSettings` | Alterar as definições de aparência, sem as outras definições (a partir da 7.3.0) | Desligado |
| `showAccessSettings` | Gerir os utilizadores, os grupos, as delegações e o aviso legal, até aos seus próprios direitos, sem as outras definições (a partir da 7.13.0) | Desligado |
| `showConnectionsSettings` | Gerir as definições de ligações (credenciais, runners e mais), e as de SSH, do assistente de chat e do MCP, sem as outras definições (a partir da 7.3.0) | Desligado |
| `allowBackupOps` | Fazer cópias de segurança e restaurar a base de dados | Só admins |
| **Observabilidade** | | |
| `showObservability` | Ver todas as [páginas de observabilidade](../observability/) menos os dois registos, sem as definições (a partir da 7.13.0) | Só admins |
| `showLogs` | Ver o registo do servidor | Só admins |
| `showAuditLog` | Ver o registo de auditoria, sem as outras definições (a partir da 7.3.0) | Só admins |
| **Designer** | | |
| `showDesigner` | Ver e usar o designer | Só admins |
| `allowFormDesign` | Editar os formulários, as categorias e as constantes no designer. Sem ela, só leitura (a partir da 7.3.0) | Ligado |
| `designAllForms` | Ver e editar todos os formulários no designer. Sem ela, só os formulários das funções do utilizador (a partir da 7.5.0) | Ligado |
| `allowPlaybookDesign` | Editar os playbooks no designer: guardá-los, criá-los, removê-los e enviá-los (push). Sem ela, só leitura | Ligado |
| `designAllPlaybooks` | Ver e editar todos os playbooks no designer. Sem ela, só os que os formulários do utilizador usam ou que nenhum formulário usa ainda (a partir da 7.5.0) | Ligado |
| `allowWorkflowDesign` | Editar os workflows no designer: guardá-los, criá-los, removê-los e enviá-los (push). Sem ela, só leitura | Ligado |
| `designAllWorkflows` | Ver e editar todos os workflows no designer. Sem ela, só os que os formulários do utilizador usam ou que nenhum formulário usa ainda (a partir da 7.5.0) | Ligado |
| `allowInventoryDesign` | Editar os inventários no designer: guardá-los, criá-los, removê-los e enviá-los (push). Sem ela, só leitura | Ligado |
| `allowVarsFileDesign` | Editar os ficheiros de variáveis no designer: guardá-los, criá-los, removê-los e enviá-los (push). Sem ela, só leitura | Ligado |
| `allowRteDesign` | Editar os [ambientes de execução](../rte/designer.html) no designer. Sem ela, só leitura (a partir da 7.8.0) | Ligado |
| `allowRteBuild` | Construir os ambientes de execução num [builder](../rte/builder.html) (a partir da 7.8.0) | Só admins |
| `manageBuilders` | Adicionar, alterar, aprovar, rejeitar e remover builders (a partir da 7.8.0). Antes da 7.14.0 o servidor só aceitava estas ações de um administrador | Só admins |
| **Tarefas** | | |
| `showJobs` | Ver a página de tarefas | Ligado |
| `showAllJobLogs` | Ver as tarefas de todos os utilizadores, não só as suas | Só admins |
| `manageAllJobs` | Abortar, eliminar e relançar as tarefas de todos os utilizadores; eliminar e relançar também precisam das duas opções abaixo (a partir da 7.3.0). A partir da 7.14.0 as tarefas de um formulário com `abortable: false` só são interrompidas por um administrador | Só admins |
| `showExtravars` | Ver as extravars de um formulário e de uma tarefa | Ligado |
| `showDebugButtons` | Ver os botões de depuração num formulário | Ligado |
| `showArtifacts` | Ver os artefactos de uma tarefa: o que uma tarefa do AWX devolve, ou o que um playbook recolheu com `set_stats` | Ligado |
| `allowVerboseMode` | Executar tarefas em modo verboso | Ligado |
| `allowCheckMode` | Executar tarefas em [modo check](../jobs/actions.html#check-mode), uma simulação (a partir da 7.13.0) | Ligado |
| `allowJobRelaunch` | Relançar uma tarefa com os dados do formulário de uma execução anterior | Só admins |
| `allowJobDeletion` | Eliminar tarefas: as próprias, ou as de todos os utilizadores com `manageAllJobs`. Sem ela, o histórico de tarefas fica completo (a partir da 7.3.0) | Ligado |
| `allowScheduledJobs` | Criar e gerir agendamentos recorrentes e únicos, na página **Agendamentos** (consulte o aviso abaixo) | Só admins |
| `allowPlannedJobs` | Planear uma tarefa para correr uma vez a uma hora definida (**Executar mais tarde**) | Ligado |
| `allowStoredJobs` | Guardar os dados de um formulário e voltar a carregá-los mais tarde | Ligado |
| `allowStoredJobsShare` | Partilhar uma [tarefa guardada](../jobs/stored-jobs.html) com outros utilizadores, que a carregam a partir do formulário; continua a ser sua (a partir da 7.5.0) | Só admins |
| `allowStoredJobsViewAll` | Ver e carregar as tarefas guardadas que outros utilizadores partilharam (a partir da 7.5.0) | Só admins |
| `allowFileUploads` | Carregar ficheiros pelos campos de ficheiro de um formulário (a partir da 7.3.0) | Ligado |
| `allowApprovalDelegation` | Entregar as suas aprovações a outro utilizador durante algum tempo, em [Perfil > Aprovações](../profile/approvals/delegating.html) (a partir da 7.12.0) | Ligado |
| **Acesso e integrações** | | |
| `admin` | Ser administrador, como os membros da função `admin`: todos os formulários, o designer, as definições e os utilizadores (a partir da 7.6.0) | Desligado; sempre ligado para `admin`, nunca para `default` |
| `allowLogin` | Iniciar sessão no AnsibleForms | Ligado |
| `allowChat` | Usar o [assistente de chat](../chat/), quando está ativado | Ligado |
| `allowMcp` | Usar o [servidor MCP](../mcp/) a partir de um agente de IA, quando está ativado | O `allowChat` da função |
| `allowApiTokens` | Criar [tokens de API](../profile/api-token.html) para scripts, até à duração máxima que a instância permite (a partir da 7.3.0) | Só admins |
| `extendedTokenExpiration` | Criar também tokens de API que nunca expiram; precisa de `allowApiTokens` | Desligado |

---

## Opções que incluem outras

Algumas opções incluem outras, e a página da função mostra as incluídas ligadas e a cinzento:

- **`showSettings`** concede também `showAppearanceSettings`, `showAccessSettings`, `showConnectionsSettings`, `showObservability` e `showAuditLog`.
- **`manageAllJobs`** concede também `showAllJobLogs`, já que atuar sobre as tarefas de todos implica vê-las.
- **As opções de design** só contam com `showDesigner`, e `extendedTokenExpiration` só com `allowApiTokens`.
- **`allowStoredJobsShare`** e **`allowStoredJobsViewAll`** só contam com `allowStoredJobs`.

Até à 7.2.0, `showAllJobLogs` também deixava um utilizador interromper e eliminar as tarefas que mostrava; a partir da 7.3.0 isso requer `manageAllJobs`. Uma função de antes da 7.3.0 com `extendedTokenExpiration` e sem `allowApiTokens` recebe `allowApiTokens`, para manter os seus tokens.

`designAllForms`, `designAllPlaybooks` e `designAllWorkflows` estão sempre ligadas para os administradores, e o que o designer mostra a um utilizador sem elas é descrito em [Designers limitados](../designer/#limited-designers).

`admin` torna administradores os utilizadores de uma função, seja qual for o seu nome: recebem a função `admin` ao iniciar sessão, com as suas predefinições. Só um administrador a liga numa função que tem membros, ou adiciona membros a uma função assim, e é recusada uma gravação das funções que tiraria a administração ao administrador que as guarda.

---

## Como se combinam várias funções

**Só admins** significa ligado para os utilizadores que têm a função `admin`, e desligado para todos os outros. Quando um utilizador corresponde a várias funções, as opções combinam-se assim:

- **Entre as funções do utilizador**, uma opção só fica ligada quando todas as que a definem concordam: um `false` explícito ganha. `admin` é a exceção: basta uma função que a dê.
- **A função `default`** preenche as opções que nenhuma das outras funções do utilizador define, como predefinições para todos.
- **As opções não definidas em lado nenhum** recebem a predefinição da tabela.

`showExtraVars`, com V maiúsculo, é aceite como outra grafia de `showExtravars`; quando qualquer das grafias é `false`, a opção fica desligada.

---

## Opções a conceder com cuidado

Duas opções podem causar mais danos do que o nome sugere, uma pelo que dá e outra pelo que tira.

{: .warning }
> Trate `allowScheduledJobs` como uma opção de nível de admin. Os agendamentos não pertencem ao utilizador que os criou: todos os utilizadores com a opção veem e podem alterar todos os agendamentos. Um agendamento também corre com direitos de admin, para qualquer formulário, seja qual for o acesso do seu criador. Conceda-a só a funções em que confiaria como admins.

{: .warning }
> `allowLogin: false` na função `default` bloqueia todos os utilizadores cujas outras funções não definam `allowLogin: true`, incluindo os administradores. Volte a concedê-la nas funções que têm de iniciar sessão antes de guardar. A aplicação recusa uma gravação que tire o início de sessão ou as definições ao administrador que a faz, mas não aos outros admins, e uma alteração feita no git não é verificada quanto a isso.
