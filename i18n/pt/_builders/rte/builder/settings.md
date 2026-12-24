---
layout: default
title: "Definições"
parent: "Builder AnsibleForms"
nav_order: 5
translated_from: 48742da6fd1ff62030af7363fa4c8a296e0b99aa
---

# Definições
{: .no_toc }

As variáveis de ambiente do builder, e compilações em paralelo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: o que um builder lê quando arranca, e quantas compilações corre ao mesmo tempo.

---

## Definições

Cada definição é uma variável de ambiente do contentor do builder; só `CONTROLLER_URL` e `RTE_TOKEN` são obrigatórias.

| Variável | O que define |
|---|---|
| `CONTROLLER_URL` | O endereço do controlador, tal como as pessoas o abrem |
| `RTE_NAME` | O seu nome em **Builders** (predefinição `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | O token da sua credencial, com pelo menos 16 caracteres |
| `RTE_JOIN_TOKEN` | Só para um builder não adicionado antes em **Builders**: um token de adesão que o aprova da primeira vez |
| `CONTROLLER_TLS_VERIFY` | `0` aceita o certificado autoassinado do controlador, só dentro de uma rede de confiança |
| `NODE_EXTRA_CA_CERTS` | Um ficheiro PEM com a CA que assinou o certificado do controlador, para uma CA privada |
| `BUILDKIT_HOST` | Outro BuildKit com que construir; vazio, o seu próprio sem root |
| `BUILDKIT_SNAPSHOTTER` | Só com o Podman sem root: o snapshotter do seu buildkitd (`overlayfs`), `native` ou `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | O seu spool, os ficheiros das suas construções e a cache do BuildKit (`/home/node/work`) |
| `BUILDER_MAX_JOBS` | Quantas compilações executa ao mesmo tempo (1), enquanto **Máximo de compilações em simultâneo** da sua página não muda |
| `HTTPS_PROXY`, `NO_PROXY` | O proxy através do qual se liga ao controlador. Os passos de uma compilação (`apt-get`, `pip`, `ansible-galaxy`) não o recebem: precisam de uma saída própria |
| `PORT` | O seu `/live` e `/ready` (8000) |
| `LISTEN_HOST` | O endereço em que `/live` e `/ready` escutam (todos, `0.0.0.0`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (predefinição), `warning` ou `error` |

---

## Compilações em paralelo

Por predefinição, um builder executa uma compilação de cada vez; as outras esperam por um lugar livre como tarefas em execução, e falham após `RTE_QUEUE_MINUTES` (60 por predefinição). Para compilar em paralelo, adicione builders, ou aumente **Máximo de compilações em simultâneo** no separador **Definições** do builder (Ligações > Builders > o builder), num host com CPU, memória e disco suficientes: cada compilação descarrega as suas imagens base e instala as suas coleções e pacotes, e a outra arquitetura corre sob QEMU, muito mais lenta. O campo mostra 1, ou o `BUILDER_MAX_JOBS` próprio do builder quando define um; um número guardado aí prevalece sobre `BUILDER_MAX_JOBS` e chega ao builder de imediato, sem reiniciar.

---

## A página do builder

Um builder de **Definições > Ligações > Builders** abre-se numa página própria, com **Testar ligação**, **Eliminar** e **Guardar** no topo:

| Separador | O que contém |
|---|---|
| Detalhes | O seu nome, a sua descrição, a sua ligação e a sua versão, e depois **Ativado**: desligado, não recebe nenhuma compilação, e continua ligado ao controlador |
| Definições | **Máximo de compilações em simultâneo** |
| Credenciais | A credencial AnsibleForms com cujo token inicia sessão |
| Compilações | As compilações que executou, cada uma com a sua imagem, a referência com que foi enviada e o seu estado; uma linha abre a tarefa da compilação |

Uma compilação vai para o builder ligado com menos compilações em curso, e é recusada quando nenhum está ligado.
