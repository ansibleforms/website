---
layout: default
title: "Recursos"
nav_order: 4
translated_from: e789236997fd4e8fbc98a4a5aac6cef7e023ff63
---

# Recursos
{: .no_toc }

A CPU, a memória e o disco que o servidor usa
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Os cartões

O servidor mede-se a cada 5 segundos, e a página acompanha:

| Cartão | O que mostra |
|---|---|
| **CPU** | Quanto dos seus núcleos o servidor usa, agora e nos últimos 10 minutos |
| **Memória** | A memória em uso, agora e nos últimos 10 minutos; a cache de ficheiros do sistema não conta |
| **Disco** | Quão cheio está o disco da pasta de dados, o que contém [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), e o que está livre |

Um cartão é assinalado como **Alto** a partir de 85% e **Muito alto** a partir de 95%.

---

## O que é medido

Num contentor com o seu próprio limite de CPU ou de memória, a utilização é medida em relação a esse limite, e sem limite em relação a toda a máquina. Com vários nós controladores, a página mostra o nó que responde.
