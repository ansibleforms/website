---
layout: default
title: "Guardar e carregar"
parent: "Tarefas guardadas"
nav_order: 1
translated_from: d36d758e375f574b555b98f93461278715017aad
---

# Guardar e carregar
{: .no_toc }

Guardar os valores de um formulário, e voltar a preenchê-lo com eles
{: .fs-6 .fw-300 }

---

Para todos aqueles cuja função tem `allowStoredJobs`: guardar os valores de um formulário, e carregá-los.

As tarefas guardadas mantêm os valores de um formulário para que os possa carregar de novo, em vez de preencher sempre os mesmos campos.

Para guardar, preencha o formulário, abra a lista pendente ao lado de **Submeter** e escolha **Guardar**. No painel que abre, com o título **Guardar** e o nome do formulário, introduza um **Nome**, uma **Descrição** opcional e quando é removida em **Removido** (consulte [Quando é removida](removal.html)), e clique em **Guardar**. Os campos de palavra-passe e de constantes nunca são guardados. A caixa de diálogo de um subformulário, como a linha de uma lista, tem os seus próprios **Carregar dos guardados** e **Guardar nos guardados**, e mantém valores inacabados sem os validar.

Para carregar, selecione **Carregar dos guardados** no topo do formulário. O painel lista as suas tarefas guardadas para esse formulário, com as suas datas de criação e de expiração; selecione uma para preencher o formulário com os seus valores. Nada corre até submeter.

A partir da 7.5.0 uma tarefa guardada pode ser partilhada. Continua a ser sua: os outros podem carregá-la, e só o próprio dono, ou um utilizador com `showSettings`, a pode alterar ou eliminar. Ambos os lados precisam de uma opção de função:

| Opção de função | O que permite |
|---|---|
| `allowStoredJobsShare` | Ligar **Partilhar com outros utilizadores** ao guardar, ou na página da tarefa guardada |
| `allowStoredJobsViewAll` | Ver as partilhadas de outros utilizadores em **Carregar dos guardados**, cada uma com o nome do seu dono |

Só os administradores as têm por predefinição. Os outros só veem uma tarefa guardada de um formulário que possam abrir, sem os seus valores de palavra-passe, e um formulário com `allowStoredJobSharing: false` desliga a partilha das suas tarefas guardadas.

A partir da 7.14.0 uma tarefa guardada não mantém nenhuma palavra-passe, a qualquer profundidade: as escritas nas linhas de uma lista, num subformulário YAML ou na caixa de diálogo de um subformulário, que se guardavam até à 7.13, também ficam de fora. As tarefas guardadas mais antigas são limpas no primeiro arranque depois da atualização. Uma cujo formulário não pode ser carregado é mostrada sem nenhum valor, indicada no registo e tentada de novo todos os dias e em cada arranque. As [cópias de segurança](../../production/backups.html) feitas antes, incluindo a feita antes da atualização, ainda contêm os valores antigos.

As tarefas guardadas ficam na base de dados do AnsibleForms (tabela `stored_jobs`), com o nome do formulário, o seu utilizador como `<type>/<username>` (por exemplo `local/admin`) e os valores em JSON. Um nome tem de ser único por utilizador e formulário; guardar uma segunda com o mesmo nome falha com "Já existe um formulário guardado com este nome."
