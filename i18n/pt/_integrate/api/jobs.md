---
layout: default
title: "Tarefas"
parent: "API REST"
nav_order: 2
translated_from: 662f2edd525a10919195a2be467315f3d217d43d
---

# Tarefas
{: .no_toc }

Lance um formulário, acompanhe a tarefa, aborte-a, relance-a ou aprove-a
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Uma tarefa é uma execução de um formulário. Lance-a com o nome e os valores do formulário, e depois acompanhe-a pelo seu ID.

---

## Lance um formulário

Envie o nome do formulário e os seus valores para `POST /api/v2/job`:

```bash
curl -X POST https://af.example.com/api/v2/job \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{
        "formName": "Create Virtual Machine",
        "extravars": { "vm_name": "test-vm", "datacenter": "dc1" },
        "rawFormData": { "vm_name": "test-vm", "datacenter": "dc1" }
      }'
```

O pedido aceita estas propriedades:

| Propriedade | Significado |
|---|---|
| `formName` | O nome do formulário a lançar. Obrigatório. |
| `extravars` | As variáveis extra da tarefa. `payload` é aceite como outro nome para ela. |
| `rawFormData` | Os valores dos campos do formulário, tal como o navegador os guarda. A [validação no lançamento](../launch-validation/) verifica-os e constrói as extravars a partir deles. |
| `credentials` | Credenciais a passar à tarefa, pelo nome. |
| `storedJobId` | A partir da 7.7.0, o ID da [tarefa guardada](../jobs/stored-jobs.html) de onde vieram os valores, o que conta como uma utilização dela. Os próprios valores continuam a ir no pedido. |
| `files` | Os carregamentos dos campos de ficheiro do formulário (consulte [Carregamento de ficheiros](../launch-validation/file-uploads.html)). |

A resposta contém o ID da nova tarefa:

```json
{ "id": 42 }
```

Para executar a tarefa em modo detalhado, adicione `"__verbose__": true` às extravars. Precisa da opção de função `allowVerboseMode`, caso contrário o lançamento responde `403`.

A partir da 7.13.0, `"__check__": true` nas extravars executa a tarefa em [modo check](../jobs/actions.html#check-mode), uma simulação, e a tarefa contém então `check_mode: 1`. Precisa da opção de função `allowCheckMode`, caso contrário o lançamento responde `403`. Um formulário de Rundeck ou Jenkins responde `400`, e com um modelo do AWX ou do Semaphore sem modo check a tarefa falha em vez de ser executada a sério. Num formulário com um campo `__check__`, é esse campo que decide.

`GET /api/v2/job/check-mode?form=<name>` diz de antemão se um formulário tem modo check: `{ "available": true }`, ou o motivo por que não tem, como `{ "available": false, "reason": "runner", "name": "Jenkins" }`.

A partir da 7.14.0, `GET /api/v2/job/form-history?form=<name>` diz como correram as execuções de um formulário: `{ "usual": 360, "days": 90, "runs": 57, "succeeded": 56, "last": [ ... ] }`. `usual` é a duração habitual em segundos, ou `null` enquanto nenhuma execução a indicar. `runs` e `succeeded` contam os últimos `days` dias, ou todas as execuções quando `days` é `0`. `last` contém as últimas cinco execuções que pode ver.

---

## Carregue um ficheiro

Um formulário com um campo de ficheiro precisa que o ficheiro seja carregado primeiro. Envie-o como a parte multipart `file` para `POST /api/v2/job/upload`:

```bash
curl -X POST https://af.example.com/api/v2/job/upload \
  -H "Authorization: Bearer <token>" -F "file=@firmware.bin"
```

A resposta descreve o carregamento guardado:

```json
{ "fieldname": "file", "originalname": "firmware.bin", "encoding": "7bit", "mimetype": "application/octet-stream",
  "destination": "<UPLOAD_PATH>", "filename": "3f9c...", "path": "<UPLOAD_PATH>/3f9c...", "size": 1048576 }
```

Passe-o sem alterações nos `files` do lançamento, com o nome do campo de ficheiro: `"files": { "firmware": { ... } }`. O servidor verifica-o contra o seu próprio disco (consulte [Carregamento de ficheiros](../launch-validation/file-uploads.html)).

---

## Acompanhe a tarefa

Leia a tarefa pelo seu ID:

```bash
curl https://af.example.com/api/v2/job/42 -H "Authorization: Bearer <token>"
```

A tarefa contém o seu `status`, as suas `extravars` (também como `payload`, o mesmo objeto), os seus `subjobs` e o seu `output`. A saída é HTML com as cores da página da tarefa; adicione `?text=true` para texto simples, mais adequado a um script ou a um registo:

```bash
curl "https://af.example.com/api/v2/job/42?text=true" -H "Authorization: Bearer <token>"
```

A partir da 7.10.0, `?output=false` deixa a saída de fora, para um script que só espera pelo estado.

O seu `status` é `running` enquanto está em execução, `approve` enquanto aguarda uma aprovação, e `paused` enquanto está [em pausa](#pause-and-resume).

Uma tarefa termina com um destes:

| Estado | Significado |
|---|---|
| `success` | A tarefa terminou sem erros |
| `failed` | A tarefa falhou |
| `warning` | O playbook terminou mas [precisa de atenção](../jobs/statuses.html#a-job-that-needs-attention) (a partir da 7.8.0, com o motivo em `status_message`), ou uma tarefa multistep terminou, mas um passo com `continue` definido falhou pelo caminho |
| `aborted` | A tarefa foi interrompida |
| `rejected` | A aprovação foi recusada, por isso o que estava à espera dela não foi executado |
| `abandoned` | O processo que acompanhava a tarefa parou (um reinício, um contentor substituído) e a tarefa foi abandonada |

Uma tarefa em execução num runner quando foi abandonada pode ainda terminar com o seu resultado real, se esse runner acabar por a concluir.

A partir da 7.10.0 a tarefa contém também a sua pausa, que a página da tarefa lê:

| Campo | Significado |
|---|---|
| `pause_requested` | `1` enquanto uma pausa foi pedida e ainda não alcançada, senão `0` |
| `paused_by` | O utilizador que pediu a pausa, até a tarefa ser retomada |
| `paused_at` | Quando a tarefa alcançou a sua pausa, `null` depois de retomada |
| `paused_seconds` | Os segundos das suas pausas anteriores, que a sua duração deixa de fora |
| `ran_before_pause` | Os segundos que correu até à sua pausa, `null` enquanto `paused_at` o for |
| `resume_refused` | Só numa tarefa `paused`: porque não pode continuar (resta apenas interromper), ou `null` quando pode |

Um registo da lista de tarefas contém também `paused_at`, `paused_seconds` e `ran_before_pause`.

---

## Encontre tarefas

`GET /api/v2/job` lista primeiro as tarefas mais recentes, como `{ "count": ..., "records": [ ... ] }`. Estes parâmetros de consulta restringem a lista:

| Parâmetro | Significado |
|---|---|
| `records` | Quantas tarefas, `1000` por predefinição e `5000` no máximo. Até à 7.13 `JOBS_LIST_SIZE` definia a predefinição e, quando era maior, o máximo. |
| `user`, `user_type` | Apenas as tarefas deste utilizador. `user_type` é `local` quando omitido (`ldap`, `azuread`, `oidc` para os outros). |
| `runner` | Apenas as tarefas executadas neste runner |
| `stored_job` | Só as tarefas lançadas a partir da tarefa guardada com este ID (a partir da 7.7.0) |
| `schedule` | Só as tarefas iniciadas pelo agendamento com este ID (a partir da 7.8.0) |

```bash
curl "https://af.example.com/api/v2/job?records=20&user=automation" -H "Authorization: Bearer <token>"
```

Um utilizador vê as suas próprias tarefas e as tarefas que aguardam uma aprovação que ele pode dar. Um administrador, ou uma função com a opção `showAllJobLogs` ou `manageAllJobs`, vê todas as tarefas. Um registo contém o resumo da tarefa (`id`, `form`, `status`, `start`, `end`, `user`, `runner`, ...); leia a própria tarefa para obter as suas extravars e a sua saída.

A partir da 7.14.0 `GET /api/v2/job/list` lê todas as tarefas guardadas, uma página de cada vez, como faz a página Tarefas: `limit` (20 por predefinição, 500 no máximo) e `offset` escolhem a página, `status` mantém um só estado, e `sort` e `dir` ordenam-na. A sua resposta tem o `total`, os `records` da página e os `steps` das suas tarefas multistep. `GET /api/v2/job/counts` conta as tarefas de cada estado.

`GET /api/v2/job/approvals` responde com um número: quantas tarefas aguardam uma aprovação que o utilizador pode dar e em que ainda não votou. A partir da 7.12.0 `GET /api/v2/job/paused` também responde com um número: quantas tarefas em pausa o utilizador vê em **Tarefas > Em pausa**.

---

## Mais sobre uma tarefa

Estes endpoints leem mais informação de uma tarefa:

| Chamada | O que devolve |
|---|---|
| `GET /api/v2/job/{id}/rawformdata` | Os valores dos campos com que a tarefa foi lançada, tal como o formulário os guardava. Aplicam-se as mesmas permissões que num relançamento: a sua própria tarefa (ou todas as tarefas para um administrador ou uma função com `manageAllJobs`), um formulário que permita o relançamento, e a opção de função `allowJobRelaunch`. |
| `GET /api/v2/job/{id}/events` | Os eventos estruturados de uma tarefa de playbook (a partir da 7.3.0, para um playbook num runner AnsibleForms da 7.3.0 ou posterior): cada play, tarefa, resultado por host e o recap, com o seu `order`, `type`, `play`, `task`, `host`, `duration` e `time` |
| `GET /api/v2/job/{id}/events/{order}` | Um desses eventos com o seu `result` completo, tal como a janela **Resultado da tarefa** o mostra; `400` quando `order` não é um número inteiro, `404` quando a tarefa não tem esse evento |
| `GET /api/v2/job/{id}/node/{nodeId}` | Um nó de uma tarefa de workflow: `{ "node", "job", "extravars", "artifacts" }`, em que `job` é o ID da tarefa própria do nó, ou `null` quando o nó não foi executado. |
| `GET /api/v2/job/{id}/votes` | A partir da 7.12.0, os votos nas aprovações da tarefa, do mais antigo ao mais recente: `user`, `user_type`, `vote` (`approve` ou `reject`), `comment`, `created_at`, o `title` da aprovação e `round` (um id que os votos de uma mesma aprovação partilham). Um voto de um [delegado](../profile/approvals/delegating.html) tem também `on_behalf_of`, o utilizador por quem conta, e `on_behalf_via`, o grupo ou a função através de que chegou |
| `GET /api/v2/job/{id}/relaunch-options` | A partir da 7.7.0, o que um relançamento pode ser além do completo: `{ "failedHosts", "fromFailedNode" }` (ver abaixo); `403` para um utilizador que não pode relançar a tarefa |

---

## Outras ações

Estes endpoints atuam sobre uma tarefa existente:

| Chamada | Ação |
|---|---|
| `POST /api/v2/job/{id}/abort` | Abortar uma tarefa em execução ou em pausa, ou uma tarefa de workflow à espera num nó de aprovação. A partir da 7.14.0 uma tarefa de um formulário com `abortable: false` responde `403`, a menos que seja administrador |
| `POST /api/v2/job/{id}/pause` | Pausar uma tarefa de playbook ou de workflow em execução após o seu passo atual (consulte [Pausar e retomar](#pause-and-resume)) |
| `POST /api/v2/job/{id}/resume` | Retomar uma tarefa em pausa, ou retirar uma pausa ainda não alcançada |
| `POST /api/v2/job/{id}/relaunch` | Relançar uma tarefa, tal como foi executada ou com alterações (consulte [Relançar](../launch-validation/relaunching.html)) |
| `POST /api/v2/job/{id}/approve` | Aprovar uma tarefa que aguarda aprovação (consulte [Aprovar e rejeitar](#approve-and-reject)); a sua própria tarefa responde `403`, a menos que a sua aprovação defina `allowSelf: true` ou que seja administrador |
| `POST /api/v2/job/{id}/reject` | Rejeitar uma tarefa que aguarda aprovação |
| `GET /api/v2/job/{id}/download` | Descarregar a saída da tarefa |
| `DELETE /api/v2/job/{id}` | Eliminar uma tarefa |

Abortar, aprovar, rejeitar e eliminar respondem com uma mensagem, e um relançamento também com o ID da nova tarefa:

```json
{ "message": "Job has been relaunched with job id 43", "id": 43 }
```

Adicione `?verbose=true` a um relançamento para executar a nova tarefa em modo detalhado, com a opção de função `allowVerboseMode`. Uma tarefa que esteja no estado errado para a ação, por exemplo interromper uma tarefa que já terminou, responde `409`. O relançamento de uma tarefa executada em modo check é uma simulação sem ser preciso pedir.

### Aprovar e rejeitar

A partir da 7.12.0, ambas as chamadas aceitam um corpo opcional, com um comentário e, para um [delegado](../profile/approvals/delegating.html) de vários utilizadores, por quem é o voto:

```json
{ "comment": "Checked with the network team", "onBehalfOf": "local/jane" }
```

Uma aprovação pode não bastar. Enquanto a tarefa continuar à espera, a resposta contém `"waiting": true`:

| A aprovação | A resposta contém também |
|---|---|
| Precisa de mais aprovadores | `approvals`, quantos aprovaram, e `required`, quantos têm de aprovar |
| Tem uma etapa seguinte | `stage`, o número da etapa que começa, e `stages`, quantas existem |

Um segundo voto na mesma aprovação recebe `409`, e um utilizador que não é aprovador da etapa atual recebe `403`.

### Relançar parte de uma tarefa

A partir da 7.7.0, o corpo de um relançamento pode pedir só parte da tarefa, com uma de duas flags, nunca as duas:

| Corpo | A nova tarefa |
|---|---|
| `{ "failedHostsOnly": true }` | Corre só nos hosts em que a tarefa falhou, como faz **Nos hosts com falha** (consulte [Relançar nos hosts com falha](../jobs/actions.html#relaunch-on-the-failed-hosts)) |
| `{ "fromFailedNode": true }` | Relança uma tarefa de workflow que falhou a partir do seu nó com falha (consulte [Relançar a partir do nó com falha](../workflows/running.html#relaunch-from-the-failed-node)) |

Qualquer das flags vai com ou sem `values`. Uma nova execução nos hosts com falha responde também com os hosts:

```json
{ "message": "Job 44 re-runs the 2 failed host(s)", "id": 44, "failedHosts": ["web07", "web19"] }
```

Uma tarefa sem hosts com falha para voltar a correr, ou que não pode ser relançada a partir do seu nó com falha, responde `400` com o motivo. As duas flags juntas também respondem `400`.

Para saber de antemão que flag uma tarefa aceita, `GET /api/v2/job/{id}/relaunch-options` responde como a página da tarefa o lê:

```json
{ "failedHosts": ["web07", "web19"], "fromFailedNode": false }
```

`failedHosts` é `null` quando a tarefa não oferece nova execução nos hosts com falha, também quando falhou em todos os hosts, e `fromFailedNode` é `true` para uma tarefa de workflow que falhou e pode correr de novo a partir do seu nó com falha. `GET /api/v2/job/{id}` contém a mesma resposta como `relaunchOptions` para uma tarefa que terminou, `null` para um utilizador que não a pode relançar.

### Pausar e retomar

A partir da 7.10.0 duas chamadas sem corpo seguram uma tarefa entre dois passos e deixam-na continuar (consulte [Pausar tarefas](../jobs/pausing.html)):

```bash
curl -X POST https://af.example.com/api/v2/job/42/pause -H "Authorization: Bearer <token>"
curl -X POST https://af.example.com/api/v2/job/42/resume -H "Authorization: Bearer <token>"
```

Uma pausa responde assim que é pedida: a tarefa termina a sua tarefa Ansible (um playbook) ou os seus nós em execução (um workflow), e depois o seu `status` passa a `paused`. Um resume enviado antes disso retira a pausa, e a resposta indica-o com `withdrawn`:

```json
{ "message": "Pause taken back: the job runs on", "id": 42, "withdrawn": true }
```

Ambas são para o dono da tarefa, um administrador, ou uma função com `manageAllJobs`, não só `showAllJobLogs`. O `abortable: false` de um formulário recusa apenas a interrupção das suas tarefas, não a sua pausa nem a sua retoma.

Recusam com estas respostas:

| Resposta | Quando |
|---|---|
| `403` | A tarefa é de outro utilizador, e não é administrador nem tem `manageAllJobs` |
| `404` | Nenhuma tarefa tem este ID |
| `409` numa pausa | A tarefa não pode ser pausada, não está em execução, ou já foi pedida uma pausa ou um aborto |
| `409` num resume | A tarefa não está em pausa, ou não pode continuar: a mensagem diz porquê, e resta apenas interromper |

Só um playbook num runner do AnsibleForms e uma tarefa de workflow própria podem ser pausados. Uma tarefa de AWX, AAP, Ascender, Semaphore, Rundeck ou Jenkins, um multistep e um workflow aninhado noutro respondem `409`: aborte-os em vez disso.
