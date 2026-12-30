---
layout: default
title: "Recursos"
nav_order: 7
translated_from: 9c6d9a72b982f205e70143c3009dfb767ccd4318
---

# Recursos
{: .no_toc }

A CPU, a memória, os pedidos e o espaço em disco que o servidor usa
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

A partir da 7.14.0 os recursos são quatro páginas, cada uma com a utilização de agora e um histórico de 90 dias. Na 7.13 eram uma só página, apenas com os últimos 10 minutos. O [período, o gráfico e a tabela](./#the-period) funcionam da mesma forma em todas elas.

---

## Computação

A CPU do servidor, medida a cada 5 segundos. O histórico guarda-a por hora:

| Cartão | O que mostra |
|---|---|
| **CPU agora** | Quanto dos seus núcleos o servidor usa agora, e a parte do próprio AnsibleForms. A sua dica tem a thread principal, a carga e desde quando o AnsibleForms está em execução |
| **CPU média** | A média do período |
| **CPU máxima** | O minuto mais carregado do período |
| **Tempo acima de 90%** | Durante quanto tempo a CPU esteve tão ocupada |

A thread principal responde a todos os pedidos: quando está perto dos 100%, o AnsibleForms fica lento por mais núcleos que estejam livres.

No gráfico, a parte azul de uma barra é a média e a parte cinzenta sobe até ao máximo. A tabela tem uma linha para cada hora, ou para cada nó quando há vários.

---

## Memória

A memória do servidor, medida e guardada tal como a CPU. A cache de ficheiros do sistema não conta como usada:

| Cartão | O que mostra |
|---|---|
| **Memória agora** | A memória em uso, em relação ao total. A sua dica tem a parte do AnsibleForms, o seu heap de JavaScript e o swap |
| **Memória média** | A média do período |
| **Memória máxima** | O minuto do período com mais memória em uso |
| **Parte AnsibleForms** | A parte da memória do servidor que o AnsibleForms ocupa |

O heap tem um limite próprio, e o AnsibleForms para quando está cheio. O gráfico e a tabela são os de **Computação**.

---

## Rede

Os pedidos HTTP que o servidor recebe e faz. A base de dados, o LDAP e o email por SMTP não são HTTP, por isso não contam:

| Cartão | O que mostra |
|---|---|
| **Pedidos recebidos** | Os pedidos que o AnsibleForms recebe, como os de um navegador ou de um script, e quantos por minuto agora |
| **Pedidos enviados** | Os que o AnsibleForms faz, como a um runner, a um cofre de segredos ou a um canal de notificação |
| **Pedidos falhados** | Os recebidos a que o servidor respondeu com um erro próprio (500 ou mais), e os enviados que foram recusados (400 ou mais) ou ficaram sem resposta |
| **Resposta média** | Quanto demorou o servidor a responder a um pedido recebido, e o mais lento |

A tabela tem uma linha para cada hora e caminho, ou host no caso de um pedido enviado, com os seus pedidos, os falhados e a duração média. Os ids num caminho aparecem como `:id`, e a query de um endereço nunca é guardada. A tabela contém as últimas 5000 linhas do período.

---

## Armazenamento

O disco da pasta de dados, o que contém [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), e o tamanho de cada pasta persistente:

| Cartão | O que mostra |
|---|---|
| **Espaço total em disco** | O tamanho do disco |
| **Espaço usado** | O que está em uso nele, seja pelo que for |
| **Espaço livre** | O que resta |
| **Todas as pastas** | O que as pastas persistentes ocupam em conjunto |

O gráfico mostra quão cheio estava o disco em cada dia, e um clique num dia mostra os cartões e as pastas desse dia. Cada cartão é comparado com o último dia medido antes.

A tabela tem uma linha para cada pasta, com o seu tamanho, a sua parte do disco, os seus ficheiros e quando um deles mudou pela última vez. As pastas são medidas de novo quando abre a página, a cada 5 minutos no máximo, e com **Atualizar**.

---

## O que é medido

Num contentor com o seu próprio limite de CPU ou de memória, a utilização é medida em relação a esse limite, e sem limite em relação a toda a máquina. A CPU, a memória e o disco são assinalados como **Alto** a partir de 85% e **Muito alto** a partir de 95%.

Com vários nós controladores, o que se diz de agora é sobre o nó que responde. O histórico de **Computação**, **Memória** e **Rede** tem todos os nós.
