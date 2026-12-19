---
layout: default
title: Aprobaciones
parent: Tu perfil
nav_order: 6
translated_from: ee21a50a3e8e328c74d2ed11236047ca0b9ab300
---

# Aprobaciones
{: .no_toc }

Tus aprobaciones a un usuario, grupo o rol mientras no estás
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Qué hace una delegación

Desde 7.12.0 una delegación pasa tus aprobaciones a otra persona durante un tiempo, por unas vacaciones por ejemplo. Va a uno de tres:

- **Un usuario**: ese usuario vota por ti.
- **Un grupo**: cualquier miembro del grupo vota por ti.
- **Un rol**: cualquiera con el rol vota por ti.

Del primer al último día, ambos incluidos, en la zona horaria de la app (**Configuración > Apariencia > Valores predeterminados**), tu delegado aprueba o rechaza por ti en cada etapa de aprobación que te nombra: por uno de tus roles, uno de tus grupos o tu usuario. Ver [Delegación](../forms/approval.html#delegation) en la página de la aprobación.

- Un grupo o un rol se comprueba al votar: quien esté en él entonces puede votar por ti.
- Cuentas una vez en el quórum de la etapa, vote quien vote por ti.
- Los votos del job dicen quién votó y por quién: `approved by john, for ldap/maria`.
- A través de un grupo o un rol dicen también cuál: `approved by john (ldap/DBAs), for ldap/maria`.
- Tu delegado nunca vota por ti en un trabajo que lanzaste tú, salvo que la aprobación defina `allowSelf`.
- Tu delegado no puede pasar a otro lo que le delegaste, y una delegación no tiene efecto mientras cualquiera de los dos esté bloqueado.
- Tus grupos son los de tu último inicio de sesión: un usuario de directorio que nunca inició sesión aún no tiene ninguno.

---

## La vista

Desde 7.12.0 **Perfil > Aprobaciones** tiene dos pestañas, cada una una tabla con su recuento junto a su nombre:

- **Mis delegaciones** (`/profile/approvals`): las delegaciones que diste, con **Delegado en**, el primer y el último día y un comentario.
- **Delegadas en mí** (`/profile/approvals/to-me`): las delegaciones que te llegan, con **Delegado por**, de solo lectura.

**Delegadas en mí** lista las que te dieron por tu nombre, y las que te llegan por uno de tus grupos o roles. Su columna **Delegado en** muestra cuál. Cada pestaña tiene la búsqueda habitual, **Columnas** y **Exportar CSV** en la línea del título.

---

## Una nueva delegación

**Nueva delegación**, en la línea del título de **Mis delegaciones**, abre un diálogo. Su primer campo, **Delegar en**, elige el tipo: **Usuario**, **Grupo** o **Rol**. El campo de debajo sigue la elección:

- **Usuario**: `ldap/maria`. Quién aprueba por ti, como tipo/usuario; un nombre solo es local.
- **Grupo**: `ldap/DBAs`. Cualquier miembro del grupo puede aprobar por ti.
- **Rol**: `dba`. Cualquiera con el rol puede aprobar por ti.

Mientras escribes sugiere tus propios grupos y roles, y todos los usuarios, grupos y roles cuando puedes verlos en la configuración. Un nombre desconocido se acepta igualmente, como un usuario de directorio que aún no ha iniciado sesión.

Después **Inicio** y **Fin**, el primer y el último día, y un **Comentario** opcional, por ejemplo el motivo.

- Se rechaza una delegación a uno mismo, una que termina antes de empezar o una que se solapa con otra tuya.
- **Eliminar delegación**, en el menú de una fila, termina una.
- Una delegación guardada en un repositorio muestra un candado en su lugar y se cambia en sus archivos.

---

## Quién puede delegar

Todo usuario puede, salvo que uno de sus roles desactive la opción de rol `allowApprovalDelegation` (ver [Opciones de rol](../repositories/roles.html#role-options)). Entonces la vista lo dice y no ofrece **Nueva delegación**.

---

## Todas las delegaciones, en la configuración

**Configuración > Acceso > Delegaciones** lista las delegaciones de todos los usuarios, para un admin, con el icono de un usuario, un grupo o un rol delante de cada delegado. **Nuevo** y **Editar** abren el mismo diálogo, también con **Usuario**. Una delegación también puede venir de un repositorio con el tipo de uso **Delegaciones**, en una lista `controller_approval_delegations:` (ver [Configuración en git](../repositories/config-as-code.html#approval-delegations)), o de la sección `approval_delegations:` del seed:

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

Cada entrada se identifica por su usuario y su primer día.
