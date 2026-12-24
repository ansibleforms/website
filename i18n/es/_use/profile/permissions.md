---
layout: default
title: "Permisos"
parent: "Tu perfil"
nav_order: 4
translated_from: 9ed2f29b8c402e95e84944d94f95ced2a96dd901
---

# Permisos
{: .no_toc }

Qué te permiten hacer tus roles
{: .fs-6 .fw-300 }

---

Las opciones de rol se agrupan en pestañas, cada una con cuántas de sus opciones tienes, como `5/8`:

| Pestaña | Opciones sobre |
|---|---|
| **Acceso e integraciones** | Ser admin, el inicio de sesión, el asistente de chat, el servidor MCP y los tokens de API |
| **Diseñador** | Abrir el diseñador, editar formularios, playbooks, workflows, inventarios, archivos de variables y entornos de ejecución, y gestionar builders |
| **Jobs** | Ver los trabajos y sus extravars o artifacts, relanzar, eliminar, programar y guardar trabajos, subir archivos y delegar tus aprobaciones |
| **Observabilidad** | Las páginas de observabilidad, el registro del servidor y el registro de auditoría |
| **Configuración** | Las páginas de configuración, todas o solo Apariencia, Acceso o Conexiones, y las copias de seguridad |
| **Otros** | Una opción definida a mano en un rol que no está en ninguna otra pestaña; siempre la última pestaña |

Las demás pestañas van en orden alfabético. Cada pestaña es una tabla con las columnas **Ajuste** (la opción), **Descripción** (qué hace) y **Tu acceso**: **Permitido** o **No permitido**. Una opción que se aplica por otra lo indica bajo su descripción: **Incluido en** una opción que tienes la activa, y **Necesita** una opción que no tienes la mantiene desactivada.

Las opciones vienen de las `options` de tus roles; la página [Roles](../repositories/role-options.html) explica cómo se combinan.
