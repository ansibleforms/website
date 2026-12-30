---
layout: default
title: "El fitxer de workflow"
nav_order: 2
translated_from: b5663bdfc3255e414cf79ae523ba86f8c6d33d9b
---

# El fitxer de workflow
{: .no_toc }

La sintaxi del workflow, els tipus de node i les opcions d'execució de cada node
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## On són els fitxers de workflow

Els fitxers de workflow són fitxers YAML a la carpeta local de workflows i a cada repositori que es fa servir per a workflows.

- **La carpeta local** és [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), per defecte `workflows` dins de la carpeta persistent.
- **Un repositori** amb **Fer servir per a workflows?** activat es llegeix sencer, de manera que els seus fitxers de workflow poden estar a qualsevol carpeta. El dissenyador els torna a desar al repositori, i **Push** els envia al remot.

Es llegeix cada fitxer YAML que conté `controller_workflows` o `workflow_job_templates`, fins a sis carpetes de profunditat, i un fitxer pot contenir diversos workflows. Un fitxer dona una de les dues claus: un amb totes dues no es llegeix. Un formulari anomena un workflow pel seu `name`, així que mantén els noms únics: quan dos workflows comparteixen nom, una tasca que l'executa falla i demana que en reanomenis un.

---

## La sintaxi

Un fitxer de workflow s'escriu amb la sintaxi d'una exportació d'AWX, amb els workflows a `controller_workflows:` i els seus nodes a `related.workflow_nodes`. Un fitxer exportat d'AWX, a `workflow_job_templates:`, es llegeix tal com és:

```yaml
controller_workflows:
  - name: deploy-app
    description: Builds, approves and deploys the application
    extra_vars:
      app_name: orders-api
    related:
      workflow_nodes:
        - identifier: build
          unified_job_template:
            name: build.yaml
            type: job_template
          inventory:
            name: staging
          related:
            credentials:
              - name: deploy-ssh
            success_nodes:
              - identifier: approve
            failure_nodes:
              - identifier: notify
        - identifier: approve
          unified_job_template:
            name: Approve the deploy
            type: workflow_approval_template
            timeout: 3600
          related:
            success_nodes:
              - identifier: deploy
        - identifier: deploy
          unified_job_template:
            name: deploy.yaml
            type: job_template
          inventory:
            name: production
          limit: web
          job_tags: deploy
        - identifier: notify
          unified_job_template:
            name: notify.yaml
            type: job_template
```

També es llegeix la forma de la col·lecció `awx.awx`: `workflow_nodes` directament sota el workflow, i noms escrits com a cadenes simples (`inventory: staging`) en lloc de mapes (`inventory: {name: staging}`).

### El workflow

Una entrada de workflow té unes quantes claus pròpies, al costat dels seus nodes:

| Clau | Què és |
|---|---|
| `name` | El nom del workflow, el que indica el `workflow:` d'un formulari |
| `description` | Per a què serveix, es mostra al dissenyador |
| `extra_vars` | Variables que rep cada node; els valors del formulari hi tenen prioritat |
| `related.workflow_nodes` | Els nodes |

### Un node

Cada node té un identificador, el que executa i els seus enllaços:

| Clau | Què és |
|---|---|
| `identifier` | L'id del node: lletres, dígits, punts, guions, dos punts i guions baixos, únic dins del workflow |
| `unified_job_template.type` | Què executa el node: vegeu [tipus de node](#node-types) |
| `unified_job_template.name` | El playbook, el workflow, l'aprovació o el repositori que executa |
| `related.success_nodes` | Els nodes que s'executen quan aquest té èxit |
| `related.failure_nodes` | Els nodes que s'executen quan aquest falla |
| `related.always_nodes` | Els nodes que s'executen quan aquest ha acabat, sigui com sigui |
| `related.condition_nodes` | Els nodes que s'executen quan coincideix un valor que aquest ha passat: vegeu [enllaços condicionals](#conditional-links) |
| `all_parents_must_converge` | `true`: el node espera que s'activin tots els enllaços que hi arriben, no només un |

Els enllaços han d'anar endavant: un workflow els enllaços del qual fan un bucle no s'executa.

### Enllaços condicionals

Des de la 7.12.0 un enllaç també pot dependre del que el seu node ha passat amb `set_stats`, com fan els enllaços condicionals d'Ascender:

```yaml
- identifier: build
  unified_job_template:
    name: build.yaml
    type: job_template
  related:
    condition_nodes:
      - identifier: deploy-prod      # s'executa quan build ha passat target_env: prod
        trigger: success
        artifact_key: target_env
        operator: eq
        expected_value: prod
      - identifier: deploy-test      # s'executa quan ha passat un altre valor
        artifact_key: target_env
        operator: ne
        expected_value: prod
```

Cada entrada indica el node on porta i la seva condició:

| Clau | Què és |
|---|---|
| `identifier` | El node on porta l'enllaç; un node té com a màxim un enllaç cap a un altre, condicional o no |
| `trigger` | El resultat que espera: `success` (per defecte), `failure` o `always` |
| `artifact_key` | La clau que ha passat el node, obligatòria. Una que no ha passat no coincideix mai, tampoc amb `ne` |
| `operator` | `eq`, igual (per defecte), o `ne`, diferent |
| `expected_value` | El valor, llegit primer com a JSON, de manera que `true`, `3` o `["a"]` coincideixen amb el seu tipus; si no, es compara com a text |

Un enllaç la condició del qual no es compleix diu per què sota el seu node a la sortida, com ara `skipping: [deploy-prod] target_env ≠ prod`. Un node al qual no arriba cap enllaç no s'executa.

---

## Tipus de node

Un node executa una de quatre coses, anomenades com les anomena AWX:

| Tipus | Què executa el node |
|---|---|
| `job_template` | Un dels playbooks del dissenyador, com a tasca pròpia en un runner d'AnsibleForms; o, amb `runner:`, la plantilla o el job d'aquest runner |
| `workflow_job_template` | Un altre workflow, com a tasca de workflow filla; els workflows es poden niar fins a cinc nivells |
| `workflow_approval_template` | Una aprovació: la tasca del workflow espera fins que algú l'aprova o la rebutja |
| `project` | Un pull del repositori que indica (l'actualització de projecte d'AWX) |

Un node d'aprovació admet unes quantes claus més, sota el seu `unified_job_template`:

| Clau | Què és |
|---|---|
| `description` | El missatge de l'aprovació |
| `timeout` | Quant espera, en segons; `0` o cap: el `timeout` de l'aprovació del formulari, i sense ell espera el temps que calgui o, des de la 7.14.0, fins al [límit de temps](../forms/approval.html#a-time-limit) de la instància |
| `required_approvals` | Quants usuaris diferents han d'aprovar (des de la 7.12.0); cap: el `required` de l'aprovació del formulari, o si no un |
| `on_timeout` | Què fa quan s'esgota el temps (des de la 7.12.0): `approve`, o `deny`, que fa fallar el node; cap: l'`onTimeout` de l'aprovació del formulari |

Un sol rebuig fa fallar el node, i el workflow continua pels seus enllaços. Quan l'aprovació del formulari té etapes, són elles les que decideixen en lloc d'aquestes claus (vegeu [Aprovacions](running.html#approvals)).

---

## Opcions d'execució

Un node `job_template` admet les opcions d'un node d'AWX, al mateix node:

| Clau | Què fa |
|---|---|
| `inventory` | L'inventari contra el qual s'executa el playbook, pel seu nom, com l'`inventory:` d'un formulari |
| `related.credentials` | Les credencials: cadascuna arriba al playbook amb el seu propi nom, i la primera de tipus *SSH* també és l'accés amb què es connecta ansible. Una de tipus vault només obre els vaults |
| `limit` | Només s'executa en aquests hosts (`--limit`) |
| `job_tags` | Només executa les tasques amb aquestes etiquetes (`--tags`) |
| `skip_tags` | Omet les tasques amb aquestes etiquetes (`--skip-tags`) |
| `verbosity` | De `0` a `5`: el nombre de `-v` |
| `diff_mode` | `true`: mostra els canvis (`--diff`) |
| `job_type` | `check`: una simulació (`--check`); `run` o res: una execució real |
| `extra_data` | Variables que rep aquest node, per sota de les `extra_vars` del workflow i dels valors del formulari |

La tasca del node rep els valors del formulari com a extra vars. Els valors del formulari tenen prioritat sobre les `extra_vars` del workflow, que tenen prioritat sobre l'`extra_data` del node, com passa amb les respostes d'un survey a AWX.

---

## Claus pròpies d'AnsibleForms

Quatre claus d'un node són pròpies d'AnsibleForms, i AWX les ignora, de manera que un workflow pot fer el que fa un formulari multipas:

| Clau | Què fa |
|---|---|
| `runner` | En un node `job_template`, executa la plantilla o el job d'aquest runner en lloc d'un playbook del dissenyador: AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins. Un runner d'AnsibleForms hi executa el playbook del node. Un mateix workflow els pot combinar. |
| `playbook_repository` | En un node de playbook, el repositori des de l'arrel del qual s'executa el seu playbook, com el `playbookRepository` d'un formulari (des de la 7.8.0): el playbook del node s'indica llavors des d'aquesta arrel (`playbooks/site.yml`). `__self__` és el repositori on és el fitxer del workflow. Vegeu [Un repositori amb l'estructura pròpia d'Ansible](../repositories/ansible-layout.html) |
| `if_extra_var` | El node només s'executa quan aquesta extra var de la tasca, com ara un camp del formulari, és `true`, com l'`ifExtraVar` d'un pas d'un formulari multipas. Si no es compleix, el node s'omet, i el que el segueix s'executa com després d'un èxit. No en un node d'aprovació, que sempre s'executa. |
| `extra_vars_key` | El node només rep aquesta clau de les extra vars, amb l'usuari copiat a dins, com la `key` d'un pas multistep |

En un runner de plantilles, `unified_job_template.name` és la plantilla o el job que cal executar, i el `limit`, els `job_tags`, el mode check i el mode diff del node es passen tal com els passaria un formulari del tipus d'aquest runner. Una `verbosity` superior a `0` activa el `verbose` del formulari, i `skip_tags` no es passa. Només un runner d'AWX (AWX, AAP o Ascender) rep l'inventari del node, i les credencials com a credencials d'AWX; Semaphore, Rundeck i Jenkins reben les credencials com els `credentials` d'un formulari.
