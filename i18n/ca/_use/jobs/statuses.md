---
layout: default
title: "Estats de les tasques"
parent: "Tasques"
nav_order: 1
translated_from: 6dbf177840b6392d491a552080faaf9e9733f315
---

# Estats de les tasques
{: .no_toc }

Tots els estats que pot tenir una tasca, i què pots fer amb una tasca en cadascun
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Els estats
{: #job-statuses }

AnsibleForms assigna els estats següents a una tasca. La llista mostra cada estat com una etiqueta de color:

| Estat | Significat | Què pots fer |
|---|---|---|
| `running` | La tasca s'està executant, o una tasca aprovada o en pausa s'ha reprès | Seguir-ne la sortida, avortar-la, posar en pausa un playbook o un workflow |
| `approve` | La tasca espera en un [punt d'aprovació](../forms/approval.html) abans d'executar-se, abans d'un pas d'una tasca multipas, o en un node d'aprovació d'un workflow | Aprova-la o rebutja-la, si n'ets un dels aprovadors; des de la 7.14.0 avorta un workflow en un node d'aprovació, si pots avortar la tasca |
| `paused` | La tasca espera entre dos passos: algú l'ha [posada en pausa](pausing.html), o el seu runner s'ha reiniciat sota un playbook | Reprendre-la, avortar-la. Si continua en pausa més de [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) (24 hores per defecte), s'avorta |
| `success` | El playbook, la plantilla o tots els passos han acabat sense errors | Veure'n la sortida, rellançar-la, suprimir-la |
| `failed` | La tasca ha acabat amb un error, o ha fallat el llançament mateix | Veure'n la sortida per saber per què, rellançar-la, suprimir-la |
| `warning` | El playbook ha acabat però [cal atenció](#a-job-that-needs-attention): algú n'ha de fer el seguiment. O un multistep ha acabat, però ha fallat un pas que té `continue` definit | Llegir-ne el motiu a la pàgina de la tasca, fer-ne el seguiment, rellançar-la, suprimir-la |
| `aborted` | La tasca s'ha avortat des d'AnsibleForms, ha estat massa temps en pausa, o s'ha cancel·lat al runner on s'executava, com ara AWX | Veure'n la sortida, rellançar-la, suprimir-la |
| `rejected` | Un aprovador ha rebutjat la tasca o, des de la 7.12.0, la seva aprovació ha esgotat el temps; el que esperava l'aprovació no s'ha executat mai | Veure'n la sortida, rellançar-la, suprimir-la |
| `abandoned` | AnsibleForms ha deixat de seguir la tasca (vegeu [Tasques abandonades](cleanup.html#abandoned-jobs)) | Comprovar els hosts gestionats, rellançar-la, suprimir-la |

`running` és blau, `success` és verd i diu **Correctes**, i `failed`, vermell. `approve` diu **Esperant aprovació**, i tant ell com `paused` són taronja, de manera que una tasca que espera una persona es distingeix de les aturades; `warning` diu **Cal atenció**, i tant aquest com `aborted` i `rejected` són ambre. `abandoned` és gris: ningú no l'ha aturada, el que l'executava ha desaparegut.

---

## Una tasca que requereix atenció

Des de la 7.8.0, un playbook que ha acabat tal com estava previst, però que deixa feina per a un operador (una aprovació en un altre lloc, un pas manual, una aplicació parcial), pot acabar la seva tasca com a **Cal atenció** (`warning`) amb un missatge, en lloc d'un `failed` que sembla una automatització trencada o d'un `success` que amaga el que queda per fer. El playbook ho indica d'una de dues maneres:

* un **fitxer d'estat** al costat del playbook, `<playbook_dir>/.joblogs/job_status_<jobid>.yml` (o `.yaml`), en un runner d'AnsibleForms, que el llegeix quan el playbook acaba i després l'elimina
* **`set_stats`** amb la clau `af_job_status`, en un runner d'AnsibleForms i en AWX, AAP o Ascender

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

AnsibleForms passa l'id de la tasca a les extravars (`__ansibleforms__.job.id`), perquè el playbook pugui construir el camí del fitxer. El fitxer guanya quan un playbook fa totes dues coses.

* Només un playbook que ha **acabat correctament** pot acabar com a Cal atenció: una tasca fallida es queda `failed` i una avortada `aborted`, digui el que digui el fitxer
* Un fitxer que no és vàlid (sense missatge, un altre estat, YAML trencat) s'ignora: la tasca continua sent correcta, i la seva sortida n'explica el motiu en una línia `[WARNING]`
* El missatge es mostra a la pàgina de la tasca en un quadre ambre, amb el detall plegat a sota com a YAML, com a tooltip de l'estat a la llista, i a l'última línia de sortida de la tasca. **Cal atenció** a **Passat** al menú de tasques llista aquestes tasques
* Les [notificacions](../notifications/jobs.html) amb `onStatus: [warning]` s'envien per a aquestes tasques; el correu i els canals porten el missatge, un webhook com a [{% raw %}`{{statusMessage}}`{% endraw %}](../notification-channels/webhook.html)
* En un multistep, un pas que requereix atenció es dona per superat i s'executa el pas següent; aleshores el multistep també requereix atenció. En un [workflow](../workflows/), la tasca compta com a correcta per al node següent

Les tasques de Semaphore, Rundeck i Jenkins no poden acabar com a Cal atenció.
