---
layout: default
title: "Copias de seguridad y una clave perdida"
parent: "Claves de cifrado"
nav_order: 3
translated_from: 4c5560ee1fa13372ed6f357101c4e3fcb592e37f
---

# Copias de seguridad y una clave perdida
{: .no_toc }

Restaurar en otro host, o empezar de nuevo sin la clave antigua
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: una copia de seguridad contiene los secretos guardados cifrados, y nunca la clave que necesitan.

---

## Qué necesita una copia de seguridad

Una copia de seguridad deja fuera a propósito `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` y `ACCESS_TOKEN_SECRET`: quien encuentre la copia no puede leer los secretos que contiene. Guarda con cada copia de seguridad, en otro lugar, la clave que se usaba cuando se hizo. Consulta [Copias de seguridad](../../production/backups.html).

---

## Restaurarla

Qué definir depende de la clave del servidor en el que restauras:

| El servidor tiene | Qué hacer |
|---|---|
| La clave con la que se hizo la copia de seguridad | Nada más: restáurala |
| Otra clave, como un host nuevo o una clave cambiada desde entonces | Restáurala, define `ENCRYPTION_SECRET_PREVIOUS` con la clave de la copia de seguridad y reinicia: los secretos restaurados se [vuelven a cifrar](changing.html) con la clave del servidor |

Hasta ese reinicio, todo lo que usa un secreto guardado falla al iniciar sesión.

---

## Cuando se pierde la clave

Nada puede recuperar los secretos guardados: ni AnsibleForms ni una copia de seguridad. Mira primero en los lugares donde puede haber una copia:

- El `Secret` del clúster. El que generó el chart de Helm sobrevive a `helm uninstall`.
- El archivo de entorno de la aplicación, y las copias de seguridad de ese host.
- Un contenedor que siga en ejecución, o uno detenido: `docker inspect <container>` muestra sus variables.

Sin la clave, el servidor se niega a arrancar, ya que no puede leer lo que está guardado. Para seguir sin los secretos antiguos:

1. Detén el servidor, y haz una copia de la base de datos.
2. Define un `ENCRYPTION_SECRET` nuevo, y esta vez guarda una copia de él.
3. Elimina de la base de datos la marca de la clave antigua:

   ```sql
   UPDATE AnsibleForms.settings SET encryption_check = NULL;
   ```

4. Arranca el servidor. Los secretos guardados siguen ahí, pero son ilegibles.
5. Introduce de nuevo cada secreto: las credenciales, las direcciones de los webhooks y la clave de API del asistente de chat cuando no es una credencial.

{: .warning }
> Hazlo solo cuando la clave se haya perdido de verdad. Si la encuentras más tarde, solo la copia de la base de datos del paso 1 se podrá leer aún con ella.

Los usuarios locales inician sesión como antes. Los secretos guardados en la [semilla de configuración](../../seed/) vuelven al arrancar, y los de un [repositorio](../../repositories/config-as-code.html) con su próximo pull.
