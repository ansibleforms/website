---
layout: default
title: "Análises"
nav_order: 6
translated_from: e6160dacfb4bb80df04dd31af390c4d1b1b779ed
---

# Análises
{: .no_toc }

O balanço dos últimos dias: as execuções, as alterações, as falhas e as aprovações
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

A partir da 7.14.0 as páginas de Análises fazem as contas das tarefas de um período. O [período, o gráfico e a tabela](./#the-period) funcionam da mesma forma em todas elas.

---

## Execuções de formulários

Quantas vezes cada formulário é executado, quantas execuções têm êxito e quanto demoram. Uma execução é uma tarefa que terminou; os passos de um formulário multistep ou de um workflow não contam por si:

| Cartão | O que mostra |
|---|---|
| **Execuções** | As tarefas que terminaram, seja como for |
| **Taxa de sucesso** | A parte que teve êxito, de entre as que tiveram êxito ou falharam. Uma tarefa que terminou com um aviso conta como bem-sucedida |
| **Execuções falhadas** | As tarefas que falharam |
| **Duração média** | Quanto demoraram as execuções bem-sucedidas, sem o tempo em que estiveram em pausa |
| **Espera média** | Quanto tempo as tarefas esperaram por um runner |

O gráfico mostra as execuções pela forma como terminaram: bem-sucedidas, falhadas, interrompidas, rejeitadas ou abandonadas. A tabela tem uma linha para cada formulário, com os mesmos números, a sua execução mais longa, quantos utilizadores o executaram, quem o executou mais vezes e a sua última execução.

A página abrange todas as tarefas ainda guardadas, também as anteriores à 7.14.0. Só a espera é registada a partir da 7.14.0.

---

## Alterações nos hosts

O que as tarefas alteraram em cada host. Os cartões contam as alterações, e os hosts, as tarefas e os formulários de onde vêm. Uma alteração é um passo que o Ansible comunica como alterado, e uma tarefa em [check mode](../jobs/actions.html#check-mode) não tem nenhuma.

A tabela tem uma linha para cada tarefa e host: os passos que alteraram algo, o formulário, quem a lançou e quem a aprovou. A seta de uma linha lista os seus passos um a um, e o número da tarefa abre a tarefa. A página abrange todas as tarefas ainda guardadas.

---

## Falhas nos hosts

O que falhou em cada host, e porquê. Os cartões contam as falhas, e os hosts, as tarefas e os formulários de onde vêm. O gráfico distingue os passos falhados dos hosts assinalados como **Inacessível**.

A tabela é a de **Alterações nos hosts**, com o erro de cada passo em vez dos aprovadores. O que um playbook ignora ou recupera não é uma falha, e uma tarefa que falhou antes de chegar a um host não está aqui: encontre-a na página [Tarefas](jobs.html). A página abrange todas as tarefas ainda guardadas.

---

## Aprovações

Como acabou cada [aprovação](../forms/approval.html). Uma aprovação com várias etapas conta uma vez por cada etapa:

| Cartão | O que mostra |
|---|---|
| **Aprovadas** | As aprovações que alguém aprovou |
| **Rejeitadas** | As que alguém rejeitou |
| **Expiradas** | As que ninguém decidiu a tempo, quer a tarefa tenha depois continuado quer tenha sido rejeitada |
| **Espera média** | Quanto tempo as tarefas esperaram pela decisão |

A tabela tem uma linha para cada uma: o formulário, a aprovação, quem a decidiu e em nome de quem, quanto tempo a tarefa esperou, o resultado e o comentário. O número da tarefa abre a tarefa.

O histórico começa com a 7.14.0 e é guardado durante 90 dias. A atualização preenche-o com os votos dos 90 dias anteriores, sem o tempo que as tarefas esperaram nem as aprovações que expiraram.
