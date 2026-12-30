---
layout: default
title: "Executar un workflow"
nav_order: 4
translated_from: e7891abb83b04d3aa2070ca755fe5d694cc40a13
---

# Executar un workflow
{: .no_toc }

Llança un workflow des d'un formulari i segueix-lo a la pàgina de tasques
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## El formulari

Un formulari de [tipus `workflow`](../forms/workflow.html) llança un workflow, indicat amb `workflow:` com es fa amb un playbook: pel seu **fitxer** a la carpeta de workflows, amb les seves subcarpetes (`team/deploy-app.yml`), o pel **nom** del workflow dins del fitxer (`deploy-app`):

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

Els camps del formulari arriben a cada node com a extra vars, i també les seves [`credentials`](../forms/workflow.html#workflow_credentials), amb els noms que els dona el formulari, igual que els d'un formulari multipas arriben als seus passos:

```yaml
- name: Provision NAS storage
  type: workflow
  workflow: nas.yml
  credentials:
    ontap: ontap_automation   # every node's playbook gets `ontap`
```

Les credencials pròpies d'un node, definides al fitxer de workflow, arriben al seu playbook amb el seu propi nom i guanyen si tots dos fan servir el mateix nom. A la pestanya Visual d'un formulari al dissenyador, **Workflow** és una llista dels fitxers de workflow del dissenyador.

Un nom de fitxer sol també es troba en una subcarpeta, quan només un fitxer el té. Dos workflows amb el mateix nom aturen un formulari que l'indica pel nom, i el dissenyador avisa quan deses el segon: reanomena'n un, o indica'n el fitxer. Un fitxer que conté diversos workflows no es pot indicar ell mateix: indica el workflow que cal executar. Un workflow que no es pot trobar fa que la tasca acabi fallida, amb el motiu a la sortida.

---

## La tasca

Una tasca de workflow s'executa al controlador, i cada node de playbook s'executa com una tasca pròpia, filla de la tasca del workflow, igual que els passos d'un formulari multipas: un playbook del dissenyador en un runner d'AnsibleForms o, per a un node amb un `runner:`, la plantilla o el job d'aquest runner a AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins (vegeu [On s'executa un node](designer.html#where-a-node-runs)). La pàgina de la tasca dibuixa el workflow en directe: cada node amb el color del seu estat, els enllaços que s'han activat i els nodes que no s'executaran. Les dades de la part superior indiquen el workflow en lloc d'un playbook.

- **Fes clic en un node** que hagi acabat per obrir-ne la sortida en un diàleg.
- **La sortida** conté la sortida de cada node sota una capçalera `WORKFLOW NODE [identifier] (status) #n`, en l'ordre en què han acabat els nodes. A sota, un enllaç condicional que no s'ha seguit diu per què, com ara `skipping: [deploy-prod] target_env ≠ prod`.
- **Mostra les extravars** i **Mostra els artefactes**, a la capçalera de cada node a la sortida i al diàleg que s'obre des del graf, mostren les extravars i els artefactes propis d'aquest node (`{}` si no en té), en JSON o YAML, amb un botó Copia.

Les extravars d'un node contenen el que li han passat els nodes anteriors, i els seus artefactes, el que el seu playbook ha recollit amb `set_stats`. Els dos botons segueixen les [opcions de rol](../repositories/role-options.html) `showExtravars` i `showArtifacts`. Les mateixes dades s'obtenen de `GET /api/v2/job/{id}/node/{nodeId}`, per a qualsevol que pugui veure la tasca.

La tasca falla quan un node ha fallat i res no ho ha gestionat, segons la regla d'AWX; si no, té èxit.

---

## Aprovacions

Un node d'aprovació reté la tasca del workflow fins que algú hi respon. Quan el workflow arriba a un node d'aprovació, l'estat de la tasca passa a **Esperant aprovació**: es mostra a la campana i a la pàgina de la tasca, com un [punt d'aprovació](../forms/approval.html) d'un formulari. El nom del node és el títol de l'aprovació, i la seva descripció, el missatge; la resta surt de l'`approval` del formulari:

- els seus `roles` i, des de la 7.12.0, els seus `groups` i `users`, decideixen qui la pot aprovar o rebutjar, i `allowSelf`, si qui l'ha llançada també la pot aprovar;
- els seus `required`, `timeout` i `onTimeout` (des de la 7.12.0) diuen quants han d'aprovar i quant espera, tret que el node defineixi els seus propis `required_approvals`, `timeout` i `on_timeout` (vegeu [Tipus de node](file.html#node-types)); sense cap d'ells s'aplica el [límit de temps](../forms/approval.html#a-time-limit) de la instància, des de la 7.14.0;
- les seves `stages` (des de la 7.12.0) s'executen a cada node d'aprovació, i llavors no es fan servir el quòrum ni el temps límit propis del node;
- la sol·licitud s'envia a les seves `notifications` i `channels`.

Un formulari de workflow sense `approval` també reté la tasca en un node d'aprovació, però llavors només un admin la pot aprovar. Una tasca de workflow espera una sola aprovació alhora: els altres nodes d'aprovació als quals s'arriba mentrestant fan cua darrere, mentre les altres branques continuen.

- **Aprovada**: el node té èxit i el workflow continua pels seus enllaços *si té èxit*.
- **Rebutjada**: el node falla i el workflow continua pels seus enllaços *si falla*.
- **Temps esgotat** sense resposta: el node també falla, o té èxit quan el seu temps límit aprova.

---

## Avortar

**Avorta** en una tasca de workflow en execució l'atura: les tasques dels nodes en curs s'avorten, no comença res més, i l'aprovació que estigui esperant es cancel·la. Des de la 7.14.0 una tasca de workflow que espera una aprovació també té **Avorta**, per a qui pot [avortar la tasca](../jobs/actions.html#abort-a-job), no per a algú que només la pot aprovar; fins a la 7.13, fes que es rebutgi l'aprovació, o avorta la tasca a través de l'[API](../api/jobs.html). Per retenir un workflow en lloc d'aturar-lo, [posa'l en pausa](../jobs/pausing.html) (des de la 7.10.0): els seus nodes en curs acaben, i no comença res més fins que es reprèn.

---

## Rellançar des del node fallit

A partir de la 7.7.0 una tasca de workflow fallida es pot rellançar des del seu node fallit, conservant els nodes que han acabat bé. **Rellança la tasca** a la pàgina de la tasca té llavors un desplegable amb **Des del primer node**, el rellançament complet, i **Des del node fallit**. La tasca nova passa per la mateixa aprovació, validació de llançament i permisos que qualsevol [rellançament](../jobs/actions.html#relaunch-a-job):

- **Els nodes que han acabat bé** no executen res. El graf els mostra atenuats, *de l'execució anterior*, i la sortida té un encapçalament `WORKFLOW NODE [identifier] (successful) #n carried over` per a cadascun, sense sortida de node per obrir.
- **El que han passat** continua arribant als nodes de després: els seus artefactes de `set_stats` es desen amb la tasca i es transmeten.
- **L'execució comença** al node o nodes fallits, i continua pels enllaços del workflow com ho faria una primera execució.
- **La pàgina de la tasca** mostra la tasca que ha tornat a executar com a **rellançament de**, **Node fallit** com a **reexecutat des de**, i els seus **nodes pendents**. La seva sortida comença amb `ok: [Relaunch of job N from its failed node: 2 node(s) carried over]`.

Una tasca de workflow d'AnsibleForms ofereix **Des del node fallit** només quan es compleix cadascuna d'aquestes condicions; si no, **Rellança la tasca** és el botó simple:

| Condició | Per què |
|---|---|
| La tasca ha fallat, amb un node que ha fallat i un altre que ha acabat bé | Sense cap node per conservar, és el rellançament complet |
| La tasca s'ha executat a la 7.7.0 o posterior | A partir de la 7.7.0 una tasca de workflow desa cada node tal com ha acabat, amb el que ha passat |
| El workflow és el mateix que quan es va executar la tasca | La tasca en desa un hash: un node, enllaç, extra var o nom canviat ofereix només el rellançament complet |

Una tasca de workflow que s'ha executat a Ascender fa servir el rellançament dels nodes fallits propi d'Ascender, que conserva igualment els nodes que han acabat bé. AWX i AAP no tenen aquest rellançament, de manera que les seves tasques de workflow només ofereixen el rellançament complet, com les tasques multistep.
