---
layout: default
title: "Definições"
parent: "Runner AnsibleForms"
nav_order: 2
translated_from: 87210c374add844c2550d3474bb1d9a0bda82437
---

# As definições do runner
{: .no_toc }

Cada variável de ambiente que o runner lê, e a sua predefinição
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## O controlador

Estas dizem como o runner se encontra com o controlador; só `RTE_TOKEN` é sempre obrigatória.

| Variável | O que define |
|---|---|
| `RTE_MODE` | `outbound` (predefinição): liga-se ao controlador. `inbound`: o controlador liga-se a ele |
| `CONTROLLER_URL` | O endereço do controlador tal como as pessoas o abrem: aquele a que se liga (saída), ou onde se regista (entrada) |
| `CONTROLLER_TLS_VERIFY` | `1` (predefinição) verifica o certificado do controlador. `0` aceita um autoassinado, só dentro de uma rede de confiança |
| `RTE_TOKEN` | O seu próprio token, com pelo menos 16 caracteres: o controlador guarda-o para ele quando adere |
| `RTE_JOIN_TOKEN` | Um [token de adesão](../../runners/list.html#join-tokens) (`afj_...`) que o aprova de imediato, da primeira vez; senão um administrador aprova-o |
| `RTE_NAME` | O seu nome nos runners do controlador (predefinição `rte-<hostname>-<port>`) |
| `RTE_URL` | Entrada: o seu próprio endereço, aquele a que o controlador se liga |
| `HTTPS_PROXY`, `NO_PROXY` | O proxy através do qual chega ao controlador, e os hosts a que se liga diretamente (separados por vírgulas, `.example.com` para um domínio) |
| `NODE_EXTRA_CA_CERTS` | Um ficheiro com o certificado de uma CA privada, aceite como de confiança para o certificado do controlador |

Um runner de saída precisa de `CONTROLLER_URL`. Um de entrada com `CONTROLLER_URL` pede para aderir e também precisa de `RTE_URL`; sem `CONTROLLER_URL` espera que o controlador se ligue a ele. `APP_URL` e `APP_TLS_VERIFY`, os nomes anteriores à 7.8.0, continuam a ser lidos quando os novos não estão definidos.

---

## As tarefas

Estas dizem onde e como correm as suas tarefas.

| Variável | O que define |
|---|---|
| `RTE_MAX_JOBS` | Quantas tarefas corre ao mesmo tempo, `10` por predefinição (`0`: sem limite) |
| `RTE_FILES` | `transfer` (predefinição): o controlador envia os ficheiros de cada tarefa. `local`: estão montados no runner |
| `ANSIBLE_PATH`, `INVENTORY_PATH`, `REPO_PATH` | Com `RTE_FILES=local`: as suas pastas de playbooks, inventários e repositórios (predefinição `playbooks`, `inventories` e `repositories` em `/app/dist/persistent`) |
| `RTE_CACHE_MB` | O máximo que ocupa em disco a sua cache de ficheiros das tarefas, em MB, `1024` por predefinição (`0`: sem cache) |
| `RTE_DRAIN_SECONDS` | `25` por predefinição. Aceite porque a página do runner a define, e não usada: o contentor de uma tarefa continua através de um reinício |
| `RTE_IMAGE` | A imagem que o contentor de cada tarefa corre, com python e ansible-core (predefinição `ghcr.io/ansibleforms/ansibleforms-rte-core:7`) |
| `RTE_ENGINE` | `docker`, `podman` ou `kubernetes`: o que executa os contentores das tarefas (predefinição `kubernetes` num pod, senão `docker`) |
| `RTE_ENGINE_SOCKET` | O socket unix do motor (predefinição `DOCKER_HOST` ou `CONTAINER_HOST` quando é um endereço `unix://`, qualquer outro é ignorado, senão `/var/run/docker.sock` ou `/run/podman/podman.sock`) |
| `RTE_IMAGES_ALLOWED` | As imagens que uma tarefa pode indicar, padrões separados por vírgulas, `*` para qualquer texto (vazio: qualquer uma que o controlador envie; consulte [Uma imagem por tarefa](../job-image.html)) |
| `RTE_JOB_MOUNTS` | Pastas ou ficheiros que o contentor de cada tarefa recebe, `source:container[:ro\|rw]` separados por vírgulas, só de leitura salvo `rw`. A origem é o caminho do próprio runner: consulte [Pastas do host nas tarefas](docker.html#host-folders-in-the-jobs), e em Kubernetes [Os volumes do runner nas tarefas](kubernetes.html#the-runners-volumes-in-the-jobs) |
| `PROCESS_MAX_BUFFER` | O máximo de saída de uma tarefa que envia por fluxo, em bytes, `52428800` (50 MB) por predefinição |
| `MASK_EXTRAVARS_REGEX` | As chaves cujos valores são mascarados nos eventos de uma tarefa, uma expressão regular, `password\|secret\|token` por predefinição |
| `PYTHONPATH` | Definida no runner, também chega a cada tarefa: para bibliotecas python montadas com `RTE_JOB_MOUNTS` |
| `TZ` | O fuso horário, que também chega a cada tarefa |

`RTE_MAX_JOBS`, `RTE_FILES`, `RTE_CACHE_MB` e `RTE_DRAIN_SECONDS` também podem ser definidas na página do runner, no separador Definições, como para o runner Node: um valor aí prevalece sobre a variável (consulte [O separador Definições](../../runners/runner-page.html#the-settings-tab)). Uma variável fora dos [seus limites](../../runners/runner-page.html#the-settings-tab), ou que não é um número inteiro, não é usada: usa-se a predefinição, com um aviso no registo.

---

## Kubernetes

Estas só são lidas com o motor `kubernetes`.

| Variável | O que define |
|---|---|
| `RTE_NAMESPACE` | O namespace dos pods das tarefas (predefinição: o do próprio runner) |
| `RTE_RUNNER_IMAGE` | A imagem do próprio runner, cujo binário é copiado para o pod de cada tarefa (predefinição: a imagem da sua versão) |
| `RTE_IMAGE_PULL_SECRETS` | Os image pull secrets dos pods das tarefas, separados por vírgulas |
| `POD_NAME` | O pod do próprio runner, cujos volumes `RTE_JOB_MOUNTS` lê, definido a partir da downward API (predefinição: o seu nome de host) |
| `RTE_JOB_NODE_SELECTOR` | O `nodeSelector` dos pods das tarefas, um objeto JSON de strings (consulte [Colocar os pods das tarefas](kubernetes.html#placing-the-jobs-pods)) |
| `RTE_JOB_TOLERATIONS` | As `tolerations` dos pods das tarefas, um array JSON de objetos |
| `RTE_JOB_AFFINITY` | A `affinity` dos pods das tarefas, um objeto JSON; um claim ReadWriteOnce de `RTE_JOB_MOUNTS` continua a fixá-los ao nó do runner |
| `RTE_JOB_PRIORITY_CLASS_NAME` | A priority class dos pods das tarefas |
| `RTE_JOB_RESOURCES` | Os `resources` do contentor de uma tarefa e do seu init container `agent`, um objeto JSON de `requests` e `limits` (predefinição: nenhum, por isso uma LimitRange dá as suas predefinições) |
| `RTE_JOB_ATTACH_RETRY_SECONDS` | Durante quanto tempo o attach do pod de uma tarefa é tentado de novo enquanto a API responde 5xx, como num nó recém-adicionado (consulte [Uma tarefa num nó recém-adicionado](kubernetes.html#a-job-on-a-node-just-added)), em segundos inteiros de 0 a 3600, 0 para não tentar de novo (predefinição: 120) |
| `RTE_JOB_ATTACH_BACKOFF_SECONDS` | A espera mais longa entre duas tentativas desse attach, em segundos inteiros de 1 a 60 (predefinição: 2) |

---

## O próprio runner

Estas definem as suas pastas, a sua porta e o seu log.

| Variável | O que define |
|---|---|
| `RTE_SPOOL_PATH` | Onde as linhas de cada tarefa esperam até o controlador as guardar (predefinição `/app/dist/persistent/rte-spool`) |
| `RTE_CACHE_PATH` | Onde se guardam os ficheiros que o controlador enviou (predefinição `/app/dist/persistent/rte-files`) |
| `PORT` | O seu `/live` e `/ready`, e o socket do controlador em modo de entrada (predefinição `8000`) |
| `LISTEN_HOST` | O endereço em que escuta, todas as interfaces por predefinição |
| `HTTPS` | `1` serve a sua porta por TLS, para um runner de entrada (predefinição: `http` simples) |
| `HTTPS_CERT`, `HTTPS_KEY` | O certificado e a chave que serve nesse caso (predefinição `cert.pem` e `key.pem` em `/app/dist/persistent/certificates`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (predefinição), `warning` ou `error` |

O [.env.example](https://github.com/ansibleforms/runner/blob/main/.env.example) do runner lista a maioria destas definições com um valor de exemplo.
