---
layout: default
title: "Tipus de credencial personalitzats"
parent: "Credencials"
nav_order: 4
translated_from: 829d0978737613bec8d6dd625ffaaa1d61ab4214
---

{% raw %}
# Tipus de credencial personalitzats
{: .no_toc }

Definir què demanen les teves credencials i què en rep un job
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors i dissenyadors de formularis: des de la 7.15.0, crea un tipus de credencial per a un servei que els [tipus integrats](types.html) no cobreixen.

---

## Com funciona

Un tipus de credencial diu quins camps demanen les seves credencials i com un job en rep els valors. Els tipus es creen al dissenyador i es guarden a git, en el format que AWX fa servir per als seus tipus personalitzats.

1. Marca **Tipus de credencial** a la pestanya **Ús** d'un [repositori](../repositories/config-as-code.html#the-usage-types). El poden tenir diversos repositoris.
2. Obre **Dissenyador &gt; Tipus de credencial**, tria **Nou tipus de credencial**, afegeix-hi els camps i què rep un job, i després desa i fes push. La vista prèvia mostra les dues coses.
3. A la [pàgina de credencials](list.html), el diàleg d'afegir ja llista el tipus pel seu nom. Omple'n els camps.
4. Anomena la credencial a les `credentials` d'un formulari, com qualsevol altra:

```yaml
- name: Open a ticket
  type: ansible
  playbook: ticket.yml
  credentials:
    snow: my-servicenow
```

---

## Definir un tipus

El dissenyador escriu això per tu, i la importació de YAML accepta un tipus exportat d'AWX. El fitxer pot tenir qualsevol nom, a qualsevol carpeta del repositori:

```yaml
controller_credential_types:
  - name: ServiceNow
    description: The ServiceNow API
    inputs:
      fields:
        - { id: host, label: Instance }
        - { id: token, label: API token, secret: true }
        - { id: ca, label: CA certificate, multiline: true }
      required: [host, token]
    injectors:
      extra_vars:
        snow_url: "https://{{ host }}/api"
      env:
        SN_TOKEN: "{{ token }}"
        SN_CA_FILE: "{{ tower.filename.ca }}"
      file:
        template.ca: "{{ ca }}"
```

| Clau | Significat |
|---|---|
| `name`, `description` | El nom que mostra el diàleg d'afegir, i una descripció opcional |
| `inputs.fields` | El que demana una credencial. `type` és `string` (per defecte) o `boolean`; `secret`, `multiline`, `choices`, `default` i `help_text` són opcionals |
| `inputs.required` | Els camps que no poden quedar buits |
| `injectors` | El que rep un job a més dels valors, vegeu [Què rep un job](#what-a-job-gets) |

---

## Què rep un job

El playbook sempre rep els valors sota el nom que el formulari dona a la credencial: `{{ snow.host }}` a l'exemple. El tipus pot afegir tres coses més:

| Part | Què dona | Runners |
|---|---|---|
| `extra_vars` | Variables del playbook | Tots |
| `env` | Variables de l'entorn del playbook | Només AnsibleForms |
| `file` | Fitxers, privats del job i eliminats quan acaba | Només AnsibleForms |

En els seus textos, `{{ host }}` és el valor d'un camp, i `{{ tower.filename }}` el camí del fitxer, o `{{ tower.filename.ca }}` per al de `template.ca`. Un fitxer pot anomenar el camí d'un altre. En un runner d'AWX, Semaphore, Rundeck o Jenkins, el job s'executa sense les variables d'entorn ni els fitxers, i la seva sortida ho diu.

---

## Convé saber

Aquestes regles eviten que un job s'executi amb l'inici de sessió equivocat:

- **Secrets**: els camps secrets es guarden xifrats, no es tornen a mostrar i s'emmascaren a la sortida del job, es diguin com es diguin.
- **Un tipus en ús** no es pot reanomenar ni treure, i el seu repositori no es pot suprimir ni desactivar.
- **Un job s'atura** dient el motiu quan el tipus ja no hi és, un camp obligatori no té valor o dues de les seves credencials donen valors diferents a la mateixa variable.
- **Variables rebutjades**: un tipus no pot definir les que canvien com s'executa el playbook o l'app, com `PATH`, `LD_*`, `PYTHON*`, `ANSIBLE_*` o les de l'app.
- **Tipus d'AWX**: els filtres i `{% if %}` no s'admeten; un tipus que en té es rebutja amb un missatge.
- **Magatzems de secrets**: una credencial personalitzada guarda els seus propis valors, no els llegeix d'un [magatzem de secrets](../secret-stores/).
- **Un runner anterior** a la 7.15.0 rebutja només els jobs que necessiten variables d'entorn o fitxers.
- **Un runner perdut**: quan reprens un playbook el runner del qual s'ha perdut, els seus fitxers es tornen a crear en camins nous. Fes servir sempre la variable del tipus, no una còpia del camí guardada amb `set_fact`.
{% endraw %}
