---
layout: default
title: "Editar no designer"
nav_order: 3
translated_from: 47a04052e34fec221e7af197577fd25a8121feb3
---

# Editar no designer
{: .no_toc }

Desenhar um workflow e experimentá-lo sem executar nada
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## A secção Fluxos de trabalho

**Designer > Fluxos de trabalho** lista os ficheiros de workflow num explorador de ficheiros, com os separadores YAML, Visual e Pré-visualização de todas as secções do [designer](../designer/).

- **Novo workflow** na barra de ferramentas cria um ficheiro de workflow, com um workflow vazio para começar.
- **YAML** mostra o ficheiro tal como está escrito. Os comentários e a ordem das chaves também são mantidos pelos outros separadores.
- **Visual** desenha cada workflow do ficheiro como um grafo, com o seu nome e descrição por baixo. Um ficheiro com dois workflows mostra ambos, um por baixo do outro, cada um com **Remover workflow**.
- **Pré-visualização** é um ensaio do workflow: consulte [Experimentá-lo](#trying-it-out).

Os problemas são listados por cima do grafo, cada um com uma ligação que abre o YAML na sua linha: uma ligação a um nó que não existe, um ciclo, um playbook, inventário, credencial, runner ou repositório que o designer não conhece.

---

## O grafo

O grafo lê-se da esquerda para a direita, de **START** até aos últimos nós. Cada nó mostra o seu identificador e, por baixo, o que executa; as ligações têm a cor do que as faz disparar, como diz a legenda dentro do grafo: em caso de sucesso, em caso de falha, sempre e, a partir da 7.12.0, sob condição. Passar o rato sobre uma ligação condicional mostra a sua condição.

- **Clique em START** para adicionar um primeiro nó: um nó sem pai, que corre assim que o workflow arranca.
- **Clique num nó** para o editar.
- **Clique numa ligação** para mudar o que a faz disparar, com a condição de uma condicional, ou para a remover.

---

## Adicionar um nó

Um nó novo adiciona-se com um assistente. Clique em START para o primeiro, ou num nó e, no seu separador **Executa a seguir**, num botão em **Ligar a um novo nó:**: **Em caso de sucesso**, **Em caso de falha**, **Sempre** ou **Sob condição**.

1. **O que executa**: o identificador do nó, **Executa** (que tipo de nó é e, para um nó de playbook, onde corre) e o que executa: um playbook ou um modelo ou job, um workflow, uma aprovação, ou um repositório. Uma aprovação tem o seu **Tempo limite (segundos)**, **Aprovações necessárias** e **Ao expirar**; os outros a condição (**Corre quando**) e **Valores de** (consulte [Chaves próprias do AnsibleForms](file.html#ansibleforms-own-keys) e [Onde corre um nó](#where-a-node-runs)).
2. **Como corre**, para um nó que executa um playbook, um modelo ou um job: as definições de execução (consulte [o ficheiro do workflow](file.html#run-settings)). São, para um nó de playbook, o **Repositório** a partir do qual corre o seu playbook (com vários repositórios de playbooks; **Repositório deste workflow (name)** é aquele em que está o ficheiro do workflow), o inventário, as credenciais, o limite, as etiquetas, a verbosidade, o modo check e o modo diff.
3. **Para onde vai**: o nó depois do qual corre, em que caso, com a condição de uma ligação **Sob condição**, e **Todos os pais têm de convergir**.

**Criar** adiciona o nó ao YAML.

---

## Onde corre um nó

**Executa** diz o que um nó executa e onde, numa só lista: **Playbook num runner AnsibleForms**, **Modelo no AWX**, **Modelo no Semaphore**, **Job no Rundeck**, **Job no Jenkins** e depois **Workflow**, **Aprovação** e **Pull de repositório**.

| Executa | O campo por baixo | Runner |
|---|---|---|
| **Playbook num runner AnsibleForms** | **Playbook**: um playbook do designer | **O runner predefinido**, ou um runner AnsibleForms pelo nome |
| **Modelo no AWX** (incluindo AAP e Ascender) | **Modelo**: o nome do modelo, escrito à mão | os runners AWX, cada um com a sua variante |
| **Modelo no Semaphore** | **Modelo**: o nome do modelo, escrito à mão | os runners Semaphore |
| **Job no Rundeck** | **Job**: o nome do job, escrito à mão | os runners Rundeck |
| **Job no Jenkins** | **Job**: o nome do job, escrito à mão | os runners Jenkins |

- **Playbook num runner AnsibleForms** é sempre oferecido; os outros só quando a instância tem um [runner](../runners.html) desse tipo.
- **Runner** lista só os runners desse tipo, com o predefinido marcado e pré-selecionado (ou o primeiro por nome).
- Escolher outro sítio limpa o que o nó executa, para que seja escolhido de novo.
- Um nó cujo runner o designer não conhece mostra **Modelo ou job em** esse runner.

O ficheiro do workflow não muda: um nó destes é um nó `job_template` com um `runner:` (consulte [Chaves próprias do AnsibleForms](file.html#ansibleforms-own-keys)).

---

## Editar um nó

Clicar num nó abre a sua caixa de diálogo, em quatro separadores, três para um nó que não executa nenhum playbook, modelo ou job:

| Separador | O que contém |
|---|---|
| **O que executa** | O identificador, **Executa**, o que executa, o runner de um playbook, modelo ou job, **Corre quando** e **Valores de**; para uma aprovação, o seu tempo limite e as suas aprovações necessárias |
| **Como corre** | As definições de execução, com o **Repositório** de um nó de playbook; as credenciais escolhem-se de uma lista, cada uma adicionada ao ser escolhida |
| **Corre depois de** | As ligações para o nó, e **Todos os pais têm de convergir** |
| **Executa a seguir** | As ligações que saem dele, com **Ligar a um nó existente:** e **Ligar a um novo nó:** |

**Ver em YAML** abre o YAML no nó, e **Remover nó** remove-o com as suas ligações. Cada alteração é escrita no YAML de imediato; **Guardar** guarda o ficheiro.

---

## Experimentá-lo

O separador **Pré-visualização** percorre o workflow sem lançar nada, segundo as regras do AWX. Todos os nós começam como sucesso. Clique num nó para o fazer falhar, e clique de novo para o fazer ter sucesso; o grafo mostra então que nós correriam, quais não correriam e se o workflow falharia. Uma ligação condicional começa como não correspondente; clique nela para a mudar para **corresponde** e de volta. **Repor** faz com que todos os nós voltem a ter sucesso.
