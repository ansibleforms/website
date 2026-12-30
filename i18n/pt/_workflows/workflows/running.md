---
layout: default
title: "Executar um workflow"
nav_order: 4
translated_from: e7891abb83b04d3aa2070ca755fe5d694cc40a13
---

# Executar um workflow
{: .no_toc }

Lançar um workflow a partir de um formulário e acompanhá-lo na página de tarefas
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## O formulário

Um formulário do [tipo `workflow`](../forms/workflow.html) lança um workflow, indicado com `workflow:` tal como se faz com um playbook: pelo seu **ficheiro** na pasta de workflows, com as suas subpastas (`team/deploy-app.yml`), ou pelo **nome** do workflow dentro do ficheiro (`deploy-app`):

```yaml
- name: Deploy the app
  type: workflow
  workflow: team/deploy-app.yml
  roles:
    - admin
  fields:
    - name: app_name
      type: text
      default: orders-api
```

Os campos do formulário chegam a todos os nós como extra vars, e o mesmo acontece com as suas [`credentials`](../forms/workflow.html#workflow_credentials), com os nomes que o formulário lhes dá, tal como as de um formulário multistep chegam aos seus passos:

```yaml
- name: Provision NAS storage
  type: workflow
  workflow: nas.yml
  credentials:
    ontap: ontap_automation   # every node's playbook gets `ontap`
```

As credenciais próprias de um nó, definidas no ficheiro do workflow, chegam ao seu playbook com o seu próprio nome e prevalecem quando ambos usam o mesmo nome. No separador Visual de um formulário no designer, **Workflow** é uma lista dos ficheiros de workflow do designer.

Um nome de ficheiro sozinho também é encontrado numa subpasta, quando só um ficheiro o tem. Dois workflows com o mesmo nome travam um formulário que o indique pelo nome, e o designer avisa quando guarda o segundo: mude o nome de um deles, ou indique o seu ficheiro. Um ficheiro que contém vários workflows não pode ser ele próprio indicado: indique o nome do workflow a executar. Um workflow que não pode ser encontrado termina a tarefa como falhada, com o motivo na sua saída.

---

## A tarefa

Uma tarefa de workflow corre no controlador, e cada nó de playbook corre como uma tarefa própria, filha da tarefa do workflow, tal como os passos de um formulário multistep: um playbook do designer num runner AnsibleForms ou, para um nó com `runner:`, o modelo ou job desse runner em AWX, AAP, Ascender, Semaphore, Rundeck ou Jenkins (consulte [Onde corre um nó](designer.html#where-a-node-runs)). A página da tarefa desenha o workflow em direto: cada nó com a cor do seu estado, as ligações que dispararam e os nós que não vão correr. Os dados no topo indicam o workflow em vez de um playbook.

- **Clique num nó** que terminou para abrir a sua saída num diálogo.
- **A saída** contém a saída de cada nó sob um cabeçalho `WORKFLOW NODE [identifier] (status) #n`, pela ordem em que os nós terminaram. Por baixo, uma ligação condicional que não foi seguida diz porquê, como `skipping: [deploy-prod] target_env ≠ prod`.
- **Mostrar extravars** e **Mostrar artefactos**, no cabeçalho de cada nó na saída e no diálogo aberto a partir do grafo, mostram as extravars e os artefactos próprios desse nó (`{}` quando não tem nenhum), em JSON ou YAML, com um botão Copiar.

As extravars de um nó contêm o que os nós anteriores lhe passaram, e os seus artefactos o que o seu playbook recolheu com `set_stats`. Os dois botões seguem as [opções de função](../repositories/role-options.html) `showExtravars` e `showArtifacts`. Os mesmos dados vêm de `GET /api/v2/job/{id}/node/{nodeId}`, para quem possa ver a tarefa.

A tarefa falha quando um nó falhou e nada tratou essa falha, segundo a regra do AWX; caso contrário, tem sucesso.

---

## Aprovações

Um nó de aprovação retém a tarefa do workflow até alguém lhe responder. Quando o workflow chega a um nó de aprovação, o estado da tarefa passa a **À espera de aprovação**: aparece no sino e na página da tarefa, como um [ponto de aprovação](../forms/approval.html) de um formulário. O nome do nó é o título da aprovação e a sua descrição a mensagem; o resto vem do `approval` do formulário:

- os seus `roles`, e a partir da 7.12.0 os seus `groups` e `users`, decidem quem a pode aprovar ou rejeitar, e `allowSelf` se quem lançou também a pode aprovar;
- os seus `required`, `timeout` e `onTimeout` (a partir da 7.12.0) dizem quantos têm de aprovar e quanto tempo espera, a menos que o nó defina os seus próprios `required_approvals`, `timeout` e `on_timeout` (consulte [Tipos de nó](file.html#node-types)); sem nenhum, aplica-se o [limite de tempo](../forms/approval.html#a-time-limit) da instância, a partir da 7.14.0;
- as suas `stages` (a partir da 7.12.0) correm em todos os nós de aprovação, e o quórum e o tempo limite do próprio nó não são então usados;
- o pedido é enviado para as suas `notifications` e os seus `channels`.

Um formulário de workflow sem `approval` também retém a tarefa num nó de aprovação, mas aí só um administrador a pode aprovar. Uma tarefa de workflow espera por uma aprovação de cada vez: os outros nós de aprovação entretanto alcançados ficam em fila atrás dela, enquanto os outros ramos continuam a correr.

- **Aprovada**, o nó tem sucesso e o workflow continua pelas suas ligações *em caso de sucesso*.
- **Rejeitada**, o nó falha e o workflow continua pelas suas ligações *em caso de falha*.
- **Expirada**, sem resposta, o nó também falha, ou tem sucesso quando o seu tempo limite aprova.

---

## Interromper

**Interromper** numa tarefa de workflow em execução para-a: as tarefas dos nós em execução são interrompidas, não arranca mais nada, e uma aprovação de que esteja à espera é cancelada. A partir da 7.14.0 uma tarefa de workflow à espera de uma aprovação também tem **Interromper**, para quem pode [interromper a tarefa](../jobs/actions.html#abort-a-job), não para quem só a pode aprovar; até à 7.13, faça com que a aprovação seja rejeitada, ou interrompa a tarefa através da [API](../api/jobs.html). Para reter um workflow em vez de o parar, [coloque-o em pausa](../jobs/pausing.html) (a partir da 7.10.0): os seus nós em execução terminam, e não arranca mais nada até ser retomado.

---

## Relançar a partir do nó com falha

A partir da 7.7.0, uma tarefa de workflow que falhou pode ser relançada a partir do seu nó com falha, mantendo os nós que tiveram sucesso. **Relançar tarefa** na página da tarefa tem então uma seta com **A partir do primeiro nó**, o relançamento completo, e **A partir do nó com falha**. A nova tarefa passa pela mesma aprovação, validação no lançamento e permissões que qualquer [relançamento](../jobs/actions.html#relaunch-a-job):

- **Os nós que tiveram sucesso** não executam nada. O grafo mostra-os a cinzento, *da execução anterior*, e a saída tem um banner `WORKFLOW NODE [identifier] (successful) #n carried over` para cada um, sem saída de nó para abrir.
- **O que passaram** continua a chegar aos nós seguintes: os seus artefactos de `set_stats` são guardados com a tarefa e passados adiante.
- **A execução começa** no(s) nó(s) com falha, e continua pelas ligações do workflow como numa primeira execução.
- **A página da tarefa** mostra a tarefa que voltou a correr como **relançamento de**, **Nó com falha** em **reexecutado a partir de**, e os seus **nós pendentes**. A sua saída começa com `ok: [Relaunch of job N from its failed node: 2 node(s) carried over]`.

Uma tarefa de workflow do AnsibleForms só oferece **A partir do nó com falha** quando todas estas condições se cumprem; caso contrário, **Relançar tarefa** é o botão simples:

| Condição | Porquê |
|---|---|
| A tarefa falhou, com um nó que falhou e outro que teve sucesso | Sem um nó a manter, é o relançamento completo |
| A tarefa correu na 7.7.0 ou posterior | A partir da 7.7.0 uma tarefa de workflow guarda cada nó como terminou, com o que passou adiante |
| O workflow é o mesmo de quando a tarefa correu | A tarefa guarda um hash dele: um nó, ligação, extra var ou nome alterado oferece só o relançamento completo |

Uma tarefa de workflow que correu no Ascender usa o relançamento dos nós com falha do próprio Ascender, que mantém da mesma forma os nós que tiveram sucesso. O AWX e o AAP não têm esse relançamento, por isso as suas tarefas de workflow oferecem só o relançamento completo, tal como as tarefas multistep.
