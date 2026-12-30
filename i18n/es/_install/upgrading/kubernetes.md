---
layout: default
title: "Kubernetes"
parent: "Actualizar"
nav_order: 4
translated_from: 4fb1f962b09645a1999473388ee9fa0d045c6813
---

# Kubernetes
{: .no_toc }

Actualiza una instalación hecha con el chart de Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Cada versión del chart despliega una release de AnsibleForms. Una actualización instala una versión más reciente del chart con tus valores existentes; los datos de los volúmenes persistentes se conservan. Una actualización que no cambia nada deja los pods intactos.

---

## Antes de actualizar

Prepara la actualización para poder volver atrás si algo sale mal:

* **Haz una copia de seguridad** en **Configuración → Copias de seguridad**. La nueva release actualiza el esquema de la base de datos en su primer arranque.
* **Guarda la base de datos** también fuera del clúster, como se explica [más abajo](#save-the-database): una [vuelta atrás](#roll-back) la carga.
* **¿Tu archivo de valores es una copia completa** de los valores del chart? Mantiene las imágenes antiguas: consulta primero [Tu archivo de valores](#your-values-file).
* **Lee el [registro de cambios](../changelog)** de las releases entre tu versión y la nueva.
* **¿Pasas a una nueva versión mayor?** Sigue primero [Actualizar a la v7](../upgrade-7.html).
* **Lee el [registro de cambios](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) del chart** para ver los cambios en los valores.
* **Con credenciales generadas** (`secrets.generate`), haz una copia de seguridad del Secret `<release>-secrets`: `ENCRYPTION_SECRET` no se puede recuperar.
* **¿Vienes de la 6.5?** El chart recibe un runner y otros ajustes: consulta primero [De la 6.5 a la 7](#from-65-to-7).
* **¿Vienes de la 7.2?** El runner del pod del servidor cambia de modo: consulta [De la 7.2 a la 7.3](#from-72-to-73).
* **¿Vienes de la 7.6 o anterior?** El MySQL del chart pasa de la 8.4 a la 9.7: consulta antes [De la 7.6 a la 7.7](#from-76-to-77).
* **¿Vienes de la 7.8 o anterior?** El runner ejecuta cada trabajo en un pod propio: consulta [De la 7.8 a la 7.9](#from-78-to-79).
* **¿Vienes de la 7.13 o anterior?** El root de MySQL sigue abierto a cualquier host hasta que lo cierres: consulta [De la 7.13 a la 7.14](#from-713-to-714).
* **¿Está `config.yaml` en un ConfigMap** (`forms.configMap`)? Está obsoleto desde la 7.11.0 y deja de leerse en la 8.0: guarda los roles, las categorías y las constantes en un repositorio que se use para ellos.

### Guarda la base de datos

Esto escribe en un archivo la base de datos MySQL propia del chart. Su última línea dice `-- Dump completed` cuando está entero:

```bash
kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
  sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --databases AnsibleForms' > ansibleforms-before.sql
```

### Tu archivo de valores

Las versiones de las imágenes están entre los valores del chart. Un archivo de valores que los contiene todos, como lo escribe `helm show values`, fija las imágenes del día en que lo hiciste: la actualización anuncia la nueva versión, pero la release antigua sigue en marcha. Conserva solo los valores que cambiaste. Esto los lista, en las líneas que empiezan por `>`:

```bash
diff <(helm show values ansibleforms/ansibleforms --version <the version the file was made from>) my_values.yaml
```

Copia esas líneas, bajo sus claves superiores, en un archivo nuevo, y usa ese a partir de ahora. Una imagen que elegiste tú también debe estar en él.

---

## De la 6.5 a la 7

El chart 7 añade un runner junto a la aplicación, y ejecuta ambos con el uid 1000. Su registro de cambios tiene la lista completa en [Upgrading from 6.x](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md); desde la 7.9.0 se añaden estos puntos:

* Parte de un archivo de valores con [solo tus cambios](#your-values-file): uno completo de la 6.5 mantiene la imagen de la 6.5, y unas sondas que no comprueban la base de datos
* Haz los pasos de [De la 7.6 a la 7.7](#from-76-to-77) para MySQL 9.7
* Deja `ANSIBLE_PATH` en `applications.server.env`: el runner recibe los playbooks de la aplicación
* Lo que los playbooks leen fuera de su carpeta, como roles, colecciones o un `ansible.cfg`, va en `containers.rte.podPerJob.mounts`: cada trabajo se ejecuta en un pod propio
* Solo se ejecuta una instancia del servidor: elimina un `replicas` superior a 1
* Con Argo CD, Flux o `helm template`, define `applications.server.env.ACCESS_TOKEN_SECRET` y `applications.rte.token`, que el chart no puede generar ahí

---

## De la 7.2 a la 7.3

El chart 7.3.0 saca del modo base de datos al runner que está junto a la aplicación, el runner de Node hasta el chart 7.9.0, modo obsoleto en la 7.3.0 y eliminado en la 8.0.0. La aplicación lo llama en `127.0.0.1` y mantiene abierto un WebSocket (`RTE_MODE=inbound`, consulta [Modos](../rte/modes.html)):

* El contenedor `rte` ya no recibe `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET` ni `RTE_URL`, y toma los archivos del trabajo del volumen compartido (`RTE_FILES=local`)
* La semilla de configuración del chart declara una credencial AnsibleForms con el token y la dirección, y el runner, `rte_mode: inbound`, que inicia sesión con ella. Con la semilla del chart, no hay nada que hacer
* Con `containers.rte.seedRunner: false`, o con una semilla de configuración propia (`CONFIG_SEED_PATH`), el runner ya no se añade a sí mismo. Decláralo tú, en tu semilla o en **Conexiones → Runners**: una credencial AnsibleForms con `http://127.0.0.1:<port>` y el token, y un runner de tipo AnsibleForms con `rte_mode: inbound` que la nombre. Las notas que Helm muestra tras la actualización indican cómo

Desde la 7.3.0, el chart también instala un runner por sí solo, con `runner.enabled` (consulta [Un runner en Kubernetes](../installation/kubernetes.html#a-runner-on-kubernetes)).

---

## De la 7.6 a la 7.7

El chart 7.7.0 ejecuta MySQL 9.7, la release LTS que sigue a la 8.4. La base de datos se actualiza en el mismo sitio cuando se reinicia su pod, una vez que hayas hecho estos pasos mientras aún ejecuta la 8.4. Con una base de datos propia (`mysql.enabled: false`), no hay nada que hacer:

1. Haz una copia de seguridad de la base de datos, como antes de cualquier actualización
2. Lista los usuarios que aún inician sesión con `mysql_native_password`, que MySQL 9 ya no tiene, y pasa cada uno a `caching_sha2_password` con su propia contraseña (`kubectl -n ansibleforms get deploy` muestra el nombre del de MySQL):

   ```bash
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Quita `mysql_native_password=ON` de `mysql.config` en tus valores si lo añadiste: MySQL 9 se niega a arrancar con él
4. Actualiza la release. Para seguir en la 8.4 por ahora, define `containers.mysql.image: mysql:8.4` en tus valores

---

## De la 7.8 a la 7.9

El chart 7.9.0 ejecuta el [runner de AnsibleForms](../rte/runner/) en lugar del runner de Node, cada trabajo en un pod propio (consulta [Elige la imagen EE](../installation/kubernetes.html#4-choose-the-ee-image)):

* Archivos del playbook en el volumen compartido: en su repositorio o en `containers.rte.podPerJob.mounts`
* `containers.rte.podPerJob.enabled: false` mantiene el runner de Node, cada trabajo en su contenedor como antes
* `keepOnUninstall` conserva los volúmenes y las claves en `helm uninstall`, consulta [Desinstalación](../installation/kubernetes.html#uninstalling)

### Playbooks que usan roles o colecciones del volumen

En Docker cada trabajo recibe los roles y colecciones del volumen, en `/etc/ansible/roles` y `/etc/ansible/collections`. En Kubernetes el pod de un trabajo solo monta lo que lista [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-ee-image), y un playbook que los usa falla.

Móntalos en el pod de cada trabajo, de solo lectura, en tu archivo de valores:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # en el contenedor rte
          mountPath: /etc/ansible/roles                     # en el pod de cada trabajo
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

Una ruta debe existir antes en el volumen, o Kubernetes crea una carpeta vacía de root: como `ansible.cfg`, rompe todos los trabajos.

---

## De la 7.13 a la 7.14

El chart 7.14.0 cierra el root de MySQL solo en una instalación nueva, e ingress-nginx ya no necesita anotaciones tuyas:

* **El root de MySQL**: en una instalación hecha por un chart hasta el 7.13.0, root inicia sesión desde cualquier host con la contraseña de la base de datos de la aplicación. MySQL solo lee estos ajustes con un directorio de datos vacío, así que la actualización no cambia nada ahí y la aplicación sigue funcionando. Ciérralo a mano, después de una copia de seguridad, con los pasos de [Closing root on an existing install](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/README.md#closing-root-on-an-existing-install) en el README del chart
* **La contraseña de root**: define `applications.mysql.rootPassword` o `containers.mysql.existingRootSecret` solo como el último de esos pasos. No cambian la contraseña en MySQL, y los comandos de esta página inician sesión con la que dan
* **ingress-nginx**: el chart define ahora `proxy-body-size: 10g` y ya no define `rewrite-target`. Un `proxy-body-size` tuyo en `ingress.extraAnnotations` sigue ganando, así que quita uno que sea menor (consulta [Abre AnsibleForms](../installation/kubernetes.html#7-open-ansibleforms))

Con una base de datos tuya (`mysql.enabled: false`), solo se aplica el último punto.

---

## 1. Busca la nueva versión del chart

Actualiza el repositorio de charts y lista las versiones disponibles del chart:

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. Actualiza la release

Ejecuta el mismo comando `helm upgrade` que en la instalación, con tu archivo de valores y la nueva versión del chart:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <chart version>
```

Con el registro OCI, usa `oci://ghcr.io/ansibleforms/charts/ansibleforms` como chart.

---

## 3. Comprueba la actualización

Espera a los nuevos pods y después lista las imágenes que ejecutan. Cada imagen de AnsibleForms debe tener la nueva versión; una antigua sigue fijada en [tu archivo de valores](#your-values-file):

```bash
kubectl -n ansibleforms get pods -w
kubectl -n ansibleforms get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```

La prueba del chart comprueba que responden la página web y el puerto de MySQL. No comprueba la versión, el inicio de sesión ni el runner. Hasta el chart 7.13.0 falla cuando `BASE_URL` está definido:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

MySQL actualiza sus archivos cuando cambia su versión. En un disco lento o con una base de datos grande, aumenta antes `containers.mysql.startup.failureThreshold`, para que Kubernetes no lo reinicie a medias.

En AnsibleForms, **Ayuda → Acerca de** muestra la versión que se está ejecutando, y **Observabilidad → Vista general → Estado** muestra el estado de la base de datos, del esquema y de los demás sistemas de los que depende AnsibleForms.

---

## Volver atrás

Volver a la **7.11.0 o más reciente** solo requiere el chart antiguo. Ejecútalo como una actualización, en lugar de con `helm rollback`:

```bash
helm upgrade ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <old chart version>
```

`helm rollback` también hace volver la imagen de MySQL antigua. De la 7.7.0 o más reciente a la 7.6.x o anterior, esa es MySQL 8.4, que rechaza los archivos de la 9.7: Helm informa de que todo ha ido bien, pero MySQL no arranca. Si ya lo ejecutaste, el paso 5 de abajo recupera MySQL.

Una **release anterior** también necesita que vuelvan su base de datos y su configuración (consulta [Volver a una release anterior](index.html#going-back-to-an-older-release)):

1. Busca la copia de seguridad que hizo AnsibleForms antes de la actualización, con la descripción *Before the upgrade to* y la nueva versión:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent/backups && grep -H description */meta.yaml'
   ```

2. Vuelve a poner su `config.yaml` y sus formularios, y elimina la carpeta `roles` que añadió la 7.11.0 (por debajo de la 7.9.0, también `categories` y `constants`), con los cambios hechos en ellas desde entonces:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent && cp backups/<folder>/config.yaml config.yaml && rm -rf roles && cp -r backups/<folder>/forms/. forms/'
   ```

3. Detén la aplicación:

   ```bash
   kubectl -n ansibleforms scale deploy/ansibleforms-server --replicas=0
   kubectl -n ansibleforms wait --for=delete pod -l app.kubernetes.io/component=server --timeout=90s
   ```

4. Vacía la base de datos y carga el archivo que [guardaste](#save-the-database):

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms"'
   kubectl -n ansibleforms exec -i deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < ansibleforms-before.sql
   ```

5. Instala el chart antiguo, con MySQL mantenido en la 9.7, lo que también vuelve a arrancar la aplicación:

   ```bash
   helm upgrade ansibleforms ansibleforms/ansibleforms \
     --namespace ansibleforms \
     --values my_values.yaml \
     --version <old chart version> \
     --set containers.mysql.image=mysql:9.7
   ```

Mantén `containers.mysql.image: mysql:9.7` en tus valores mientras ejecutes un chart anterior al 7.7.0.
