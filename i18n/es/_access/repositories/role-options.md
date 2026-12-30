---
layout: default
title: "Opciones de rol"
parent: "Roles"
nav_order: 4
translated_from: 8bacc8464c010752d84613b4131b1f6b3129273c
---

# Opciones de rol
{: .no_toc }

Qué permite un rol a sus miembros, y cómo se combinan las opciones de varios roles
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para admins: cada opción de un [rol](roles.html), qué permite y quién la tiene cuando ningún rol dice otra cosa.

---

## Las opciones

Las `options` de un rol activan o desactivan funciones para sus miembros. La página del rol las muestra en cinco grupos, cada opción con una (i) que dice lo que da, el mismo texto que muestra la vista **Permisos** del perfil:

| Opción | Permite al usuario | Predeterminado |
|---|---|---|
| **Configuración** | | |
| `showSettings` | Ver y cambiar todas las páginas de configuración; el registro del servidor y las copias de seguridad tienen sus propias opciones | Solo admins |
| `showAppearanceSettings` | Cambiar la configuración de apariencia, sin el resto de la configuración (desde la 7.3.0) | Desactivado |
| `showAccessSettings` | Gestionar los usuarios, los grupos, las delegaciones y el aviso legal, hasta sus propios permisos, sin el resto de la configuración (desde la 7.13.0) | Desactivado |
| `showConnectionsSettings` | Gestionar la configuración de conexiones (credenciales, runners y más), y SSH, el asistente de chat y MCP, sin el resto de la configuración (desde la 7.3.0) | Desactivado |
| `allowBackupOps` | Hacer copias de seguridad de la base de datos y restaurarla | Solo admins |
| **Observabilidad** | | |
| `showObservability` | Ver todas las [páginas de observabilidad](../observability/) salvo los dos registros, sin la configuración (desde la 7.13.0) | Solo admins |
| `showLogs` | Ver el registro del servidor | Solo admins |
| `showAuditLog` | Ver el registro de auditoría, sin el resto de la configuración (desde la 7.3.0) | Solo admins |
| **Diseñador** | | |
| `showDesigner` | Ver y usar el diseñador | Solo admins |
| `allowFormDesign` | Editar los formularios, las categorías y las constantes en el diseñador. Sin ella, solo lectura (desde la 7.3.0) | Activado |
| `designAllForms` | Ver y editar todos los formularios en el diseñador. Sin ella, solo los formularios de los roles del usuario (desde la 7.5.0) | Activado |
| `allowPlaybookDesign` | Editar los playbooks en el diseñador: guardarlos, crearlos, quitarlos y hacer push. Sin ella, solo lectura | Activado |
| `designAllPlaybooks` | Ver y editar todos los playbooks en el diseñador. Sin ella, solo los que usan los formularios del usuario o que ningún formulario usa aún (desde la 7.5.0) | Activado |
| `allowWorkflowDesign` | Editar los workflows en el diseñador: guardarlos, crearlos, quitarlos y hacer push. Sin ella, solo lectura | Activado |
| `designAllWorkflows` | Ver y editar todos los workflows en el diseñador. Sin ella, solo los que usan los formularios del usuario o que ningún formulario usa aún (desde la 7.5.0) | Activado |
| `allowInventoryDesign` | Editar los inventarios en el diseñador: guardarlos, crearlos, quitarlos y hacer push. Sin ella, solo lectura | Activado |
| `allowVarsFileDesign` | Editar los archivos de variables en el diseñador: guardarlos, crearlos, quitarlos y hacer push. Sin ella, solo lectura | Activado |
| `allowRteDesign` | Editar los [entornos de ejecución](../rte/designer.html) en el diseñador. Sin ella, solo lectura (desde la 7.8.0) | Activado |
| `allowRteBuild` | Construir los entornos de ejecución en un [builder](../rte/builder.html) (desde la 7.8.0) | Solo admins |
| `manageBuilders` | Añadir, cambiar, aprobar, rechazar y quitar builders (desde la 7.8.0). Antes de la 7.14.0 el servidor solo aceptaba estas acciones de un admin | Solo admins |
| **Trabajos** | | |
| `showJobs` | Ver la página de trabajos | Activado |
| `showAllJobLogs` | Ver los trabajos de todos los usuarios, no solo los suyos | Solo admins |
| `manageAllJobs` | Abortar, eliminar y relanzar los trabajos de todos los usuarios; eliminar y relanzar también necesitan las dos opciones siguientes (desde la 7.3.0). Desde la 7.14.0, los trabajos de un formulario con `abortable: false` solo los aborta un admin | Solo admins |
| `showExtravars` | Ver las extravars de un formulario y de un trabajo | Activado |
| `showDebugButtons` | Ver los botones de depuración de un formulario | Activado |
| `showArtifacts` | Ver los artefactos de un trabajo: lo que devuelve un trabajo en AWX, o lo que un playbook recogió con `set_stats` | Activado |
| `allowVerboseMode` | Ejecutar trabajos en modo detallado | Activado |
| `allowCheckMode` | Ejecutar trabajos en [modo check](../jobs/actions.html#check-mode), una simulación (desde 7.13.0) | Activado |
| `allowJobRelaunch` | Relanzar un trabajo con los datos del formulario de una ejecución anterior | Solo admins |
| `allowJobDeletion` | Eliminar trabajos: los suyos, o los de todos los usuarios con `manageAllJobs`. Sin ella, el historial de trabajos se conserva completo (desde la 7.3.0) | Activado |
| `allowScheduledJobs` | Crear y gestionar programaciones recurrentes y puntuales, en la página **Programaciones** (consulta el aviso más abajo) | Solo admins |
| `allowPlannedJobs` | Planificar un trabajo para que se ejecute una vez a una hora fijada (**Ejecutar más tarde**) | Activado |
| `allowStoredJobs` | Guardar los datos de un formulario y volver a cargarlos más tarde | Activado |
| `allowStoredJobsShare` | Compartir un [trabajo almacenado](../jobs/stored-jobs.html) con otros usuarios, que lo cargan desde el formulario; sigue siendo suyo (desde la 7.5.0) | Solo admins |
| `allowStoredJobsViewAll` | Ver y cargar los trabajos almacenados que compartieron otros usuarios (desde la 7.5.0) | Solo admins |
| `allowFileUploads` | Subir archivos mediante los campos de archivo de un formulario (desde la 7.3.0) | Activado |
| `allowApprovalDelegation` | Ceder sus aprobaciones a otro usuario durante un tiempo, en [Perfil > Aprobaciones](../profile/approvals/delegating.html) (desde la 7.12.0) | Activado |
| **Acceso e integraciones** | | |
| `admin` | Ser administrador, como los miembros del rol `admin`: todos los formularios, el diseñador, la configuración y los usuarios (desde la 7.6.0) | Desactivado; siempre activado para `admin`, nunca para `default` |
| `allowLogin` | Iniciar sesión en AnsibleForms | Activado |
| `allowChat` | Usar el [asistente de chat](../chat/), cuando está habilitado | Activado |
| `allowMcp` | Usar el [servidor MCP](../mcp/) desde un agente de IA, cuando está habilitado | El `allowChat` del rol |
| `allowApiTokens` | Crear [tokens de API](../profile/api-token.html) para scripts, hasta la duración máxima que permite la instancia (desde la 7.3.0) | Solo admins |
| `extendedTokenExpiration` | Crear también tokens de API que no caducan nunca; necesita `allowApiTokens` | Desactivado |

---

## Opciones que incluyen otras

Algunas opciones incluyen otras, y la página del rol muestra las incluidas activadas y en gris:

- **`showSettings`** da también `showAppearanceSettings`, `showAccessSettings`, `showConnectionsSettings`, `showObservability` y `showAuditLog`.
- **`manageAllJobs`** da también `showAllJobLogs`, ya que actuar sobre los trabajos de todos implica verlos.
- **Las opciones de diseño** solo cuentan con `showDesigner`, y `extendedTokenExpiration` solo con `allowApiTokens`.
- **`allowStoredJobsShare`** y **`allowStoredJobsViewAll`** solo cuentan con `allowStoredJobs`.

Hasta la 7.2.0, `showAllJobLogs` también permitía al usuario abortar y eliminar los trabajos que mostraba; desde la 7.3.0 eso requiere `manageAllJobs`. Un rol de antes de la 7.3.0 con `extendedTokenExpiration` y sin `allowApiTokens` recibe `allowApiTokens`, así que conserva sus tokens.

`designAllForms`, `designAllPlaybooks` y `designAllWorkflows` están siempre activadas para los admins, y lo que el diseñador muestra a un usuario sin ellas se describe en [Diseñadores limitados](../designer/#limited-designers).

`admin` hace administradores a los usuarios de un rol se llame como se llame: reciben el rol `admin` al iniciar sesión, con sus valores predeterminados. Solo un administrador lo activa en un rol que tiene miembros, o añade miembros a un rol así, y se rechaza guardar unos roles que quitarían la administración al administrador que los guarda.

---

## Cómo se combinan varios roles

**Solo admins** significa activado para los usuarios que tienen el rol `admin`, y desactivado para todos los demás. Cuando un usuario coincide con varios roles, las opciones se combinan así:

- **Entre los roles del usuario**, una opción solo está activada cuando todos los roles que la definen coinciden: gana un `false` explícito. `admin` es la excepción: basta con un rol que la dé.
- **El rol `default`** completa las opciones que no define ningún otro rol del usuario, así que puede dar valores para todos.
- **Las opciones que no se definen en ningún sitio** toman el valor predeterminado de la tabla.

`showExtraVars`, con V mayúscula, se acepta como otra forma de escribir `showExtravars`; cuando cualquiera de las dos es `false`, la opción está desactivada.

---

## Opciones que conceder con cuidado

Dos opciones pueden hacer más daño de lo que sugieren sus nombres, una por lo que da y otra por lo que quita.

{: .warning }
> Trata `allowScheduledJobs` como una opción de nivel de admin. Las programaciones no pertenecen al usuario que las creó: todo usuario con la opción ve y puede cambiar todas las programaciones. Una programación además se ejecuta con derechos de admin, para cualquier formulario, sea cual sea el acceso del creador. Concédela solo a roles en los que confiarías como admins.

{: .warning }
> `allowLogin: false` en el rol `default` deja fuera a todo usuario cuyos otros roles no definan `allowLogin: true`, incluidos los admins. Vuelve a concederla en los roles que deben iniciar sesión antes de guardar. La aplicación rechaza un guardado que quitaría el inicio de sesión o la configuración al admin que guarda, pero no a los demás admins, y un cambio hecho en git no se comprueba en este sentido.
