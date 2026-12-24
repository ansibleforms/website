---
layout: default
title: "Gestionar delegaciones"
parent: "Aprobaciones"
nav_order: 3
translated_from: 0e7e776d5522db6be72a855a9b4ad8e997202376
---

# Gestionar delegaciones
{: .no_toc }

Quién puede delegar, y las delegaciones de todos los usuarios
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: la opción de rol, la lista en Configuración y las delegaciones guardadas en archivos.

---

## Quién puede delegar

Todo usuario puede, salvo que uno de sus roles desactive la opción de rol `allowApprovalDelegation` (ver [Opciones de rol](../../repositories/role-options.html)). Entonces la vista lo dice y no ofrece **Nueva delegación**.

---

## Todas las delegaciones, en la configuración

**Configuración > Acceso > Delegaciones** lista las delegaciones de todos los usuarios, para quienes tienen la opción de rol `showSettings` o, desde la 7.13.0, `showAccessSettings`, con el icono de un usuario, un grupo o un rol delante de cada delegado. **Nueva delegación** y **Editar** abren el mismo diálogo, también con **Usuario**. Una delegación también puede venir de un repositorio con el tipo de uso **Delegaciones**, en una lista `controller_approval_delegations:` (consulta [Configuración como código](../../repositories/config-types.html#approval-delegations)), o de la sección `approval_delegations:` de la semilla de configuración:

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

`delegate_type` es `user`, `group` o `role`, `user` si se omite, y dice qué nombra `delegate_to`. Cada entrada se identifica por su usuario y su primer día.
