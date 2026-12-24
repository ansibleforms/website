---
layout: default
title: "Fichiers de formulaire"
nav_order: 1
has_children: true
has_toc: false
permalink: /forms/
translated_from: be11bc1ec463a1d1817d8771c0b65efb9b1a318b
---

# Fichiers de formulaire
{: .no_toc }

Définir les formulaires que remplissent vos utilisateurs
{: .fs-6 .fw-300 }

---

## Désactiver l'envoi tant qu'un champ est invalide

Par défaut, **Soumettre** peut toujours être cliqué, et un champ qui échoue à sa validation arrête alors le lancement. À partir de la 7.13.0, `disableSubmitWhenInvalid: true` affiche **Soumettre** désactivé tant qu'un champ visible échoue, et son infobulle nomme les champs (`Invalide ou manquant : Reason`).

```yaml
- name: Node maintenance
  type: ansible
  playbook: maintenance.yaml
  disableSubmitWhenInvalid: true
  fields:
    - name: reason
      type: text
      label: Reason
      required: true
```

- Le menu à côté de **Soumettre** (planifier, exécuter plus tard, enregistrer) est désactivé avec lui.
- Pendant qu'une expression ou une requête est évaluée, le bouton reste tel qu'il était.
- Dans un [assistant](wizard.html), le **Soumettre** de la dernière étape regarde chaque étape affichée et non ignorée.
- Dans le concepteur, c'est l'interrupteur **Désactiver l'envoi si invalide**, parmi les options du formulaire dans l'onglet **Visuel**.

La [référence](ansible.html#ansible_disableSubmitWhenInvalid) de la propriété contient un exemple qui bloque une exécution pendant qu'un processus en conflit est en cours.

---

Pour les auteurs de formulaires : comment les formulaires s'écrivent en YAML, d'où ils sont chargés, et les propriétés de chaque type de formulaire.

Les formulaires sont au cœur d'AnsibleForms. Chaque formulaire est une interface web qui recueille les saisies de l'utilisateur et, avec ces données, exécute un playbook Ansible, un template AWX, AAP ou Ascender, un template Semaphore, un job Rundeck ou Jenkins, ou un [workflow](../workflows/).

Les formulaires sont définis dans des fichiers YAML du dossier des formulaires. Chaque fichier YAML contient soit un seul formulaire, soit une liste de formulaires, et des sous-dossiers peuvent servir à les organiser.

**VIDÉO** : [Créer votre premier formulaire](https://www.youtube.com/watch?v=lIhYZ9Et5Ic)

---

## Comprendre la structure d'un formulaire

Chaque formulaire d'AnsibleForms est configuré avec un ensemble de propriétés. **[Propriétés communes](common.html)** liste les propriétés qui s'appliquent à tous les types de formulaire ; les pages propres à chaque type décrivent les propriétés supplémentaires.

---

## Comment les formulaires sont chargés

AnsibleForms charge les formulaires depuis les emplacements suivants :

1. **DEPUIS LES DÉPÔTS** : tous les dépôts dont l'interrupteur « Utiliser pour les formulaires ? » est activé (plusieurs dépôts sont pris en charge)
   - Les formulaires de tous les dépôts activés sont fusionnés automatiquement.
   - Dans chaque dépôt, on cherche d'abord un sous-dossier `forms/`.
   - S'il n'existe pas de sous-dossier `forms/`, la racine du dépôt est utilisée.
   - Les formulaires créés dans le concepteur et pas encore poussés sont conservés dans un dossier de préparation ([`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH)) et chargés avec eux.

2. **DEPUIS LE DOSSIER LOCAL** : le dossier local `forms/` ([`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH)), quand aucun dépôt n'a « Utiliser pour les formulaires ? » activé

{: .warning }
> **Remarque :** quand « Utiliser pour les formulaires ? » est activé sur plusieurs dépôts, tous leurs formulaires sont fusionnés. Les noms de formulaire doivent être uniques entre les dépôts pour éviter les conflits.

---

## Des formulaires pour certaines versions

Un formulaire peut indiquer pour quelles versions d'AnsibleForms il est fait, avec `appVersion`, une plage de versions écrite comme dans npm. Une version hors de la plage ne charge pas le formulaire : pas de tuile, pas de lancement, ni relance ni planification. Sans elle, un formulaire est pour toutes les versions. *(ajouté en 7.9.0)*

| `appVersion` | pour |
|---|---|
| `>=7.9` | 7.9 et suivantes |
| `<8` | les versions avant 8.0 (un formulaire qu'on retire) |
| `7.9.x` | toute 7.9 |
| `7.9.2` | exactement 7.9.2 |
| `>=7.5 <7.9` | à partir de 7.5, avant 7.9 |
| `7.8.x \|\| >=7.10` | l'une ou l'autre |

Une release candidate compte comme sa version : `7.9.0-rc.12` est `7.9.0`.

### Le même formulaire, deux fois

Un nom de formulaire peut être défini plusieurs fois si chaque copie vise d'autres versions, ainsi un même ensemble de formulaires sert plusieurs versions d'AnsibleForms. La copie pour la version en cours est chargée, les autres non. Une copie avec `appVersion` l'emporte sur une copie sans. Les copies dont les plages partagent une version sont des doublons, comme avant : la première lue est utilisée.

```yaml
# d'abord : les versions avant 7.9 chargent cette copie et ignorent l'autre
- name: Create VM
  type: ansible
  roles: [default]
  playbook: create_vm.yaml
  fields: []
# 7.9 et suivantes : cette copie
- name: Create VM
  type: ansible
  appVersion: ">=7.9"
  roles: [default]
  playbook: create_vm.yaml
  fields: []
```

Les versions avant 7.9 ne connaissent pas `appVersion` et refusent un formulaire qui l'a. Pour elles, gardez une copie **sans** `appVersion` et placez-la **en premier**, dans un fichier antérieur ou plus haut dans le même fichier : elles la chargent et ignorent l'autre copie comme doublon.

Le Designer affiche chaque copie, sa plage à côté de son nom. Une copie qui n'est pas pour la version en cours n'est pas validée par celle-ci, qui ne peut savoir ce qu'une autre version accepte : vous pouvez la modifier et l'enregistrer, avec un avertissement que rien ne la vérifie.

---

## Où un formulaire s'exécute

Le type d'un formulaire décide du genre de [runner](../runners.html) sur lequel son job s'exécute : un runner AnsibleForms pour `ansible`, un runner AWX pour `awx`, `aap` et `ascender`, et un runner de son propre type pour `semaphore`, `rundeck` et `jenkins`.

- `runner: <name>` sur le formulaire choisit un runner de ce type par son nom ; sans cela, le job s'exécute sur le runner par défaut du type.
- Un runner désactivé dans **Connexions > Runners** fait échouer le job, que le formulaire le nomme ou qu'il soit celui par défaut. Le job ne se rabat jamais sur un autre runner.
- Lorsque l'un des [rôles](../repositories/roles/fields.html) de l'utilisateur liste `runners`, le job ne peut s'exécuter que sur un runner listé par un tel rôle, sinon il est refusé. Les rôles sans cette liste ne le limitent pas, et un administrateur n'est jamais limité.

---

## Dans cette section

Les pages suivantes décrivent en détail les propriétés des formulaires :

| Page | Contenu |
|---|---|
| [Types de formulaire](../form-types.html) | Les propriétés de chaque type de formulaire, des playbooks Ansible aux workflows |
| [Propriétés communes](common.html) | Les propriétés qui s'appliquent à tous les types de formulaire (`name`, `description`, `appVersion`, `help`, `type`, `fields`) |
| [Catégories](../repositories/categories.html) | Regrouper les formulaires de la page Formulaires |
| [Constantes](../repositories/constants.html) | Des valeurs que tous les formulaires peuvent réutiliser |
| [Assistant](wizard.html) | Répartir la saisie d'un formulaire sur plusieurs pages (fonctionne avec tout type de formulaire exécutable) |
| [Sous-formulaire](subform.html) | Les sous-formulaires n'utilisent que les propriétés communes |
| [Points d'approbation](approval.html) | Mettre un job en pause jusqu'à son approbation (`approval`) |
| [Notifications](../notifications/jobs.html) | Envoyer des e-mails et des messages sur des canaux selon le statut ou les événements d'un job (`notifications`), dans la section Notifications |
| [Actions sur statut de job](job-status-action.html) | Agir sur le formulaire quand un job change de statut (`onSubmit`, `onSuccess`, ...) |
