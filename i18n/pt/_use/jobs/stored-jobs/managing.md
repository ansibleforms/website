---
layout: default
title: "A página de tarefas guardadas"
parent: "Tarefas guardadas"
nav_order: 2
translated_from: 16e22dc0b82ec264d3b7252c3514d4fe7b552eba
---

# A página de tarefas guardadas
{: .no_toc }

Encontrar, alterar, abrir e eliminar as tarefas guardadas
{: .fs-6 .fw-300 }

---

Para todos aqueles cuja função tem `allowStoredJobs`: a lista, e o que cada linha oferece.

**Tarefas > Guardados** lista as suas tarefas guardadas com o seu formulário, utilizador, visibilidade (**Privada** ou **Partilhada**) e datas de criação e de expiração. Um utilizador com `showSettings` vê as de todos. O que outros partilharam consigo não está aqui: encontra-o em **Carregar dos guardados** no respetivo formulário.

A partir da 7.6.0, `allowStoredJobs` sozinho abre **Tarefas > Guardados** e o seu botão **Nova tarefa guardada**, que antes também exigiam `showSettings` ou `allowScheduledJobs`. A sua lista **Formulário** oferece os formulários que as suas funções abrem; os utilizadores com `showSettings` ou `allowScheduledJobs` veem todos os formulários.

A partir da 7.7.0 a lista tem uma coluna ordenável **Última utilização**, que separa as tarefas guardadas em uso das abandonadas.

- **Editar** abre a página própria da tarefa guardada: os seus **Detalhes** (nome, descrição, formulário, utilizador, se é partilhada, quando foi criada e usada pela última vez, e quando é removida), os seus **Valores**, os valores dos campos guardados em YAML, que aí podem ser alterados e guardados, e as suas **Execuções**.
- **Abrir no formulário** abre o seu formulário com os valores guardados preenchidos; nada corre até submeter.
- **Eliminar** remove-a. Pode alterar e eliminar as suas próprias tarefas guardadas; os utilizadores com `showSettings` podem fazê-lo com qualquer uma.
