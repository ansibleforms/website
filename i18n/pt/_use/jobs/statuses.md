---
layout: default
title: "Estados das tarefas"
parent: "Tarefas"
nav_order: 1
translated_from: 6dbf177840b6392d491a552080faaf9e9733f315
---

# Estados das tarefas
{: .no_toc }

Todos os estados que uma tarefa pode ter, e o que pode fazer com uma tarefa em cada um
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Os estados
{: #job-statuses }

O AnsibleForms define os seguintes estados numa tarefa. A lista mostra cada estado como uma etiqueta colorida:

| Estado | Significado | O que pode fazer |
|---|---|---|
| `running` | A tarefa está em execução, ou uma tarefa aprovada ou em pausa foi retomada | Acompanhar a sua saída, interrompê-la, pausar um playbook ou um workflow |
| `approve` | A tarefa espera num [ponto de aprovação](../forms/approval.html) antes de correr, antes de um passo de um multistep, ou num nó de aprovação de um workflow | Aprove-a ou rejeite-a, se for um dos seus aprovadores; a partir da 7.14.0 interrompa um workflow num nó de aprovação, se puder interromper a tarefa |
| `paused` | A tarefa espera entre dois passos: alguém a [pausou](pausing.html), ou o seu runner reiniciou sob um playbook | Retomá-la, interrompê-la. Em pausa mais tempo do que [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) (24 horas por predefinição), é interrompida |
| `success` | O playbook, o template ou todos os passos terminaram sem erros | Ver a saída, relançar, eliminar |
| `failed` | A tarefa terminou com um erro, ou o próprio lançamento falhou | Ver a saída para saber porquê, relançar, eliminar |
| `warning` | O playbook terminou mas [requer atenção](#a-job-that-needs-attention): alguém tem de lhe dar seguimento. Ou um multistep terminou, mas falhou um passo que tem `continue` definido | Ler o motivo na página da tarefa, dar-lhe seguimento, relançar, eliminar |
| `aborted` | A tarefa foi interrompida a partir do AnsibleForms, ficou em pausa demasiado tempo, ou foi cancelada no runner em que corria, como o AWX | Ver a saída, relançar, eliminar |
| `rejected` | Um aprovador rejeitou a tarefa, ou a partir da 7.12.0 a sua aprovação expirou; o que aguardava a aprovação nunca correu | Ver a saída, relançar, eliminar |
| `abandoned` | O AnsibleForms deixou de seguir a tarefa (consulte [Tarefas abandonadas](cleanup.html#abandoned-jobs)) | Verificar os hosts geridos, relançar, eliminar |

`running` é azul, `success` verde e lê-se **Bem-sucedidas**, e `failed` vermelho. `approve` lê-se **À espera de aprovação** e, tal como `paused`, é laranja, para que uma tarefa à espera de uma pessoa se distinga das paradas; `warning` lê-se **Requer atenção**, e tal como `aborted` e `rejected` é âmbar. `abandoned` é cinzento: ninguém a parou, o que a executava desapareceu.

---

## Uma tarefa que requer atenção

A partir da 7.8.0, um playbook que terminou como previsto, mas que deixa trabalho para um operador (uma aprovação noutro sítio, um passo manual, uma aplicação parcial), pode terminar a sua tarefa como **Requer atenção** (`warning`) com uma mensagem, em vez de um `failed` que parece automação avariada ou de um `success` que esconde o que falta fazer. O playbook indica-o de uma de duas formas:

* um **ficheiro de estado** junto ao playbook, `<playbook_dir>/.joblogs/job_status_<jobid>.yml` (ou `.yaml`), num runner AnsibleForms, que o lê assim que o playbook termina e depois remove-o
* **`set_stats`** com a chave `af_job_status`, num runner AnsibleForms e no AWX, AAP ou Ascender

{% raw %}
```yaml
# .joblogs/job_status_{{ __ansibleforms__.job.id }}.yml
status: attention        # or warning ; success leaves the job a success
message: >               # required : one line
  Follow-up required: 3 items are waiting for operator approval.
detail:                  # optional : anything
  - id: 1
    action: create
    object: group-a
```

```yaml
- name: Ask for attention
  ansible.builtin.set_stats:
    data:
      af_job_status:
        status: attention
        message: "3 items wait for operator approval"
```
{% endraw %}

O AnsibleForms passa o ID da tarefa nas extravars (`__ansibleforms__.job.id`), para que o playbook possa construir o caminho do ficheiro. O ficheiro prevalece quando um playbook faz as duas coisas.

* Só um playbook **bem-sucedido** pode terminar como Requer atenção: uma tarefa falhada fica `failed` e uma interrompida `aborted`, diga o ficheiro o que disser
* Um ficheiro inválido (sem mensagem, outro estado, YAML com erros) é ignorado: a tarefa continua bem-sucedida, e a sua saída explica porquê numa linha `[WARNING]`
* A mensagem aparece na página da tarefa numa caixa âmbar, com o detalhe recolhido por baixo como YAML, como tooltip do estado na lista, e na última linha da saída da tarefa. **Requer atenção** em **Passado** no menu de tarefas lista estas tarefas
* As [notificações](../notifications/jobs.html) com `onStatus: [warning]` são enviadas para estas tarefas; o mail e os canais levam a mensagem, um webhook como [{% raw %}`{{statusMessage}}`{% endraw %}](../notification-channels/webhook.html)
* Num multistep, um passo que requer atenção é dado como concluído e o passo seguinte é executado; o multistep passa então também a requerer atenção. Num [workflow](../workflows/), a tarefa conta como bem-sucedida para o nó seguinte

As tarefas de Semaphore, Rundeck e Jenkins não podem terminar como Requer atenção.
