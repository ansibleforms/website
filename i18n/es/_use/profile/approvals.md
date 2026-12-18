---
layout: default
title: Aprobaciones
parent: Tu perfil
nav_order: 6
translated_from: 6f23763aa676f77549aa2eff602909b856ad7196
---

# Aprobaciones
{: .no_toc }

Cede tus aprobaciones a otro usuario mientras no estás
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Qué hace una delegación

Desde la 7.12.0 una delegación cede tus aprobaciones a otro usuario durante un tiempo, por ejemplo en vacaciones.

Del primer al último día, ambos incluidos, en la zona horaria de la app (**Configuración > Apariencia > Valores predeterminados**), tu delegado aprueba o rechaza por ti en cada etapa de aprobación que te nombra: por uno de tus roles, uno de tus grupos o tu usuario. Los votos del trabajo dicen quién votó y por quién, `approved by john, for ldap/maria`, y cuentas una vez en el quórum de la etapa, vote quien vote. Ver [Delegación](../forms/approval.html#delegation) en la página de la aprobación.

- Tu delegado nunca vota por ti en un trabajo que lanzaste tú, salvo que la aprobación defina `allowSelf`.
- Tu delegado no puede pasar a otro lo que le delegaste, y una delegación no tiene efecto mientras cualquiera de los dos esté bloqueado.
- Tus grupos son los de tu último inicio de sesión: un usuario de directorio que nunca inició sesión aún no tiene ninguno.

---

## Tus delegaciones

**Perfil > Aprobaciones** lista tus delegaciones, con el usuario, el primer y el último día y un comentario. **Nueva delegación**, en la línea del título, abre un diálogo:

| Campo | Qué admite |
|---|---|
| **Delegar en** | El usuario, como `<type>/<username>`: `ldap/john`, `entraid/anna`, o un nombre solo para un usuario local |
| **Inicio**, **Fin** | El primer y el último día |
| **Comentario** | Opcional, por ejemplo el motivo |

Se rechaza una delegación a uno mismo, una que termina antes de empezar o una que se solapa con otra tuya. **Eliminar delegación**, en el menú de una fila, termina una. Una delegación guardada en un repositorio muestra un candado en su lugar y se cambia en sus archivos.

Debajo, **Delegadas en mí** lista las delegaciones que otros te dieron, de solo lectura.

---

## Quién puede delegar

Todo usuario puede, salvo que uno de sus roles desactive la opción de rol `allowApprovalDelegation` (ver [Opciones de rol](../repositories/roles.html#role-options)). Entonces la vista lo dice y no ofrece **Nueva delegación**.

---

## Todas las delegaciones, en la configuración

**Configuración > Acceso > Delegaciones** lista las delegaciones de todos los usuarios, para un admin. **Nuevo** y **Editar** abren el mismo diálogo, también con **Usuario**. Una delegación también puede venir de un repositorio con el tipo de uso **Delegaciones**, en una lista `controller_approval_delegations:` (ver [Configuración en git](../repositories/config-as-code.html#approval-delegations)), o de la sección `approval_delegations:` del seed:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays
```

Cada entrada se identifica por su usuario y su primer día.
