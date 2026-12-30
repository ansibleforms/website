---
layout: default
title: "Cada tipo, con un ejemplo"
parent: "Configuración en git"
nav_order: 1
translated_from: 9ab695b7f634b8531ed0134cf97dca3b48b5adcd
---

# Cada tipo, con un ejemplo
{: .no_toc }

El YAML de cada tipo de ajuste que puede contener un repositorio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para admins: qué escribir bajo cada clave de [Configuración en git](config-as-code.html).

Las entradas de cada tipo están en el formato de la semilla de configuración, así que un elemento de la semilla y una entrada de repositorio son intercambiables. Los nombres de archivo de abajo son ejemplos: cualquier nombre y cualquier carpeta servirían.

---

## Categorías, constantes y roles

Las categorías y los roles son listas, las constantes un mapa, cada uno bajo su propia clave.

```yaml
# config/categories.yaml
controller_categories:
  - name: Default
    icon: bars
  - name: Storage
    icon: database
# config/constants.yaml
controller_constants:
  mail_domain: example.com
# config/roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
  - name: default
    groups: []
  - name: operators
    groups:
      - local/operators
    options:
      allowJobRelaunch: true
```

Cada rol se comprueba por separado: uno no válido se rechaza solo, y los demás se sirven. Los roles pueden repartirse en varios archivos, y se sirven en el orden de sus archivos. Consulta [Roles](roles.html), [Categorías](categories.html) y [Constantes](constants.html) para ver sus campos.

---

## Entornos de ejecución

Desde la 7.9.0 los entornos de ejecución son una lista `runner_execution_environments:`, en tantos repositorios como quieran los equipos.

```yaml
# rte-netapp/execution_environment.yaml
runner_execution_environments:
  - name: rte-netapp
    description: NetApp playbooks of the storage team
    ansible_collections:
      - name: netapp.ontap
    python_packages:
      - netapp-lib
    registry:
      name: ghcr
```

El Diseñador crea cada uno en una carpeta propia. Un nombre es único entre los repositorios: si dos comparten nombre, un error nombra a ambos y no se compila ninguno. Consulta [La definición](../rte/designer.html#the-definition) para todas las claves.

---

## Programaciones

Las programaciones son una lista `controller_schedules:`, cada entrada nombra el formulario que ejecuta y se temporiza con exactamente uno de `cron`, `rrule` o `one_time_run`.

```yaml
controller_schedules:
  - name: Nightly cleanup
    form: Cleanup
    rrule: DTSTART;TZID=Europe/Brussels:20261201T020000 RRULE:FREQ=DAILY;INTERVAL=1
    extra_data:
      retention_days: 14
  - name: Workday backup
    form: Backup
    cron: '30 22 * * 1-5'
```

Los trabajos "Ejecutar más tarde" que planifican los usuarios se quedan en la aplicación. Consulta [Horarios y fin](../jobs/schedules/timing.html) para los horarios y las preguntas.

---

## General

Los ajustes de **General** son un mapa, por sus nombres de variable de entorno en minúsculas. Los de las páginas **Trabajos** y **Seguridad** están entre ellos.

```yaml
controller_general:
  job_retention_days: 30
  log_level: info
  metrics_token: ${AF_METRICS_TOKEN}
```

Solo se aceptan las variables que cambian estas páginas; una clave en mayúsculas, o una variable definida en el entorno real, se rechaza. También se rechazan las variables que deciden qué ejecuta, lee o en qué confía el servidor, que solo cambian las páginas: las `*_COMMAND` y `*_PATH`, `DB_*`, `HTTPS*`, `PORT`, `ENABLE_CONFIG_IN_DATABASE`, `USE_YTT`, `YTT_*`, `EXPRESSION_SANITIZER`, `CONTENT_SECURITY_POLICY`, `REST_ALLOWED_HOSTS`, `REST_DENIED_HOSTS`, `REST_IGNORE_CERTS`, `TRUST_PROXY` y las del inicio de sesión de Microsoft, `ENTRA_AUTHORITY_URI`, `ENTRA_GRAPH_URI`, `AZURE_AUTHORITY_URI` y `AZURE_GRAPH_URI`. Una variable cuyo nombre termina en `_PASSWORD`, `_PASSPHRASE`, `_SECRET`, `_SECRET_PREVIOUS` o `_TOKEN` es solo una referencia `${ENV}`, a una variable con otro nombre: la propia `${METRICS_TOKEN}` es del servidor, y se rechaza.

Desde la 7.14.0, una variable que la aplicación ya no lee, como `jobs_list_size`, se pasa por alto en lugar de rechazarse. El resto del archivo se aplica, y una línea `Deprecated` de la salida del pull la nombra (consulta [las variables que ya no se leen](../upgrading/#from-713-to-714)).

---

## Valores predeterminados, logo, icono, nombre y enlaces

Las páginas de Apariencia son un mapa cada una, con lo que guarda la página.

```yaml
# branding.yaml, its images in the assets folder beside it
controller_defaults:
  default_theme: dark
  default_theme_color: "#198754"
  default_forms_view: tiles
  default_menu_width: 21
  default_timezone: Europe/Brussels
  default_date_format: DD/MM/YYYY
  default_language: fr
controller_logo:
  logo: assets/logo.png
controller_icon:
  icon: assets/icon.svg
controller_name:
  app_name: ACME Automation
controller_links:
  show_observability: true    # desde la 7.14.0
  show_designer: true
  header_links:
    - id: docs
      label: Docs
      url: https://docs.example.com
      icon: book
      newTab: true
```

El logo y el icono son imágenes del repositorio, indicadas respecto al archivo que las nombra. Un campo que declara la semilla de configuración sigue siendo de la semilla.

---

## Etiquetas y anuncios

Las etiquetas y los anuncios son listas de entradas, cada una identificada por su nombre.

```yaml
controller_labels:
  - name: Production
    color: red
    enabled: true
    position: 1
controller_announcements:
  - name: Maintenance
    message: The app is down on Sunday from 8 to 10.
    level: warning
    start_at: 2030-01-06T08:00:00Z
    end_at: 2030-01-06T10:00:00Z
```

Un anuncio cuyo final ya pasó no se importa, y se indica en una línea `Not imported` de la salida del pull.

---

## Aviso legal

El aviso legal es una lista de versiones, cada una identificada por su `version`, con una activada como máximo.

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: Use this tool for your own team's systems only.
    checkbox_label: I agree
    enabled: true
    ask_again: true
```

Un texto cambiado desde git corrige esa versión; `ask_again: true` vuelve a preguntar a todos los que la aceptaron. Quién aceptó qué nunca está en git.

---

## Usuarios y grupos

La entrada de un grupo lista sus miembros locales; la entrada de un usuario no dice nada de sus grupos.

```yaml
controller_groups:
  - name: operators
    description: Run the daily forms
    users:
      - alice
      - bob
controller_users:
  - username: alice
    email: alice@example.com
  - username: bob
    email: bob@example.com
    password: ${BOB_PASSWORD}
  - username: jdoe
    type: ldap
    blocked: true
    description: Left on 2026-10-31
```

La `password` de un usuario local es solo una referencia `${ENV}`, que se convierte en hash al leerla. Un usuario externo (`ldap`, `entraid`, `oidc`) solo da su `description` y `blocked`. El admin integrado nunca se lee de git ni se escribe en él.

Un usuario local nuevo necesita un grupo: su entrada se rechaza hasta que la entrada de un grupo lo liste en `users`. Eliminar la entrada de un usuario externo bloqueado levanta el bloqueo: puede volver a iniciar sesión, así que conserva la entrada de quien se ha ido.

---

## Delegaciones de aprobación

Desde la 7.12.0 las [delegaciones de aprobación](../profile/approvals/managing.html) son una lista `controller_approval_delegations:`: las aprobaciones de un usuario pasan a otro usuario, un grupo o un rol del primer al último día, ambos incluidos.

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays

  - user: ldap/tom
    delegate_type: group
    delegate_to: ldap/DBAs
    start: 2027-02-01
    end: 2027-02-14
```

`delegate_type` es `user`, `group` o `role`, `user` si se omite, y dice qué nombra `delegate_to`.

---

## LDAP y SSO

Los directorios LDAP y los proveedores SSO son listas, y cada uno nombra la credencial con la que inicia sesión.

```yaml
controller_ldap:
  - name: main
    server: ldap.example.com
    credential: ldap-bind
    position: 1
controller_sso:
  - name: corp
    provider: entraid
    credential: corp-client
    enable: true
  - name: portal
    provider: jwt
    issuer: https://keycloak.example.com/realms/example
    audience: ansibleforms-api
    username_claim: preferred_username
    groups_claim: groups
    enable: true
```

La entrada llamada `main` es el directorio principal, que nunca se renombra ni se elimina. `position` mantiene el orden de búsqueda, y `domains` los dominios de inicio de sesión del directorio.

Un `provider` es uno de estos tres, y `auto_login: true` en una entrada omite la página de inicio de sesión para ella:

| `provider` | Qué es | Habilitados a la vez |
|---|---|---|
| `entraid` | [Microsoft Entra ID](../authentication/entra-id.html) | uno |
| `oidc` | [OIDC](../authentication/oidc.html) | uno |
| `jwt` | [Autenticación JWT](../authentication/jwt.html), solo para la API, desde la 7.10.0; no tiene credencial | varios |

---

## Repositorios

Un repositorio puede contener los demás repositorios, en el formato de los elementos `repositories:` de la semilla de configuración.

```yaml
controller_repositories:
  - name: forms
    uri: https://git.example.com/forms.git
    branch: main
    credential: git-bot
    use_for_forms: true
    cron: "*/15 * * * *"
```

El repositorio que los contiene nunca está en sus propios archivos, una entrada nunca define `use_for_repositories`, y un usuario o un token en la `uri` se rechaza: nombra una credencial en su lugar. Una entrada eliminada borra su repositorio, salvo que tenga cambios aún sin enviar. Cuando ningún archivo da ya `controller_repositories:`, los repositorios se quedan en la aplicación, desvinculados. Un uso que ya tiene otro repositorio se rechaza, y el resto de la entrada se aplica.

---

## Credenciales, almacenes de secretos y bases de datos

Primero se leen las credenciales, y después todo lo que nombra alguna de ellas.

```yaml
controller_credentials:
  - name: git-bot
    credential_type: git
    user: bot
    password: ${GIT_BOT_TOKEN}
  - name: cmdb-login
    credential_type: database
    db_type: mysql
    host: db.example.com
    port: 3306
    user: svc_forms
    password: ${CMDB_PASSWORD}
controller_secret_stores:
  - name: vault
    type: vault
    credential: vault-login
controller_databases:
  - name: cmdb
    description: The CMDB
    credential: cmdb-login
```

Eliminar la entrada de una credencial mientras algo aún la usa se rechaza, y se indica en la salida del pull.

---

## Registros

Desde la 7.9.0 los [registros](../registries.html) son una lista `controller_registries:`, y cada uno nombra su credencial, de tipo registro.

```yaml
controller_registries:
  - name: ghcr
    description: The team's images
    url: ghcr.io/myorg
    credential: ghcr-login
  - name: lab
    url: registry.lab.example.com:5000
    tls_verify: false
```

La `url` de un registro es su host, con su puerto y su ruta si los tiene. Su `credential` se omite para un registro público, y `tls_verify` está activado salvo que se diga otra cosa. No se puede quitar una entrada que aún nombra un entorno de ejecución (`registry: { name: ghcr }`).

---

## Runners

Un runner nombra su credencial, del tipo del runner, y espera mientras falta.

```yaml
controller_runners:
  - name: rte-main
    type: rte
    rte_mode: outbound
    credential: rte-main
    rte_max_jobs: 4
    is_default: true
    enabled: true
```

Un runner que [se registró por sí mismo](../runners/list.html#registration-in-database-mode) en modo base de datos, o uno que espera aprobación, se queda en la aplicación.

---

## Desactivados

Desde la 7.9.0 una entrada de un repositorio, una credencial, un almacén de secretos, una base de datos o un registro que está desactivado dice `enabled: false`.

La aplicación solo lo escribe para uno que está desactivado, y una entrada sin él está activada. Consulta [Desactivar un repositorio](adding.html#turning-a-repository-off) y [Desactivar una credencial](../credentials.html#turning-a-credential-off).

---

## SSH

La clave SSH de la aplicación y los hosts en los que confía son un mapa, leído justo después de los repositorios, antes de clonarlos.

```yaml
controller_ssh:
  private_key: ${SSH_PRIVATE_KEY}
  known_hosts:
    - git.example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
```

`private_key` es solo una referencia `${ENV}`, nunca se escribe en git: si se omite, la aplicación conserva la suya. `known_hosts` contiene una línea de known_hosts por servidor, y una lista vacía los borra.

---

## Notificaciones y syslog

Los canales de notificación, los servidores syslog y, desde la 7.13.0, los colectores de trazas son listas de entradas; una app de Slack, desde la 7.12.0, nombra una credencial para cada uno de sus dos tokens.

```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login
    from_address: ansibleforms@example.com
    is_active: true
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
  - name: dba-slack                    # una app de Slack: las aprobaciones se responden en Slack
    type: slack
    delivery: app
    chat_id: C0123456789
    token_credential: slack-bot
    app_token_credential: slack-app
controller_syslog:
  - name: siem
    host: siem.example.com
    port: 6514
    protocol: tls4
    receives: audit
controller_tracing:                    # los colectores de Conexiones > Trazas
  - name: tempo
    url: https://tempo.example.com:4318
    credential: tempo-login            # una credencial de tipo tracing
    sample_percent: 50
```

---

## Asistente de chat y MCP

El asistente de chat y los ajustes de MCP son un mapa cada uno.

```yaml
controller_chat_assistant:
  enable_chat: true
  provider: openai
  model: gpt-5
  api_key: ${CHAT_API_KEY}
  allow_job_status: false
controller_mcp:
  enable_mcp: true
  mcp_read_only: true
  mcp_chat_forms_only: false
```

`enable_chat` y las claves de MCP son nombres de variable de entorno en minúsculas. Una variable definida en el entorno real nunca se escribe, y un mapa que la da se rechaza. `api_key` es solo una referencia `${ENV}`, o se omite. Un archivo que cambia el proveedor, la dirección o la comprobación del certificado del chat sin dar su clave o su credencial borra las guardadas, para que la clave nunca vaya a otro servidor.
