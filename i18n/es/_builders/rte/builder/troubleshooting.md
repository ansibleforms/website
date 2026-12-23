---
layout: default
title: "Resolución de problemas"
parent: "Builder de AnsibleForms"
nav_order: 6
translated_from: 9d17a2672db9f0bc5f2d01b436c45924c206af56
---

# Resolución de problemas
{: .no_toc }

Qué significan los mensajes del builder, y qué comprobar
{: .fs-6 .fw-300 }

---

Para administradores cuyo builder no arranca, no se une o no sube imágenes.

El log del builder dice por qué no puede arrancar o unirse; los errores propios de una compilación están en el log de su trabajo.

| Qué ves | Qué comprobar |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Ejecútalo con las dos opciones de seguridad, o define `BUILDKIT_HOST`. Con Podman rootless, añade `--user 0 --privileged` |
| `violates PodSecurity`, no arranca ningún pod | Su namespace no está en el nivel **privileged**: etiquétalo, o define `builder.buildkitHost` |
| Una llamada rechazada con 401 | Su `RTE_NAME` o `RTE_TOKEN` no son el nombre del builder y el token de su credencial, o el token de unión está agotado, caducado o revocado |
| Una llamada rechazada con 409 | Un runner, no un builder, tiene su nombre: define otro `RTE_NAME` |
| `waiting for an admin to approve it` | Apruébalo en **Configuración > Conexiones > Builders** |
| **Compilar** dice `No builder is online` | Arranca un builder, apruébalo y actívalo en **Configuración > Conexiones > Builders** |
| `cannot build linux/arm64`, o `linux/amd64` | El host no tiene QEMU para la otra arquitectura: consulta [amd64 y arm64](architectures.html) |
| Una compilación espera con `Waiting for a free slot` | El builder ejecuta todas las compilaciones que puede: sube **Máximo de compilaciones simultáneas** en su pestaña **Configuración**, o añade un builder |
| Una subida dice `unauthorized` | El usuario, la contraseña o el token de la credencial del registro: **Probar conexión** en el registro los comprueba |
| Una subida dice `x509: certificate signed by unknown authority` | El registro tiene un certificado autofirmado: desactiva su **Comprobación TLS** |
| `server gave HTTP response to HTTPS client` | El registro responde en http plano: a un registro solo se llega por https |
| **Compilar** dice `The registry '<name>' is disabled` | El registro está desactivado: actívalo en **Conexiones > Registros** |
| `the signing key does not open with its password` | La contraseña de la credencial de la clave de firma no es la de la clave; la imagen se sube sin firmar |
