---
layout: default
title: "Docker y Podman"
parent: "Runner de AnsibleForms"
nav_order: 3
translated_from: b93b4be196478a232398c89a3ed6b631145b4d2b
---

# El runner en Docker y Podman
{: .no_toc }

Ejecuta el runner en un host de contenedores, con sus trabajos en contenedores al lado
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Antes de empezar

El runner arranca un contenedor por trabajo a través de la API del motor, así que necesita el socket del motor y nada más del host.

1. Elige un token para él, de al menos 16 caracteres, como `RTE_TOKEN`: el controlador se lo guarda una vez que se une.
2. Opcionalmente, ten un [token de unión](../../runners/list.html#join-tokens) (`afj_...`) como `RTE_JOIN_TOKEN`: aprueba el runner enseguida, la primera vez. Sin uno, un admin lo aprueba en **Conexiones > Runners** (consulta [Aprobar un runner](../../runners/list.html#approving-a-runner)).
3. Dale un nombre con `RTE_NAME`: sin uno se llama `rte-<hostname>-<port>`, que cambia con el contenedor.

El contenedor de cada trabajo ejecuta la imagen que nombra `RTE_IMAGE`, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` por defecto: el host la descarga cuando no la tiene.

---

## Docker

Monta el socket de Docker, y da al usuario del runner (uid 1000) el grupo del socket para que pueda abrirlo.

```bash
docker run -d --name af-runner --hostname af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_JOIN_TOKEN=<a join token, afj_...> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

El volumen en `/app/dist/persistent` guarda su spool y su caché de archivos: consérvalo, para que un runner reiniciado siga leyendo donde se detuvo. Conserva también el nombre de host: el runner encuentra por él los contenedores de sus trabajos, así que un contenedor nuevo con otro nombre deja atrás los trabajos en ejecución, que terminan como abandonados, o en pausa si tienen [puntos de control](../../jobs/pausing.html#resuming-after-a-runner-restart). Nada necesita llegar a un runner saliente: no publiques ningún puerto.

Los contenedores de los trabajos se ejecutan en la red predeterminada del motor, no en la del runner: un playbook no llega a los demás servicios de un proyecto de Compose por sus nombres.

---

## Docker Compose

Lo mismo como servicio, con su estado en un volumen con nombre.

```yaml
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    hostname: af-runner         # fijo: un contenedor nuevo encuentra los trabajos del anterior
    restart: unless-stopped
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: runner-1
      RTE_TOKEN: ${RTE_TOKEN}
      RTE_JOIN_TOKEN: ${RTE_JOIN_TOKEN}
    group_add:
      - ${DOCKER_GID}           # the group of /var/run/docker.sock on the host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - runner:/app/dist/persistent
volumes:
  runner:
```

---

## Podman

Define `RTE_ENGINE=podman` y monta el socket de Podman donde el runner lo busca, `/run/podman/podman.sock`.

```bash
podman run -d --name af-runner --hostname af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_ENGINE=podman \
  -v /run/podman/podman.sock:/run/podman/podman.sock \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

El runner se ejecuta como uid 1000, así que ese usuario debe poder abrir el socket. El socket de un Podman rootless está en `$XDG_RUNTIME_DIR/podman/podman.sock`: monta ese en su lugar. Un socket montado en otro sitio se nombra con `RTE_ENGINE_SOCKET`.

---

## Entrante

Un runner entrante escucha en su `PORT`, y el controlador lo llama allí.

```bash
docker run -d --name af-runner --hostname af-runner --restart unless-stopped -p 8000:8000 \
  -e RTE_MODE=inbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_URL=http://runner-1.example.com:8000 \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Con `CONTROLLER_URL` pide unirse, y `RTE_URL` es la dirección a la que llama el controlador. Sin `CONTROLLER_URL` no hace ninguna llamada: añade su runner en **Conexiones > Runners**, tipo AnsibleForms, modo **Entrante**, como muestra [Entrante](../modes.html#inbound).

Sobre `http` sin cifrar, el token cruza la red en claro, y el runner avisa de ello: mantenlo en una red privada, o sirve el socket sobre TLS con [`HTTPS=1`](settings.html#the-runner-itself).

---

## Carpetas del host en los trabajos

Desde la 7.9.0, como los "Paths to expose to isolated jobs" de AWX, `RTE_JOB_MOUNTS` da al contenedor de cada trabajo carpetas o archivos del host. Es una lista separada por comas de `host:container[:ro|rw]`, ambas rutas absolutas y de solo lectura salvo `rw`, para un `ansible.cfg`, roles, colecciones o paquetes de python guardados en el host. Un runner con una entrada errónea no arranca, y dice cuál es:

```bash
-e RTE_JOB_MOUNTS=/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ssh:/home/node/.ssh
```

La primera ruta es la del propio runner. En un contenedor del mismo motor, encuentra sus propios montajes en el primer trabajo y da al trabajo la carpeta del host que hay tras el montaje bajo el que está esa ruta: arriba, las carpetas del volumen `af-runner`. Ejecutado directamente en un host, como [el binario](#the-binary), las rutas del runner son las del host.

`PYTHONPATH`, cuando está definido en el runner, también llega a cada trabajo, para paquetes de python montados así. En Kubernetes el mismo ajuste monta en su lugar volúmenes del pod del runner (consulta [Los volúmenes del runner en los trabajos](kubernetes.html#the-runners-volumes-in-the-jobs)).

---

## El binario

Cada versión de [ansibleforms/runner](https://github.com/ansibleforms/runner/releases) tiene binarios estáticos de Linux para amd64 y arm64.

```bash
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/ansibleforms-rte-runner_linux_amd64
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 0755 ansibleforms-rte-runner_linux_amd64 /usr/local/bin/ansibleforms-rte-runner
```

Lee los mismos [ajustes](settings.html) de su entorno y sigue ejecutando cada trabajo en un contenedor, así que el host necesita Docker o Podman, y el usuario del binario necesita acceso al socket. Se copia a sí mismo en el contenedor de cada trabajo. Su spool y su caché de archivos usan por defecto carpetas bajo `/app/dist/persistent`: en un host, apunta `RTE_SPOOL_PATH` y `RTE_CACHE_PATH` a carpetas tuyas.

```bash
CONTROLLER_URL=https://forms.example.com \
RTE_NAME=runner-1 RTE_TOKEN=<at least 16 characters> \
RTE_SPOOL_PATH=/var/lib/af-runner/spool RTE_CACHE_PATH=/var/lib/af-runner/files \
ansibleforms-rte-runner
```

`ansibleforms-rte-runner version` imprime su versión, y `ansibleforms-rte-runner health` comprueba que uno en marcha responde en su `PORT` y, desde la 7.14.0, que puede usar su motor.
