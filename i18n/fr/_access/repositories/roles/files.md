---
layout: default
title: "Où sont conservés les rôles"
parent: "Rôles"
nav_order: 6
translated_from: 0abccace306705b494d4c6b2f7c332dd6bd62731
---

# Où sont conservés les rôles
{: .no_toc }

Dans un dépôt git, ou dans un dossier local
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les admins qui conservent les rôles dans des fichiers : où ils se placent, et comment ils sont vérifiés.

---

## Les rôles dans un dépôt

Les rôles sont une liste sous `controller_roles:`, lue depuis le dépôt qui a le type d'usage **Rôles**, un dépôt au plus.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

Le type d'usage **Rôles** se trouve sous **Accès** dans l'étape **Utilisation** d'un dépôt (voir [Les types d'usage](../config-as-code.html#the-usage-types)). Tout fichier YAML du dépôt, de n'importe quel nom et dans n'importe quel dossier, qui donne `controller_roles:` au premier niveau contient des rôles : un seul fichier peut tous les contenir, ou ils peuvent être répartis sur plusieurs, servis dans l'ordre de leurs fichiers. Un rôle se trouve par son nom, il n'est donc donné qu'une fois, dans un seul fichier.

---

## Comment le fichier est vérifié

Chaque rôle est vérifié séparément : un rôle non valide est refusé seul, sa dernière version lue étant servie entre-temps, et les autres sont servis. Un rôle qui nomme un groupe ou un utilisateur local, un runner ou un coffre de secrets absent est servi tel quel, et le nom est signalé sur la page du dépôt et dans sa sortie de pull, pour qu'une faute de frappe ne passe pas inaperçue. Les rôles `admin` et `default` existent toujours : celui qu'un pull ne donne plus garde sa dernière version, sinon `admin` contient `local/admins` et `default` rien de plus que les valeurs par défaut de l'application.

---

## Sans dépôt

Sans dépôt pour eux, les rôles sont des fichiers du dossier local [`ROLES_PATH`](../../customization/paths.html#env_ROLES_PATH) depuis la 7.11.0, au même format et vérifiés de la même façon, modifiés sur la page **Rôles**. Depuis la 7.12.0, une nouvelle installation y démarre avec un `roles.yaml` qui contient les rôles `admin` et `default`. Les rôles de `config.yaml`, obsolète, sont déplacés dans le `roles.yaml` de ce dossier au démarrage (voir [Où sont conservés les rôles, les catégories et les constantes](../../customization/configuration.html#where-the-roles-categories-and-constants-are-kept)). Activer **Rôles** pour un dépôt les y écrit, en attendant son **Push** (voir [Activer ou désactiver un usage](../config-as-code.html#turning-a-usage-on-or-off)).
