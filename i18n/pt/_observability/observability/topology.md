---
layout: default
title: "Topologia"
nav_order: 4
translated_from: c6ec644e937714e068b3512b53e69d795f0d2cf7
---

# Topologia
{: .no_toc }

Os nós controladores, os runners e os builders, e como cada um está ligado
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## O grafo

Os nós controladores estão à esquerda, os builders à direita e os runners por baixo. A linha para cada um é contínua enquanto está ligado e tracejada quando não está. O grafo pode ser arrastado, ampliado e aberto em ecrã inteiro. Atualiza-se a cada 10 segundos, e **Atualizar** volta a perguntar a cada runner. A caixa de pesquisa mantém os runners e os builders cujo cartão tem o texto, como um nome ou um estado.

---

## Os detalhes de um cartão

Um clique num cartão mostra o que se sabe dele:

* O seu estado, e o motivo quando não está ligado
* A sua versão, assinalada quando é mais antiga do que a do controlador
* As tarefas que executa agora
* **Ativado** para um runner ou um builder, que o liga ou desliga de imediato; um declarado no [config seed](../seed/) é alterado lá
* **Testar ligação** e um botão para a sua página, para um utilizador que possa abrir essa página

Um runner ou um builder que aguarda aprovação é aprovado ou rejeitado ali, por um utilizador que o possa fazer.

---

## Adicionar um runner ou um builder

Um admin pode adicionar um runner a partir desta página, e um utilizador com a opção de função `manageBuilders` um builder. A partir da 7.14.0 este último precisa também de acesso às definições de ligações (`showConnectionsSettings`). As janelas são as de **Definições > Ligações**.
