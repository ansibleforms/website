---
layout: default
title: "Bloquear un inicio de sesión"
parent: "Usuarios y grupos"
nav_order: 4
translated_from: e25457cd15d05260cbf0901d45d8d4ce88073fe8
---

# Bloquear un inicio de sesión
{: .no_toc }

Dejar fuera a un usuario sin eliminar nada
{: .fs-6 .fw-300 }

---

Para administradores: termina las sesiones de un usuario y rechaza su próximo inicio de sesión.

El interruptor **Permitir inicio de sesión** de la página de un usuario lo bloquea, sea local o de un directorio, sin eliminar nada.

Al desactivarlo y guardarlo con **Guardar**, tras una confirmación, las sesiones y los tokens de API del usuario terminan al instante y se rechaza cada inicio de sesión hasta que vuelvas a activarlo. La lista de usuarios tiene **Bloquear inicio de sesión** y **Permitir inicio de sesión** en el menú de cada fila para lo mismo, sin guardar. Un token de un proveedor de [Autenticación JWT](../authentication/jwt.html) se rechaza en 30 segundos como mucho.

No puedes bloquear al usuario `admin`, ni tu propio inicio de sesión.
