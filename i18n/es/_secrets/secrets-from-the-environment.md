---
layout: default
title: "Secretos desde el entorno"
nav_order: 3
has_children: true
has_toc: false
translated_from: 7cabf1f4c40242061cf8395bfe9d30b452ad600b
---

# Secretos desde el entorno
{: .no_toc }

Haz llegar una contraseña o un token a la semilla de configuración o a un repositorio git sin escribirlo allí
{: .fs-6 .fw-300 }

---

Para administradores que guardan la configuración de AnsibleForms en un archivo: cómo recibe su valor una `${VARIABLE}` escrita en él, en cada plataforma.

---

## Cómo funciona

La [semilla de configuración](seed/) y los archivos de un [repositorio git](repositories/config-as-code.html) nombran un secreto en lugar de contenerlo. El valor viene de una variable de entorno del servidor:

```yaml
controller_credentials:
  - name: ldap-bind
    credential_type: ldap
    user: cn=ansibleforms,ou=services,dc=example,dc=com
    password: ${LDAP_BIND_PASSWORD}
```

Así empieza el archivo de un repositorio; en la semilla de configuración, las mismas entradas van bajo `credentials:` y su `items:`, consulta [Ejemplo](seed/example.html).

Así que un secreto requiere dos pasos:

1. Escribe `${LDAP_BIND_PASSWORD}` en el archivo, en lugar de la contraseña.
2. Define `LDAP_BIND_PASSWORD` en el entorno del servidor, como muestran las páginas de abajo.

Las variables se definen donde se ejecuta la **aplicación**, en todos los nodos de la aplicación cuando hay varios. Un runner no las necesita.

---

## En esta sección

Empieza por la página de tu plataforma:

| Página | Qué cubre |
|---|---|
| [Variables en un archivo](secrets-from-the-environment/variables-in-files.html) | Cómo escribir una, y en qué se diferencian la semilla y un repositorio |
| [Kubernetes](secrets-from-the-environment/kubernetes.html) | Un `Secret`, External Secrets, Sealed Secrets, SOPS y el inyector de Vault |
| [Docker y Podman](secrets-from-the-environment/docker-and-podman.html) | Compose, `docker run`, secretos de Podman y de Swarm, o un script |
| [Sin contenedor](secrets-from-the-environment/without-a-container.html) | La instalación nativa, un servicio propio o un shell |
| [Cambiar un secreto](secrets-from-the-environment/changing-a-secret.html) | Un valor nuevo, en cada plataforma |
| [Resolución de problemas](secrets-from-the-environment/troubleshooting.html) | Los mensajes, y cómo comprobar que una variable ha llegado |

---

## Sin variables de entorno

Un [almacén de secretos](secret-stores/) evita las variables: AnsibleForms lee el secreto de HashiCorp Vault o CyberArk cuando lo necesita.

```yaml
controller_credentials:
  - name: production-db
    credential_type: database
    db_type: mysql
    host: db.example.com
    port: 3306
    secret_store: vault
    secret_ref: secret/forms/production-db
```

El archivo nombra entonces dónde está el secreto, y no una variable. Un secreto cambiado se usa sin reiniciar, una vez pasado el tiempo de caché del almacén (60 segundos si no se cambia). Solo el inicio de sesión del propio almacén sigue necesitando una variable, o se escribe en la aplicación.
