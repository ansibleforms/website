---
layout: default
title: "Instalação e adesão"
parent: "Builder AnsibleForms"
nav_order: 1
translated_from: 191ae315b00f9db3a2974023d2f024902171a685
---

# Instalação e adesão
{: .no_toc }

Três formas de instalar um builder, e três formas de o deixar entrar
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: ponha um builder num host, e ligue-o ao controlador.

---

## Instalá-lo

Um builder liga-se ao controlador e aos registos para onde envia; nada precisa de chegar até ele. Instale-o de uma de três formas:

| Como | Onde está descrito |
|---|---|
| O instalador | [Um builder](../../installation/installer.html#a-builder): `--role builder`, em Docker, Podman, Kubernetes ou diretamente no servidor, com o BuildKit como serviço de root |
| O chart de Helm | [Um builder em Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes): o modo builder do chart, `builder.enabled` |
| À mão | [Docker](docker.html#docker), [Docker Compose](docker.html#docker-compose) ou [Podman](docker.html#podman) |

O instalador e o chart dão ao builder um token próprio e deixam-no pedir para aderir, ou aderir com um token de adesão: consulte [Aderir ao controlador](#joining-the-controller).

---

## Aderir ao controlador

O controlador aceita um builder de uma de três formas, como faz com um [runner](../../runners/list.html#asking-to-join).

| Forma | Como |
|---|---|
| Adicionado primeiro | Abra **Definições > Ligações > Builders** e clique em **Adicionar builder**: dê-lhe um nome e uma credencial AnsibleForms (**Adicionar credencial** por baixo da lista cria uma, com um token de pelo menos 16 caracteres). Arranque o builder com esse nome como `RTE_NAME` e o token da credencial como `RTE_TOKEN`: liga-se de imediato |
| Aprovado por um administrador | Arrancado com um nome e um token próprios, o builder pede para aderir e espera. Um administrador aprova-o no aviso acima da lista em **Builders**, depois de verificar que a impressão digital mostrada é a que o instalador imprimiu |
| Com um token de adesão | Um [token de adesão](../../runners/list.html#join-tokens), criado com `POST /api/v2/runner/jointoken` (`maxUses: 1` para um builder), dado como `RTE_JOIN_TOKEN`: aprova o builder da primeira vez. Depois entra com o seu próprio `RTE_TOKEN` |

A partir da 7.12.0 os builders a aguardar aprovação também contam no [sino](../../notifications/in-the-app.html#the-bell) do cabeçalho, para os utilizadores que os podem ver. Adicionar, aprovar e remover um builder cabe a um administrador.

Uma vez aprovado, o builder entra com o seu próprio `RTE_TOKEN`, que o controlador guarda na sua credencial: guarde esse token com o builder.
