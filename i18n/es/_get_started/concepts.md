---
layout: default
title: "Conceptos"
nav_order: 3
translated_from: 47a680671c91cc1711e72bcf90416e2d6573f5e9
---

# Conceptos
{: .no_toc }

Los términos que se usan en esta documentación, cada uno enlazado a su página
{: .fs-6 .fw-300 }

---

## Glosario

Los términos por orden alfabético:

| Término | Significado |
|---|---|
| **[Runner de AnsibleForms](rte/runner/)** | El runner que ejecuta los playbooks y los workflows, de tipo **AnsibleForms** en la aplicación; ejecuta cada trabajo en un contenedor o pod propio |
| **[Punto de aprobación](forms/approval.html)** | Una pausa en un trabajo hasta que lo aprueban suficientes de sus aprobadores, o uno de ellos lo rechaza |
| **[Builder](rte/builder.html)** | Un servicio que construye los entornos de ejecución definidos en el Diseñador y sube sus imágenes a un registro; no ejecuta trabajos |
| **[Categoría](repositories/categories.html)** | Un grupo del árbol de formularios que se muestra en la página Formularios, guardado bajo `controller_categories:` |
| **[Semilla de configuración](seed/)** | Un archivo YAML (`CONFIG_SEED_PATH`) que declara los objetos de administración, como runners y credenciales |
| **[Configuración en git](repositories/config-as-code.html)** | Configuración como código: los ajustes, el acceso y las conexiones guardados en un repositorio git, leídos y escritos en ambos sentidos |
| **[Constante](repositories/constants.html)** | Un valor que todo formulario puede nombrar en un marcador, `$(NAME)`, guardado bajo `controller_constants:` |
| **[Controlador](how-it-works.html#architecture)** | El servidor de AnsibleForms: la interfaz web, la API y la base de datos que hay detrás; entrega cada trabajo a un runner y no ejecuta ningún playbook por sí mismo |
| **[Credencial](credentials.html)** | Un login guardado, cifrado con `ENCRYPTION_SECRET`: un usuario y una contraseña (y host, puerto, base de datos) o, desde la 7.3.0, la dirección y los secretos de un servicio, como un directorio LDAP, un proveedor de SSO, un runner o un HashiCorp Vault |
| **[Diseñador](designer/)** | El editor del navegador para categorías, constantes, formularios, playbooks, inventarios, archivos de variables, workflows y entornos de ejecución, que usa una sola persona a la vez |
| **[Entorno de ejecución](runtime-environments.html)** | EE, para abreviar: la imagen en la que se ejecuta un trabajo, con python, ansible-core y las colecciones (`ansibleforms-rte-full` o una propia) |
| **[Expresión](expressions/)** | JavaScript que calcula el valor de un campo, en el navegador (`runLocal: true`) o en el servidor |
| **[Extravars](formfields/)** | Las variables que se envían al playbook o a la plantilla, construidas a partir de los valores de los campos |
| **[Formulario](forms/)** | Una definición YAML que recoge datos y ejecuta un playbook, una plantilla o un workflow |
| **[Campo de formulario](formfields/)** | Una entrada de un formulario, como `text`, `enum` o `checkbox`; su valor se convierte en una extravar |
| **[Trabajo](jobs/)** | Una ejecución de un formulario, con su estado, sus extravars y su salida, que se conserva en el historial de trabajos |
| **[Token de unión](runners/list.html#join-tokens)** | Un token (`afj_...`) que aprueba un runner o builder nuevo al instante, sin esperar a un admin |
| **[Validación del lanzamiento](launch-validation/)** | La comprobación de un lanzamiento por el propio servidor, de sus reglas y sus extravars, lo envíe quien lo envíe |
| **[Runner de Node](rte/run.html)** | El primer runner de AnsibleForms, el servidor arrancado con `AF_ROLE=rte`, que ejecuta cada playbook dentro de su propio contenedor; obsoleto, se elimina en la 8.0 |
| **[Canal de notificación](notification-channels.html)** | Un servidor de correo, un canal de Slack o Teams, un chat de Telegram o un webhook al que van las notificaciones y las solicitudes de aprobación |
| **[Carpeta persistente](customization/paths.html)** | La carpeta que contiene los archivos que AnsibleForms debe conservar entre reinicios y actualizaciones |
| **[Marcador](expressions/placeholders.html)** | Una referencia escrita `$(name)`, que se sustituye por el valor de otro campo, una constante o el usuario actual |
| **[Registro](registries.html)** | El registro de contenedores al que se suben y del que se descargan las imágenes de los entornos de ejecución |
| **[Repositorio](repositories/)** | Un remoto git que AnsibleForms clona y mantiene al día, para los formularios, los playbooks o los ajustes que nombran sus tipos de uso |
| **[Rol](repositories/roles.html)** | Un conjunto de usuarios y grupos; un formulario lista los roles que pueden verlo y ejecutarlo, `default` para todos |
| **[Opción de rol](repositories/role-options.html)** | Un interruptor de un rol que permite a sus miembros una función, como `showDesigner` o `allowJobRelaunch` |
| **[Runner](runners.html)** | Dónde se ejecuta un trabajo, añadido en **Conexiones > Runners**: un runner de AnsibleForms para playbooks, o AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins para plantillas y jobs. Un formulario elige uno con `runner:`, o se ejecuta en el runner predeterminado de su tipo |
| **[Programación](jobs/schedules.html)** | Un formulario previsto para ejecutarse más tarde, una vez a una hora elegida o de forma repetida |
| **[Almacén de secretos](secret-stores/)** | Una conexión a HashiCorp Vault o CyberArk que proporciona el usuario y la contraseña de una credencial |
| **[Subform](forms/subform.html)** | Un conjunto reutilizable de campos que describe las filas de un campo `list` o el objeto de un campo `yaml` |
| **[Worker](production/scaling.html#roles)** | El trabajo de fondo del controlador, como las programaciones, las copias de seguridad y las sincronizaciones de repositorios; un proceso aparte cuando hay varios nodos del controlador |
| **[Workflow](workflows/)** | Un grafo de playbooks, aprobaciones y otros workflows enlazados en caso de éxito, de fallo o siempre, con la sintaxis de AWX |
{: .terms }
