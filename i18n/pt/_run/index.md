---
layout: default
title: Como corre uma tarefa
nav_order: 1
permalink: /run/
translated_from: e624637a89f5073227ecd43e4b1c145676b65108
---

# Como corre uma tarefa
{: .no_toc }

De um formulário lançado ao contentor de um ambiente de execução
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: onde correm as tarefas do AnsibleForms, e as três partes desta secção que as levam até lá.

---

## De um formulário a um contentor

Um formulário lançado torna-se uma tarefa, e a tarefa percorre três passos do controlador até ao playbook que corre:

1. **O controlador** : verifica o formulário, guarda a tarefa e entrega-a a um runner, o que o formulário nomeia ou o predefinido do seu tipo
2. **O runner** : o runner próprio do AnsibleForms para playbooks e workflows, ou AWX, AAP, Ascender, Jenkins, Rundeck ou Semaphore
3. **O contentor** : o runner do AnsibleForms inicia para a tarefa um contentor da imagem de um ambiente de execução, removido no fim

O controlador não corre nenhum playbook ele próprio. O runner Node, obsoleto, corre cada playbook no seu próprio contentor, cuja
imagem é então o ambiente de execução, e um runner de outro produto corre os seus templates e jobs como esse produto o faz.

---

## Nesta secção

Cada grupo desta secção trata de uma dessas partes:

| Grupo | O que abrange |
|---|---|
| [Runners](../runners.html) | Os tipos de runner, adicionar um e aprovar um que pede para aderir, e as definições de um runner |
| [Runner AnsibleForms](../rte/runner/) | O runner próprio do AnsibleForms: os seus modos e definições, em Docker, Podman ou Kubernetes, e vários deles |
| [Ambientes de execução](../runtime-environments.html) | O que contém a imagem de uma tarefa, defini-la no Designer, o builder, os registos |
