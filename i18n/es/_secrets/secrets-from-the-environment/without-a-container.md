---
layout: default
title: "Sin contenedor"
parent: "Secretos desde el entorno"
nav_order: 4
translated_from: b467281525878a3c52b54d2c8228a67c18346e6b
---

# Sin contenedor
{: .no_toc }

La instalación nativa, un servicio propio o un shell
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: un servidor que se ejecuta como proceso propio recibe sus variables de su servicio, o del shell que lo arranca.

---

## La instalación nativa

La [instalación nativa](../installation/native.html) ejecuta la aplicación como un servicio de systemd con los ajustes de `app.env`. Añade ahí las variables y reinicia el servicio:

```bash
sudo systemctl restart ansibleforms
```

---

## Un servicio propio

En una unidad que hayas escrito tú, guarda los secretos en un archivo que solo root pueda leer:

```ini
[Service]
EnvironmentFile=/etc/ansibleforms/secrets.env
```

---

## Desde un shell

Cuando arrancas el servidor [desde el código fuente](../installation/from-source.html), exporta antes la variable:

```bash
export LDAP_BIND_PASSWORD='<password>'
npm start
```
