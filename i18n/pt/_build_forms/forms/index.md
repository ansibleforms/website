---
layout: default
title: "Ficheiros de formulário"
nav_order: 1
has_children: true
has_toc: false
permalink: /forms/
translated_from: be11bc1ec463a1d1817d8771c0b65efb9b1a318b
---

# Ficheiros de formulário
{: .no_toc }

Definir os formulários que os seus utilizadores preenchem
{: .fs-6 .fw-300 }

---

## Desativar o envio enquanto um campo é inválido

Por predefinição, **Submeter** pode sempre ser premido, e um campo que falha a sua validação trava então o lançamento. A partir da 7.13.0, `disableSubmitWhenInvalid: true` mostra **Submeter** desativado enquanto um campo visível falhar, e a sua dica indica os campos (`Inválido ou em falta: Reason`).

```yaml
- name: Node maintenance
  type: ansible
  playbook: maintenance.yaml
  disableSubmitWhenInvalid: true
  fields:
    - name: reason
      type: text
      label: Reason
      required: true
```

- O menu ao lado de **Submeter** (agendar, executar mais tarde, guardar) fica desativado com ele.
- Enquanto uma expressão ou uma consulta é avaliada, o botão fica como estava.
- Num [assistente](wizard.html), o **Submeter** do último passo tem em conta todos os passos que são mostrados e não foram ignorados.
- No designer é o interruptor **Desativar o envio se inválido**, entre as opções do formulário no separador **Visual**.

A [referência](ansible.html#ansible_disableSubmitWhenInvalid) da propriedade tem um exemplo que bloqueia uma execução enquanto está em curso um processo em conflito.

---

Para autores de formulários: como se escrevem os formulários em YAML, de onde são carregados e as propriedades de cada tipo de formulário.

Os formulários são o núcleo do AnsibleForms. Cada formulário é uma interface web que recolhe dados do utilizador e, com esses dados, executa um playbook de Ansible, um template de AWX, AAP ou Ascender, um template de Semaphore, um job de Rundeck ou Jenkins, ou um [workflow](../workflows/).

Os formulários são definidos em ficheiros YAML na pasta de formulários. Cada ficheiro YAML contém um único formulário ou uma lista de formulários, e podem usar-se subpastas para os organizar.

**VÍDEO**: [Crie o seu primeiro formulário](https://www.youtube.com/watch?v=lIhYZ9Et5Ic)

---

## Compreender a estrutura de um formulário

Cada formulário do AnsibleForms é configurado com um conjunto de propriedades. **[Propriedades comuns](common.html)** enumera as propriedades que se aplicam a todos os tipos de formulário; as páginas de cada tipo descrevem as restantes.

---

## Como os formulários são carregados

O AnsibleForms carrega os formulários a partir das seguintes localizações:

1. **A PARTIR DE REPOSITÓRIOS** : todos os repositórios com o interruptor "Usar para formulários" ativado (são suportados vários repositórios)
   - Os formulários de todos os repositórios ativados são juntados automaticamente.
   - Em cada repositório procura-se primeiro uma subpasta `forms/`.
   - Se não existir nenhuma subpasta `forms/`, usa-se a raiz do repositório.
   - Os formulários criados no designer e ainda não enviados (push) são mantidos numa pasta de preparação ([`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH)) e carregados juntamente com eles.

2. **A PARTIR DA PASTA LOCAL** : a pasta local `forms/` ([`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH)), quando nenhum repositório tem "Usar para formulários" ativado

{: .warning }
> **Nota:** Quando "Usar para formulários" está ativado em vários repositórios, todos os seus formulários são juntados. Os nomes dos formulários têm de ser únicos entre repositórios para evitar conflitos.

---

## Formulários para algumas versões

Um formulário pode dizer para que versões do AnsibleForms é, com `appVersion`, um intervalo de versões escrito como no npm. Uma versão fora do intervalo não carrega o formulário: sem mosaico, lançamento, relançamento ou agendamento. Sem ele, um formulário é para todas as versões. *(adicionado na 7.9.0)*

| `appVersion` | para |
|---|---|
| `>=7.9` | 7.9 e posteriores |
| `<8` | versões anteriores à 8.0 (um formulário a ser retirado) |
| `7.9.x` | qualquer 7.9 |
| `7.9.2` | exatamente 7.9.2 |
| `>=7.5 <7.9` | a partir da 7.5, antes da 7.9 |
| `7.8.x \|\| >=7.10` | uma ou outra |

Uma release candidate conta como a sua versão: `7.9.0-rc.12` é `7.9.0`.

### O mesmo formulário, duas vezes

Um nome de formulário pode ser definido mais de uma vez quando cada cópia é para outras versões, assim um conjunto de formulários serve várias versões do AnsibleForms. A cópia para a versão em execução é carregada, as outras não. Uma cópia com `appVersion` ganha a uma sem. Cópias cujos intervalos partilham uma versão são duplicados, como antes: usa-se a primeira lida.

```yaml
# primeiro : as versões anteriores à 7.9 carregam esta cópia e ignoram a outra
- name: Create VM
  type: ansible
  roles: [default]
  playbook: create_vm.yaml
  fields: []
# 7.9 e posteriores : esta cópia
- name: Create VM
  type: ansible
  appVersion: ">=7.9"
  roles: [default]
  playbook: create_vm.yaml
  fields: []
```

As versões anteriores à 7.9 não conhecem `appVersion` e rejeitam um formulário que o tenha. Para elas, mantenha uma cópia **sem** `appVersion` e coloque-a **primeiro**, num ficheiro anterior ou mais acima no mesmo ficheiro: carregam-na e ignoram a outra cópia como duplicado.

O Designer mostra cada cópia, com o seu intervalo junto ao nome. Uma cópia que não é para a versão em execução não é validada por ela, que não pode saber o que outra versão aceita: pode editá-la e guardá-la, com um aviso de que nada a verifica.

---

## Onde um formulário é executado

O tipo de um formulário decide o tipo de [runner](../runners.html) em que a sua tarefa é executada: um runner AnsibleForms para `ansible`, um runner AWX para `awx`, `aap` e `ascender`, e um runner do seu próprio tipo para `semaphore`, `rundeck` e `jenkins`.

- `runner: <name>` no formulário escolhe um runner desse tipo pelo nome; sem ele, a tarefa é executada no runner predefinido do tipo.
- Um runner desativado em **Ligações > Runners** faz falhar a tarefa, quer o formulário o indique, quer seja o predefinido. A tarefa nunca recorre a outro runner.
- Quando uma das [funções](../repositories/roles/fields.html) do utilizador enumera `runners`, a tarefa só pode ser executada num runner que essa função enumere, caso contrário é recusada. As funções sem essa lista não a limitam, e um administrador nunca é limitado.

---

## Nesta secção

As páginas seguintes descrevem em detalhe as propriedades dos formulários:

| Página | O que abrange |
|---|---|
| [Tipos de formulário](../form-types.html) | As propriedades de cada tipo de formulário, dos playbooks de Ansible aos workflows |
| [Propriedades comuns](common.html) | Propriedades que se aplicam a todos os tipos de formulário (`name`, `description`, `appVersion`, `help`, `type`, `fields`) |
| [Categorias](../repositories/categories.html) | Agrupar os formulários na página Formulários |
| [Constantes](../repositories/constants.html) | Valores que todos os formulários podem reutilizar |
| [Assistente](wizard.html) | Dividir os dados de um formulário por várias páginas (funciona sobre qualquer tipo de formulário executável) |
| [Subform](subform.html) | Os subformulários só usam as propriedades comuns |
| [Pontos de aprovação](approval.html) | Colocar uma tarefa em pausa até ser aprovada (`approval`) |
| [Notificações](../notifications/jobs.html) | Enviar emails e mensagens para canais conforme o estado ou os eventos da tarefa (`notifications`), na secção Notificações |
| [Ações conforme o estado da tarefa](job-status-action.html) | Atuar sobre o formulário quando uma tarefa muda de estado (`onSubmit`, `onSuccess`, ...) |
