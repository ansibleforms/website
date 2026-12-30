---
layout: default
title: "Docker Compose"
parent: "Actualizar"
nav_order: 2
translated_from: 10e2c253e5dce90efd9a02e9093f626bcff17364
---

# Docker Compose
{: .no_toc }

Actualiza una instalación hecha con el proyecto docker-compose
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

El proyecto docker-compose ejecuta tres contenedores: MySQL (`mysqldb`), AnsibleForms (`app`) y el [runner](../rte/runner/) que ejecuta los playbooks (`rte`), que arranca cada trabajo en un contenedor propio. AnsibleForms, el runner y la imagen de los trabajos (`RTE_IMAGE`) usan la etiqueta de imagen `7`, que siempre apunta a la release 7.x más reciente. Una actualización vuelve a descargar las imágenes y vuelve a crear los contenedores cuya imagen ha cambiado. Todo lo que debe persistir se guarda en la carpeta `data` y se conserva.

---

## Antes de actualizar

Prepara la actualización para poder volver atrás si algo sale mal:

* **Haz una copia de seguridad** en **Configuración → Copias de seguridad**. La nueva release actualiza el esquema de la base de datos en su primer arranque.
* **Guarda una copia de `docker-compose.yml`, `.env` y `data/seed.yaml`**, fuera de la carpeta del proyecto: una [vuelta atrás](#roll-back) los necesita.
* **Lee el [registro de cambios](../changelog)** de las releases entre tu versión y la nueva.
* **¿Pasas a una nueva versión mayor?** Sigue primero [Actualizar a la v7](../upgrade-7.html).
* **¿Vienes de la 6.5?** El proyecto recibe un runner, ajustes nuevos y otro usuario para sus archivos: consulta primero [De la 6.5 a la 7](#from-65-to-7).
* **¿Vienes de la 7.6 o anterior, incluida la 6.5?** El MySQL del proyecto pasa de la 8.4 a la 9.7: consulta [De la 7.6 a la 7.7](#from-76-to-77) antes de tomar el nuevo `docker-compose.yml`.
* **¿Vienes de la 7.2?** Actualiza `docker-compose.yml` y `data/seed.yaml` a la vez: consulta primero [De la 7.2 a la 7.3](#from-72-to-73).
* **¿Vienes de la 7.8 o anterior?** El runner ejecuta cada trabajo en un contenedor propio: consulta [De la 7.8 a la 7.9](#from-78-to-79).
* **¿Vienes de la 7.9, la 7.10 o la 7.11?** Toma el nuevo `docker-compose.yml`: desde la 7.12.0 los trabajos pueden escribir en `data/ansible/roles` y `data/ansible/collections`, algo que necesita el playbook de ejemplo que instala desde Galaxy.

---

## De la 6.5 a la 7

El proyecto 6.x, en su rama `release/6.x`, no tiene runner, se ejecuta como root y se conecta a MySQL como root. Haz estos pasos una vez, en la carpeta del proyecto, antes de arrancar la 7:

1. Haz los pasos 1 a 3 de [De la 7.6 a la 7.7](#from-76-to-77), mientras MySQL aún ejecuta la 8.4
2. Toma `docker-compose.yml` y `data/seed.yaml` de la rama `main` del repositorio, y conserva tu `.env` y tu carpeta `data`. La semilla declara el runner; sin ella la aplicación se niega a arrancar
3. En `.env`, cambia `HOME_DIR=/root` por `HOME_DIR=/home/node`. Los contenedores montan ahí `data/ssh` y `data/git`; con el valor antiguo AnsibleForms crea una clave SSH nueva, y tus servidores y repositorios la rechazan
4. Añade a `.env` los ajustes que necesita la 7: la contraseña de root de MySQL (la que contiene `MYSQLDB_PASSWORD` cuando `MYSQLDB_USER` es `root`), un token de al menos 16 caracteres y el motor del runner:

   ```bash
   MYSQLDB_ROOT_PASSWORD=<the password of root>
   RTE_TOKEN=<at least 16 characters>
   RTE_ENGINE=docker
   ENGINE_SOCKET=/var/run/docker.sock
   ENGINE_SOCKET_GID=<the output of: stat -c %g /var/run/docker.sock>
   RTE_USER=1000
   ```

5. Las imágenes de la 7 se ejecutan con el uid 1000 en lugar de root. Crea las carpetas que añade la 7, y después dale a ese usuario todo `data` salvo los archivos de MySQL:

   ```bash
   sudo mkdir -p data/python data/vars data/uploads
   sudo find data -path data/mysql -prune -o -exec chown 1000:1000 {} +
   ```

Después descarga y arranca como se indica abajo. El primer arranque pasa las conexiones AWX a **Conexiones → Runners**, los ajustes de correo a un canal de correo, y los roles, las categorías y las constantes de `config.yaml` a carpetas propias. Un admin que todavía tenga la contraseña predeterminada elige una nueva en el siguiente inicio de sesión.

---

## De la 7.2 a la 7.3

Hasta la 7.2.0, el servicio `rte`, entonces el runner de Node, recibía los ajustes de la base de datos y su runner, declarado en `data/seed.yaml`, funcionaba en modo base de datos, obsoleto en la 7.3.0 y eliminado en la 8.0.0. Desde la 7.3.0, la aplicación llama al runner en `http://rte:8000` y mantiene abierto un WebSocket (`RTE_MODE=inbound`, consulta [Modos](../rte/modes.html)), y el runner no tiene ajustes de base de datos. Coge ambos archivos de la rama `main` del repositorio, conservando tu `.env`:

| Archivo | Qué cambia |
|---|---|
| `docker-compose.yml` | El servicio `rte` ya no lee `.env`: recibe `RTE_MODE=inbound`, `RTE_TOKEN` y `RTE_FILES=local`, y ningún `DB_*` |
| `data/seed.yaml` | Una credencial AnsibleForms `rte`, con `url: http://rte:8000` y `password: ${RTE_TOKEN}`, y el runner `rte` con `rte_mode: inbound` y `credential: rte` |

Cambia los dos. Con solo el nuevo archivo compose, la semilla mantiene el runner `rte` en modo base de datos: la aplicación llama al runner como a uno de la 7.2, al que el nuevo runner no responde, y no se ejecuta ningún playbook. Una semilla que hayas cambiado tú necesita la misma credencial y el mismo `rte_mode`.

Un runner que creó la semilla sigue gestionado, de solo lectura en **Conexiones → Runners**, incluso después de quitar `CONFIG_SEED_PATH`: solo una semilla que se aplica libera un runner que ya no declara. Así que conserva la semilla y pon allí `rte_mode`, en lugar de quitar `CONFIG_SEED_PATH` para cambiar el runner a mano.

El [instalador](../installation/installer.html#upgrade) lo hace por sí solo: su actualización sustituye `docker-compose.yml`, y `data/seed.yaml` cuando es uno que trajo el repositorio, sin cambios. Uno cambiado a mano se conserva, y el nuevo se guarda a su lado.

---

## De la 7.6 a la 7.7

Desde la 7.7.0 el `docker-compose.yml` del proyecto ejecuta MySQL 9.7, la release LTS que sigue a la 8.4. MySQL actualiza sus archivos en el mismo sitio en su primer arranque, una vez que hayas hecho estos pasos mientras aún ejecuta la 8.4:

1. Haz una copia de seguridad de la base de datos, como antes de cualquier actualización
2. Lista los usuarios que aún inician sesión con `mysql_native_password`, que MySQL 9 ya no tiene, y pasa cada uno a `caching_sha2_password` con su propia contraseña:

   ```bash
   sudo docker compose exec mysqldb mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   sudo docker compose exec mysqldb mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Quita la línea `mysql_native_password=ON` de `data/mysql/my.cnf`: MySQL 9 se niega a arrancar con ella
4. Toma el nuevo `docker-compose.yml`, y después descarga y arranca como se indica abajo

El [instalador](../installation/installer.html#upgrade) hace estos pasos por sí solo, para root y el usuario de la aplicación.

---

## De la 7.8 a la 7.9

Desde la 7.9.0 el servicio `rte` es el [runner de AnsibleForms](../rte/runner/), en lugar del runner de Node: arranca cada trabajo en un contenedor propio, desde `RTE_IMAGE`, a través del socket del motor. Toma `docker-compose.yml` de la rama `main` del repositorio, conservando tu `.env`:

* Añade `RTE_ENGINE`, `ENGINE_SOCKET`, `ENGINE_SOCKET_GID` y `RTE_USER` a tu `.env`, como los tiene el `.env` del repositorio
* Pon en `ENGINE_SOCKET_GID` el grupo del socket del motor en tu host, no el `0` del repositorio. Con el grupo equivocado todos los trabajos fallan con `permission denied` en `/run/engine.sock`. Un runner de la 7.14.0 o posterior aparece entonces como unhealthy, y su log nombra el grupo que hay que poner; uno más antiguo parece estar bien:

  ```bash
  sudo sed -i "s/^ENGINE_SOCKET_GID=.*/ENGINE_SOCKET_GID=$(stat -c %g /var/run/docker.sock)/" .env
  ```

* Crea las carpetas que montan los trabajos antes de que se ejecute el primer trabajo. Docker crea como root la que falta, y entonces las subidas de archivos, los archivos de variables y `pip install` fallan con `permission denied`:

  ```bash
  sudo install -d -o 1000 -g 1000 data/python data/vars data/uploads
  ```

* Un trabajo ve sus playbooks y estos de `data`: `ansible`, `ssh`, `git/.gitconfig`, `python`, `vars` y `uploads`
* Los demás archivos de `data` que lee un playbook van en su repositorio o en [`RTE_JOB_MOUNTS`](../rte/runner/docker.html#host-folders-in-the-jobs)

El [instalador](../installation/installer.html#upgrade) escribe el nuevo archivo compose y añade esos ajustes al `.env` por sí solo. Los trabajos leen `vars` y `uploads` pero no pueden cambiarlos, y un archivo de `data` que tus playbooks leen fuera de esas carpetas sigue necesitando su repositorio o `RTE_JOB_MOUNTS`.

---

## 1. Descarga las nuevas imágenes

Descarga las imágenes más recientes de las etiquetas de `docker-compose.yml`:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
cd /srv/apps/ansibleforms-docker
sudo docker compose pull
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
cd /srv/apps/ansibleforms-docker
sudo podman-compose pull
```

</div>
</div>

---

## 2. Vuelve a crear los contenedores

Vuelve a arrancar el proyecto; los contenedores cuya imagen ha cambiado se vuelven a crear:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
sudo docker compose up -d
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
sudo podman-compose down
sudo podman-compose up -d
```

</div>
</div>

MySQL actualiza sus archivos cuando cambia su versión, lo que puede tardar minutos en un disco lento. Si mientras tanto el comando termina con `container af_db is unhealthy`, sigue `sudo docker compose logs -f mysqldb` hasta que esté `ready for connections`, y después vuelve a ejecutarlo.

---

## 3. Comprueba la actualización

Sigue el log de AnsibleForms mientras arranca. El primer arranque de una nueva release actualiza el esquema de la base de datos, y la aplicación se conecta al runner en cuanto está en marcha:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
sudo docker compose logs -f app
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
sudo podman-compose logs -f app
```

</div>
</div>

En AnsibleForms, **Ayuda → Acerca de** muestra la versión que se está ejecutando, y **Observabilidad → Vista general → Estado** muestra el estado de la base de datos, del esquema y de los demás sistemas de los que depende AnsibleForms.

---

## Volver atrás

Volver a la **7.11.0 o más reciente** solo requiere las etiquetas antiguas: fija la versión que ejecutabas antes, la que mostraba **Ayuda → Acerca de**, en la imagen de AnsibleForms, en la imagen del runner y en `RTE_IMAGE` en `docker-compose.yml`, en lugar de `7`, y vuelve a ejecutar el paso 2. Vuelve a poner las etiquetas en `7` para volver a recibir actualizaciones.

Una **release anterior** también necesita que vuelvan sus archivos y la copia de seguridad (consulta [Volver a una release anterior](index.html#going-back-to-an-older-release)):

1. Busca la copia de seguridad hecha antes de la actualización. La que hizo el propio AnsibleForms tiene como descripción *Before the upgrade to* y la nueva versión:

   ```bash
   cd /srv/apps/ansibleforms-docker
   grep -H description data/backups/*/meta.yaml
   ```

2. Detén la aplicación y el runner, y deja MySQL en marcha:

   ```bash
   sudo docker compose stop app rte
   ```

3. Vacía la base de datos y carga la copia de seguridad, donde `<folder>` es la carpeta de la copia:

   ```bash
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms"'
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" AnsibleForms' < data/backups/<folder>/ansibleforms.sql
   ```

4. Vuelve a poner su configuración y sus formularios, y elimina la carpeta `roles` que añadió la 7.11.0 (por debajo de la 7.9.0, también `categories` y `constants`):

   ```bash
   sudo cp data/backups/<folder>/config.yaml data/config.yaml
   sudo cp -r data/backups/<folder>/forms/. data/forms/
   sudo rm -rf data/roles
   ```

5. Vuelve a poner los `docker-compose.yml`, `.env` y `data/seed.yaml` que guardaste (el repositorio también los etiqueta como `v<version>`, desde la 7.3.0), y fija la versión antigua en lugar de la etiqueta de la versión mayor. Cuando la actualización pasó MySQL a la 9.7, cambia la imagen de MySQL del archivo antiguo a `mysql:9.7`: la 8.4 no arranca sobre los archivos actualizados
6. Arranca el proyecto. `--remove-orphans` elimina el contenedor del runner cuando el archivo antiguo no tiene ninguno, como en la 6.5:

   ```bash
   sudo docker compose up -d --remove-orphans
   ```

De la 7.8.0 a la 7.10.x puedes conservar lo que se guardó después de la actualización: omite el paso 3. Los roles, las categorías y las constantes son entonces los de la copia de seguridad. La imagen del runner no tiene ninguna release anterior a la 7.8.0: un `docker-compose.yml` más antiguo ejecuta su servicio `rte` desde `ansibleforms-rte-full`.

**VÍDEO**: [Cómo actualizar AnsibleForms](https://www.youtube.com/watch?v=5ZDJ8CcUx5c)
