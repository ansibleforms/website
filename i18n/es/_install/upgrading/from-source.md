---
layout: default
title: "Desde el código fuente"
parent: "Actualizar"
nav_order: 5
translated_from: 2d32c448ef7cb37eb010342e1fe6c1b4a2d523dc
---

# Desde el código fuente
{: .no_toc }

Actualiza una instalación compilada desde el código fuente
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Una instalación compilada desde el código fuente se actualiza haciendo checkout de la nueva release, volviéndola a compilar y reiniciando la aplicación. Tus ajustes, formularios, playbooks, certificados y logs se guardan en `server/persistent`, que ni Git ni la compilación modifican.

---

## Antes de actualizar

Prepara la actualización para poder volver atrás si algo sale mal:

* **Haz una copia de seguridad** en **Configuración → Copias de seguridad**. La nueva release actualiza el esquema de la base de datos en su primer arranque.
* **Lee el [registro de cambios](../changelog)** de las releases entre tu versión y la nueva.
* **¿Pasas a una nueva versión mayor?** Sigue primero [Actualizar a la v7](../upgrade-7.html).
* **Comprueba la versión de Node.js** con la que se compila la nueva release: `git show <version>:.nvmrc` la muestra, después del `git fetch` del paso 1.
* **Instala el cliente de MariaDB** (`mariadb-client`, o `mariadb` en RHEL) si falta: las copias de seguridad lo necesitan, y AnsibleForms no actualiza la base de datos antes de haber hecho una.
* **¿Vienes de la 6.5?** Los playbooks se ejecutan en un runner propio: consulta también [De la 6.5 a la 7](#from-65-to-7).

---

## De la 6.5 a la 7

La 6.5 ejecutaba los playbooks dentro de la aplicación; la 7 los ejecuta en un runner, un segundo proceso. Una vez, además de los pasos de abajo:

1. Antes de detener la 6.5, instala el cliente de MariaDB y `sshpass`, haz la copia de seguridad y guarda una copia de toda la carpeta `persistent`. La copia de seguridad deja fuera los playbooks, los certificados y `persistent/.env`:

   ```bash
   sudo apt-get install -y mariadb-client sshpass
   cp -a /srv/apps/ansibleforms/server/persistent ~/persistent-6.5
   ```

2. Pasa a la versión de Node.js de la nueva release, detén la aplicación con `pm2 stop ansibleforms`, y haz los pasos 1 y 2 de abajo
3. Antes del primer arranque, añade `RTE_TOKEN` y `CONFIG_SEED_PATH` a `persistent/.env`, y crea la semilla de configuración `persistent/seed.yaml`, ambos como muestra la [instalación](../installation/from-source.html#run)
4. En lugar del paso 3 de abajo, arranca la aplicación y después, por primera vez, el runner:

   ```bash
   cd /srv/apps/ansibleforms/server
   pm2 restart ansibleforms
   AF_ROLE=rte RTE_MODE=inbound RTE_FILES=local PORT=8010 HTTPS=0 LISTEN_HOST=127.0.0.1 \
     NODE_ENV=production pm2 start index.js --name ansibleforms-rte
   pm2 save
   ```

Un admin que todavía tenga la contraseña predeterminada elige una nueva en el siguiente inicio de sesión. `ADMIN_PASSWORD` no cambia un admin que ya existe.

---

## 1. Obtén la nueva release

Descarga las etiquetas de release y haz checkout de la release que quieras. Las etiquetas de release llevan el número de versión, y `git tag` las lista; la rama `main` puede contener cambios que todavía no se han publicado:

```bash
cd /srv/apps/ansibleforms
git fetch --tags
git checkout <version>
```

---

## 2. Vuelve a compilar

Vuelve a compilar con los mismos tres pasos que en la instalación. Primero vuelve a compilar el cliente:

```bash
cd client
npm ci
npm run build
```

Después actualiza las dependencias del servidor:

```bash
cd ../server
npm ci --omit=dev
```

Por último, vuelve a copiar el cliente compilado en la carpeta `views` del servidor:

```bash
rm -rf views
mkdir views
cp -r ../client/dist/. views/
```

Compara `.env.example`, en la raíz del repositorio, con tu `persistent/.env` para incorporar los ajustes que añada la release.

---

## 3. Reinicia

Reinicia la aplicación y su runner, el [runner de Node](../rte/run.html) (el mismo servidor con `AF_ROLE=rte`), para cargar el nuevo código. El esquema de la base de datos se actualiza en el primer arranque:

```bash
pm2 restart ansibleforms ansibleforms-rte
```

Si vienes de la 7.2, el runner funcionaba en modo base de datos, con los ajustes de la base de datos y `RTE_URL`, obsoleto en la 7.3.0 y eliminado en la 8.0.0. Vuelve a arrancarlo en modo entrante, y decláralo con una credencial AnsibleForms en la semilla o en **Conexiones → Runners**, como muestra la [instalación](../installation/from-source.html#run): `pm2 delete ansibleforms-rte`, y después su comando `pm2 start`.

Si ejecutas la aplicación sin PM2, detén `npm run start` y el proceso del runner, y vuelve a arrancarlos.

---

## 4. Comprueba la actualización

Sigue el log de la aplicación mientras arranca:

```bash
pm2 logs ansibleforms
```

La versión por sí sola no dice que la base de datos esté actualizada. Esto responde `{"status":"ready"}` cuando lo está, con la dirección y el puerto de tu instalación:

```bash
curl -k https://localhost:8443/api/v2/ready
```

En AnsibleForms, **Ayuda → Acerca de** muestra la versión que se está ejecutando, y **Observabilidad → Vista general → Estado** muestra el estado de la base de datos, del esquema y de los demás sistemas de los que depende AnsibleForms.

---

## Volver atrás

Volver a la **7.11.0 o más reciente** solo requiere el código antiguo: haz checkout de la versión que ejecutabas antes, la que mostraba **Ayuda → Acerca de**, con `git checkout <version>`, y después vuelve a compilar y reinicia como en los pasos 2 y 3.

Una **release anterior** también necesita la copia de seguridad hecha antes de la actualización (consulta [Volver a una release anterior](index.html#going-back-to-an-older-release)):

1. Detén ambos procesos con `pm2 stop ansibleforms ansibleforms-rte`, haz checkout de la versión antigua y vuelve a compilarla como en el paso 2
2. Vacía la base de datos y carga la copia de seguridad, donde `<folder>` es la carpeta de la copia, con el usuario de base de datos de `persistent/.env`:

   ```bash
   cd /srv/apps/ansibleforms/server/persistent
   mariadb -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mariadb -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

   Si se rechaza un servidor MySQL con su propio certificado con `self-signed certificate in certificate chain`, añade `--ssl-verify-server-cert=OFF`
3. Vuelve a poner su configuración y sus formularios, y elimina la carpeta `roles` que añadió la 7.11.0 (por debajo de la 7.9.0, también `categories` y `constants`):

   ```bash
   cp backups/<folder>/config.yaml config.yaml
   cp -r backups/<folder>/forms/. forms/
   rm -rf roles
   ```

4. Vuelve a arrancar ambos procesos con `pm2 restart ansibleforms ansibleforms-rte`

**Para volver a la 6.5**, que no tiene runner y rechaza la semilla de configuración de la 7, elimina también el runner antes de arrancar la aplicación: `pm2 delete ansibleforms-rte`, y después `pm2 save`. Quita `RTE_TOKEN` y `CONFIG_SEED_PATH` de `persistent/.env`, y también `ENCRYPTION_SECRET` si lo añadiste con la 7: las contraseñas de la copia de seguridad se cifraron sin él.
