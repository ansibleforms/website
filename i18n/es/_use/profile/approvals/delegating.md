---
layout: default
title: "Delegar tus aprobaciones"
parent: "Aprobaciones"
nav_order: 2
translated_from: d0d7990c4217b9e8c59d9414565dba717b41ff6a
---

# Delegar tus aprobaciones
{: .no_toc }

Dejar que otra persona apruebe por ti mientras no estás
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos los que aprueban trabajos: qué puede hacer un delegado, y cómo nombrar uno.

---

## Qué hace una delegación

Desde la 7.12.0 una delegación pasa tus aprobaciones a otra persona durante un tiempo, por unas vacaciones por ejemplo. Va a uno de tres:

- **Un usuario**: ese usuario vota por ti.
- **Un grupo**: cualquier miembro del grupo vota por ti.
- **Un rol**: cualquiera con el rol vota por ti.

Del primer al último día, ambos incluidos, en la zona horaria de la aplicación (**Configuración > Apariencia > Valores predeterminados**), tu delegado aprueba o rechaza por ti en cada etapa de aprobación que te nombra: por uno de tus roles, uno de tus grupos o tu usuario. Ver [Delegación](../../forms/approval.html#delegation) en la página de la aprobación.

- Un grupo o un rol se comprueba al votar: quien esté en él entonces puede votar por ti.
- Cuentas una vez en el quórum de la etapa, vote quien vote por ti.
- Los votos del trabajo dicen quién votó y por quién: `approved by john, for ldap/maria`.
- A través de un grupo o un rol dicen también cuál: `approved by john (ldap/DBAs), for ldap/maria`.
- Tu delegado nunca aprueba por ti un trabajo que lanzaste tú, salvo que la aprobación defina `allowSelf`, pero puede rechazarlo.
- Tu delegado no puede pasar a otro lo que le delegaste, y una delegación no tiene efecto mientras cualquiera de los dos esté bloqueado.
- La campana y **Trabajos > Esperando aprobación** muestran a tu delegado los trabajos que esperan tu respuesta. Un mensaje sigue yendo solo a las direcciones y los canales que nombra el formulario, así que avisa a tu delegado, o usa un canal compartido.
- Tu delegado también puede votar desde Slack: el voto cuenta por ti allí como en la aplicación.
- Los grupos son los del último inicio de sesión: un usuario externo (LDAP o SSO) que nunca inició sesión aún no tiene ninguno.

---

## La vista Aprobaciones

Desde la 7.12.0 **Perfil > Aprobaciones** tiene dos pestañas, cada una una tabla con su recuento junto a su nombre:

- **Mis delegaciones** (`/profile/approvals`): las delegaciones que diste, con **Delegado en**, el primer y el último día y un comentario.
- **Delegadas en mí** (`/profile/approvals/to-me`): las delegaciones que te llegan, con **Delegado por**, de solo lectura.

**Delegadas en mí** lista las que te dieron por tu nombre, y las que te llegan por uno de tus grupos o roles. Su columna **Delegado en** muestra cuál. Cada pestaña tiene la búsqueda habitual, **Columnas** y **Exportar CSV** en la línea del título.

---

## Una nueva delegación

**Nueva delegación**, en la línea del título de **Mis delegaciones**, abre un diálogo. Su primer campo, **Delegar en**, elige el tipo: **Usuario**, **Grupo** o **Rol**. El campo de debajo sigue la elección:

- **Usuario**: `ldap/maria`. Quién aprueba por ti, como tipo/usuario; un nombre solo es local.
- **Grupo**: `ldap/DBAs`. Cualquier miembro del grupo puede aprobar por ti.
- **Rol**: `dba`. Cualquiera con el rol puede aprobar por ti.

Un rol se elige de una lista de todos los roles de la aplicación. Un usuario o un grupo se escribe: se sugieren tus propios grupos, y todos los usuarios y grupos cuando puedes verlos en la configuración. Un nombre desconocido se acepta igualmente, como un usuario externo (LDAP o SSO) que aún no ha iniciado sesión.

Después **Inicio** y **Fin**, el primer y el último día, y un **Comentario** opcional, por ejemplo el motivo.

- Se rechaza una delegación a uno mismo, una que termina antes de empezar o una que se solapa con otra tuya.
- **Eliminar delegación**, en el menú de una fila, termina una.
- Una delegación guardada en un repositorio o en la semilla de configuración muestra un candado en su lugar, y se cambia allí.
- Una delegación que ha terminado deja de aparecer en la lista.
- Con la [opción de rol](../../repositories/role-options.html) `allowApprovalDelegation` desactivada no puedes delegar, y las delegaciones que ya hiciste dejan de contar.
