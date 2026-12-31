---
layout: default
title: "Tipos de credencial personalizados"
parent: "Credenciales"
nav_order: 4
translated_from: 829d0978737613bec8d6dd625ffaaa1d61ab4214
---

{% raw %}
# Tipos de credencial personalizados
{: .no_toc }

Definir qué piden tus propias credenciales y qué recibe un job de ellas
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores y diseñadores de formularios: desde la 7.15.0, crea un tipo de credencial para un servicio que los [tipos integrados](types.html) no cubren.

---

## Cómo funciona

Un tipo de credencial dice qué campos piden sus credenciales y cómo recibe un job sus valores. Los tipos se crean en el diseñador y se guardan en git, en el formato que AWX usa para sus propios tipos personalizados.

1. Marca **Tipos de credencial** en la pestaña **Uso** de un [repositorio](../repositories/config-as-code.html#the-usage-types). Pueden tenerlo varios repositorios.
2. Abre **Diseñador &gt; Tipos de credencial**, elige **Nuevo tipo de credencial**, añade sus campos y lo que recibe un job, y después guarda y haz push. La vista previa muestra ambas cosas.
3. En la [página de credenciales](list.html), el diálogo de añadir ya lista el tipo por su nombre. Rellena sus campos.
4. Nombra la credencial en las `credentials` de un formulario, como cualquier otra:

```yaml
- name: Open a ticket
  type: ansible
  playbook: ticket.yml
  credentials:
    snow: my-servicenow
```

---

## Definir un tipo

El diseñador escribe esto por ti, y la importación de YAML acepta un tipo exportado de AWX. El archivo puede tener cualquier nombre, en cualquier carpeta del repositorio:

```yaml
controller_credential_types:
  - name: ServiceNow
    description: The ServiceNow API
    inputs:
      fields:
        - { id: host, label: Instance }
        - { id: token, label: API token, secret: true }
        - { id: ca, label: CA certificate, multiline: true }
      required: [host, token]
    injectors:
      extra_vars:
        snow_url: "https://{{ host }}/api"
      env:
        SN_TOKEN: "{{ token }}"
        SN_CA_FILE: "{{ tower.filename.ca }}"
      file:
        template.ca: "{{ ca }}"
```

| Clave | Significado |
|---|---|
| `name`, `description` | El nombre que muestra el diálogo de añadir, y una descripción opcional |
| `inputs.fields` | Lo que pide una credencial. `type` es `string` (por defecto) o `boolean`; `secret`, `multiline`, `choices`, `default` y `help_text` son opcionales |
| `inputs.required` | Los campos que no pueden quedar vacíos |
| `injectors` | Lo que recibe un job además de los valores, consulta [Qué recibe un job](#what-a-job-gets) |

---

## Qué recibe un job

El playbook siempre recibe los valores bajo el nombre que el formulario da a la credencial: `{{ snow.host }}` en el ejemplo. El tipo puede añadir tres cosas más:

| Parte | Qué da | Runners |
|---|---|---|
| `extra_vars` | Variables del playbook | Todos |
| `env` | Variables del entorno del playbook | Solo AnsibleForms |
| `file` | Archivos, privados del job y eliminados cuando termina | Solo AnsibleForms |

En sus textos, `{{ host }}` es el valor de un campo, y `{{ tower.filename }}` la ruta del archivo, o `{{ tower.filename.ca }}` para la de `template.ca`. Un archivo puede nombrar la ruta de otro. En un runner de AWX, Semaphore, Rundeck o Jenkins, el job se ejecuta sin las variables de entorno ni los archivos, y su salida lo dice.

---

## Conviene saber

Estas reglas evitan que un job se ejecute con el inicio de sesión equivocado:

- **Secretos**: los campos secretos se guardan cifrados, no se vuelven a mostrar y se enmascaran en la salida del job, se llamen como se llamen.
- **Un tipo en uso** no se puede renombrar ni quitar, y su repositorio no se puede eliminar ni desactivar.
- **Un job se detiene** diciendo el motivo cuando el tipo ya no existe, un campo obligatorio no tiene valor o dos de sus credenciales dan valores distintos a la misma variable.
- **Variables rechazadas**: un tipo no puede definir las que cambian cómo se ejecuta el playbook o la app, como `PATH`, `LD_*`, `PYTHON*`, `ANSIBLE_*` o las de la app.
- **Tipos de AWX**: los filtros y `{% if %}` no se admiten; un tipo que los tiene se rechaza con un mensaje.
- **Almacenes de secretos**: una credencial personalizada guarda sus propios valores, no los lee de un [almacén de secretos](../secret-stores/).
- **Un runner anterior** a la 7.15.0 rechaza solo los jobs que necesitan variables de entorno o archivos.
- **Un runner perdido**: cuando reanudas un playbook cuyo runner se perdió, sus archivos se crean de nuevo en rutas nuevas. Usa siempre la variable del tipo, no una copia de la ruta guardada con `set_fact`.
{% endraw %}
