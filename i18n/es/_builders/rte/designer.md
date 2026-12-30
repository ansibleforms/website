---
layout: default
title: "En el Diseñador"
parent: "Entornos de ejecución"
nav_order: 2
translated_from: 0ca880ea6918df0b1248499bd5d03b7ec7e66c7a
---

# Entornos de ejecución en el Diseñador
{: .no_toc }

Define un entorno de ejecución en el Diseñador, en git, y constrúyelo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para autores de formularios y administradores: describe la imagen que necesitan tus playbooks, y deja que un builder la construya, desde la 7.9.0.

---

## Constrúyelo en el Diseñador

Desde la 7.9.0 describes un entorno de ejecución en el Diseñador; un [builder](builder.html) construye su imagen, la sube y la firma.

1. Da a un repositorio el uso **Entornos de ejecución** (**Configuración > Conexiones > Repositorios**); guarda las definiciones.
2. Abre **Entornos de ejecución** en el Diseñador, haz clic en **Nuevo entorno de ejecución**, dale un nombre y rellénalo en **Visual** o en **YAML**.
3. **Guardar**, luego **Push** para hacer commit en el repositorio, y **Compilar**: la compilación es un trabajo en la página **Trabajos**, con su log en vivo.

Todos los entornos de ejecución se construyen a partir de `ansibleforms-rte-base` de la versión de la aplicación, así que uno con la etiqueta `app` cuya imagen se construyó para una versión anterior aparece en un aviso sobre el editor, con **Recompilar**. **Compilar** necesita un builder conectado, y se pone naranja cuando la definición ha cambiado desde su última compilación correcta.

Un formulario ejecuta sus trabajos en un entorno de ejecución con una compilación correcta nombrándolo, `executionEnvironment: rte-netapp`, en un runner que ejecute cada trabajo en un contenedor propio (consulta [Su entorno de ejecución](../forms/ansible.html#its-execution-environment)). Encuentra la imagen a través del trabajo de la última compilación correcta, que desde la 7.14.0 se [conserva](../jobs/cleanup.html#job-retention) mientras exista el entorno.

---

## La definición

Cada entorno de ejecución es una carpeta propia en el repositorio, con su nombre, que solo guarda su definición:

```text
execution_environments/
  rte-netapp/
    execution_environment.yaml
```

Su `execution_environment.yaml` lista lo que entra en la imagen, bajo `runner_execution_environments:`:

```yaml
runner_execution_environments:
  - name: rte-netapp
    description: NetApp playbooks of the storage team
    arch: all
    python: "3.15"
    ansible_core: "2.22"
    ansible_collections:
      - name: netapp.ontap
        version: 23.1.0
    python_packages:
      - netapp-lib
    os_packages:
      - sshpass
    registry:
      name: ghcr
      path: af/rte-netapp
      tag: app
    sbom: true
    sign:
      credential: cosign-key
```

Todas las claves salvo el nombre se pueden omitir, aunque una compilación necesita un `registry`; la barra de herramientas de la pestaña **YAML** ajusta cada parte en un diálogo.

Antes de la 7.10.0 la clave era `runner_rte:`, y se sigue leyendo: el Diseñador la renombra cuando guarda una entrada del archivo. Antes de la 7.11.0 el archivo se llamaba `rte.yaml`, que también se lee.

| Clave | Qué es |
|---|---|
| `name` | El nombre del entorno de ejecución, el de su carpeta y el de su imagen: letras minúsculas, dígitos, puntos, guiones y guiones bajos |
| `arch` | `all`, una imagen para amd64 y arm64 como las publicadas, o solo `amd64` o `arm64`; `all` si se omite. Una arquitectura distinta de la del host del builder necesita [QEMU en ese host](builder/architectures.html) |
| `python` | El python que ejecuta la imagen, de 3.11 a 3.15; 3.15 si se omite |
| `ansible_core` | Una release de ansible-core (`2.22`) o una versión (`2.22.0`) que funcione con ese python; la más reciente que lo haga si se omite |
| `ansible_collections` | Las colecciones, cada una con su `name` (namespace.name), una `version` opcional, la última si se omite, y un `source` opcional, el servidor Galaxy del que viene. Lo que cada colección necesita, su `requirements.txt` y `bindep.txt` (o su `meta/execution-environment.yml`), se instala con ella, como hace ansible-builder |
| `python_packages` | Paquetes de python, como líneas de un `requirements.txt`; una línea que empieza por `-`, una opción como `-r` o `--index-url`, se rechaza |
| `os_packages` | Paquetes de Debian 13 (trixie) |
| `registry` | `name`: un registro de [Conexiones > Registros](../registries.html), que guarda su dirección, su comprobación TLS y su login; `path`: la ruta de la imagen en él, su nombre si se omite; `tag`: `app`, la versión de la aplicación (`7.9.0`), para que una recompilación siga cada actualización, o una etiqueta propia |
| `sbom` | Sube una lista de componentes de software (SBOM) con la imagen; activado si se omite, `false` para ninguna |
| `sign` | `credential`: una credencial de **Clave de firma**, con la que el builder firma la imagen con cosign 3; compruébala con `cosign verify --key <public key>` de cosign 3 (cosign 2 no lee sus firmas) |

El Dockerfile, `ansible.cfg` y los archivos de requisitos se escriben de nuevo en cada compilación, a partir de la definición y de la versión de la aplicación, así que nunca quedan desfasados en el repositorio. La pestaña **Archivos** los muestra tal como los recibe el builder.

---

## La sección Entornos de ejecución

La sección tiene el explorador de archivos y el editor del Diseñador, como las demás. El explorador lista cada definición, con **Nuevo entorno de ejecución** en su cabecera. La pestaña **Visual** muestra la **Imagen base** sobre la que se construye el entorno de ejecución, la pestaña **YAML** tiene los botones del editor de texto, y **Validar** comprueba el YAML abierto. **Importar**, en la barra de herramientas, añade las definiciones de un archivo YAML. El historial de un entorno de ejecución es el historial de git de su archivo, y cada versión muestra su entrada (consulta [El Diseñador](../designer/)).

Dos [opciones de rol](../repositories/role-options.html) dicen quién puede cambiarlos y compilarlos: `allowRteDesign`, activada por defecto, edita las definiciones, y `allowRteBuild`, por defecto solo de los admins, los compila. Sin la primera la sección es de solo lectura.
