---
layout: default
title: "Camps d'un rol"
parent: "Rols"
nav_order: 3
translated_from: 82c0140d333e5426a2644fe15d6fb04abe87c11a
---

# Camps d'un rol
{: .no_toc }

Tot el que pot contenir un rol
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors que escriuen els rols a mà, o que volen saber què pot limitar un rol.

---

## Els camps

Cada entrada de `controller_roles:` té aquests camps; un rol nomena almenys un grup o un usuari, tret del rol `default`.

| Camp | Què conté |
|---|---|
| `name` | El nom del rol, únic entre els rols; un formulari l'inclou als seus `roles` |
| `description` | Per a què serveix el rol, es mostra a la llista de rols |
| `groups` | Els grups els membres dels quals reben el rol, cadascun amb el seu prefix: `local/operators`, `ldap/Domain Admins` |
| `users` | Els usuaris que reben el rol, cadascun amb el seu prefix: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | Què poden fer els usuaris del rol, vegeu [Opcions de rol](../role-options.html) |
| `credentials` | Les credencials que poden fer servir els usuaris del rol, com a expressions regulars que coincideixen amb el nom sencer (des de la 7.0.0) |
| `secretStores` | Els magatzems de secrets que els usuaris del rol poden llegir directament, pel nom (des de la 7.0.0) |
| `runners` | Els runners on es poden executar les tasques del rol, pel nom (des de la 7.0.0) |

El rol `default` només accepta `name`, `description` i `options`, sense l'opció `admin`: s'hi rebutja un grup, un usuari o un límit.

---

## Límits sobre credencials, magatzems de secrets i runners

Un usuari que no té cap rol que inclogui `credentials` pot fer servir totes les credencials. Quan un dels seus rols les inclou, pot fer servir el que permet qualsevol dels rols que les inclouen, i el rol `admin` no està mai limitat; `__self__` és la base de dades pròpia d'AnsibleForms. Un llançament que necessita una credencial que els rols no permeten es rebutja abans de crear la tasca. Quan els rols inclouen `credentials` però cap `secretStores`, un secret llegit en línia també ha de coincidir amb `credentials`, amb la referència sencera, com ara `vault:secret/myapp/.*`. `secretStores` i `runners` es combinen entre rols de la mateixa manera: `runners` limita el `runner` del formulari, o el runner predeterminat quan no n'indica cap.
