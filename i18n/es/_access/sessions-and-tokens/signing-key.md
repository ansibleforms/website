---
layout: default
title: "La clave de firma"
parent: "Sesiones y tokens"
nav_order: 4
translated_from: b3697637875334d93040c8ca44a03ca398ba8cc2
---

# La clave de firma
{: .no_toc }

La clave que hay detrás de cada token, en un nodo o en varios
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: `ACCESS_TOKEN_SECRET` firma cada sesión y cada token de API, así que quien lo tenga puede crear los suyos.

---

## Definirla

Define [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) con un texto aleatorio largo antes de usar la instancia:

```bash
openssl rand -hex 32
```

Se define solo en el entorno: las páginas de configuración nunca la muestran ni la cambian, y las copias de seguridad la omiten. Guarda una copia en tu gestor de secretos, junto al [secreto de cifrado](../security/secrets.html).

---

## Cuando no está definida

AnsibleForms crea entonces una clave aleatoria en cada arranque, y registra un aviso `[SECURITY]`:

- Cada reinicio cierra la sesión de todos.
- Todos los tokens de API dejan de funcionar con el reinicio, incluidos los que no caducan nunca.
- Un nodo con `AF_ROLE=controller` se niega a arrancar.

---

## Varios nodos

Todos los nodos del controlador necesitan el mismo `ACCESS_TOKEN_SECRET`, para que un token dado por uno lo acepten los demás. La lista de tokens terminados está en la base de datos: un cierre de sesión o una revocación en un nodo cuenta en todos. Consulta [Escalado](../production/scaling.html).

---

## Cambiarla

1. Define el nuevo valor en todos los nodos de la aplicación.
2. Reinícialos.
3. Los usuarios vuelven a iniciar sesión, y los dueños de tokens de API crean otros nuevos.

No afecta a las contraseñas ni a las credenciales guardadas en la base de datos: esas las protege `ENCRYPTION_SECRET`.
