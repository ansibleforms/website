---
layout: default
title: "Constantes"
parent: "Ficheiros de formulário"
nav_order: 3
redirect_from:
  - /config/constants.html
translated_from: 8fd8db19654800dd11e73ed66ca364f927b2d479
---

# Constantes
{: .no_toc }

Valores que qualquer formulário pode reutilizar, sob controller_constants: em git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para designers: as constantes contêm os valores que muitos formulários partilham, o endereço de um servidor ou uma lista de datacenters, escritos uma vez e indicados em qualquer formulário.

---

## As constantes num repositório

As constantes são um mapa sob `controller_constants:`, lido do repositório com o tipo de utilização **Constantes**, no máximo um repositório.

```yaml
# constants/constants.yaml
controller_constants:
  SERVERX: 172.16.0.1          # $(SERVERX)
  VCENTER:
    fqdn: vcenter.demo.local   # $(VCENTER.fqdn)
    ip: 172.16.0.2
  DATACENTERS:
    - Amsterdam
    - Brussels
```

O tipo de utilização **Constantes** está em **Designer** no passo **Utilização** de um repositório (consulte [Os tipos de utilização](config-as-code.html#the-usage-types)). Qualquer ficheiro YAML do repositório, com qualquer nome e em qualquer pasta, que dê `controller_constants:` no nível de topo contém constantes: um ficheiro pode contê-las todas, ou podem estar repartidas por vários, cada constante dada uma só vez. Um repositório que ainda não contém nenhuma recebe as primeiras em `constants/constants.yaml`.

O valor de uma constante é livre: um texto, um número, um booleano, uma lista ou um mapa, aninhado à profundidade que quiser. A sua chave é o seu nome, único entre as chaves do mesmo nível.

Sem um repositório para elas, as constantes são ficheiros da pasta local [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH) a partir da 7.9.0, no mesmo formato, e um **Push** no Designer move-as para um repositório (consulte [Enviar conteúdo local](designer.html#pushing-local-content)).

---

## Como os formulários as usam

Todos os formulários têm todas as constantes, indicadas como se indica um campo, num [marcador](../expressions/placeholders.html): `$(SERVERX)`, ou uma parte de uma com `$(VCENTER.fqdn)`.

```yaml
- name: server
  type: expression
  expression: "'$(SERVERX)'"
- name: datacenter
  type: enum
  expression: "$(DATACENTERS)"
- name: vcenter
  type: local_out
  expression: "'$(VCENTER.fqdn)'"
```

Um marcador entra numa constante como entra num campo expression: `$(VCENTER)` dá o mapa inteiro (como expressão completa, só com `runLocal: true`), `$(VCENTER.fqdn)` um dos seus valores, `$(DATACENTERS[0])` o primeiro de uma lista. Um valor dos `varsFiles` do formulário é indicado da mesma forma, por isso mantenha os seus nomes distintos dos das constantes.

Uma constante não é por si só um extravar: o playbook recebe os campos do formulário, não as suas constantes. Para passar uma, dê-a a um campo, como faz o campo `local_out` `vcenter` acima (consulte [Expressões locais](../expressions/local.html)). Uma tarefa guardada nunca mantém uma constante, e lê a do momento. O mesmo faz um relançamento com alterações, ou com a validação no lançamento em `enforce`; qualquer outro relançamento [tal como foi executado](../launch-validation/relaunching.html#two-kinds-of-relaunch) volta a enviar os valores da primeira execução.

---

## Editá-las no Designer

A secção **Constantes** do Designer edita as constantes, com a [opção de função](role-options.html) `allowFormDesign`; sem ela ficam só de leitura. O seu explorador de ficheiros lista os ficheiros que dão `controller_constants:`, onde **Nova pasta** e **Novo ficheiro** acrescentam um e o × vermelho de uma linha elimina um. O ficheiro aberto mostra-se em três separadores:

| Separador | O que mostra |
|---|---|
| **Visual** | As constantes como estrutura em árvore: **Adicionar constante**, uma chave movida para cima ou para baixo, posta sob a chave de cima ou tirada da sua chave. **Adicionar subchave** está em **Editar constantes**, na barra de ferramentas |
| **YAML** | O ficheiro tal como está, com os seus comentários, com apenas a chave de topo `controller_constants:` |
| **Pré-visualização** | Cada constante com a sua referência, `$(NAME)`, para copiar, e os formulários que a usam |

**Guardar** escreve o ficheiro, e com um repositório a alteração espera pelo seu **Push**, como todas as gravações do Designer (consulte [Designer e push](designer.html)). Na secção Formulários, **Inserir constante** na barra de ferramentas coloca a referência de uma constante no cursor do YAML.
