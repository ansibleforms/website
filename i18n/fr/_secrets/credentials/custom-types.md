---
layout: default
title: "Types d'identifiants personnalisés"
parent: "Identifiants"
nav_order: 4
translated_from: 103e21d81b6595f590e30e2c829ebd407d2ccf65
---

# Types d'identifiants personnalisés
{: .no_toc }

Définir ce que vos propres identifiants demandent, et ce qu'un job en reçoit
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs et les concepteurs de formulaires : depuis la 7.15.0, créez un type d'identifiants pour un service que les [types intégrés](types.html) ne couvrent pas.

---

{% raw %}
## Fonctionnement

Un type d'identifiants dit quels champs ses identifiants demandent, et comment un job reçoit leurs valeurs. Les types se créent dans le designer et sont gardés dans git, au format qu'AWX utilise pour ses propres types personnalisés.

1. Cochez **Types d'identifiants** dans l'onglet **Utilisation** d'un [dépôt](../repositories/config-as-code.html#the-usage-types). Plusieurs dépôts peuvent l'avoir.
2. Ouvrez **Designer &gt; Types d'identifiants**, choisissez **Nouveau type d'identifiants**, ajoutez ses champs et ce qu'un job reçoit, puis enregistrez et poussez. L'aperçu montre les deux.
3. Sur la [page des identifiants](list.html), la boîte de dialogue d'ajout liste maintenant le type par son nom. Remplissez ses champs.
4. Nommez l'identifiant dans les `credentials` d'un formulaire, comme tout autre :

```yaml
- name: Open a ticket
  type: ansible
  playbook: ticket.yml
  credentials:
    snow: my-servicenow
```

---

## Définir un type

Le designer écrit ceci pour vous, et l'import YAML accepte un type exporté d'AWX. Le fichier peut avoir n'importe quel nom, dans n'importe quel dossier du dépôt :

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

| Clé | Signification |
|---|---|
| `name`, `description` | Le nom que montre la boîte de dialogue d'ajout, et une description facultative |
| `inputs.fields` | Ce qu'un identifiant demande. `type` vaut `string` (par défaut) ou `boolean` ; `secret`, `multiline`, `choices`, `default` et `help_text` sont facultatifs |
| `inputs.required` | Les champs qui ne peuvent pas rester vides |
| `injectors` | Ce qu'un job reçoit en plus des valeurs, voir [Ce qu'un job reçoit](#what-a-job-gets) |

---

## Ce qu'un job reçoit

Le playbook reçoit toujours les valeurs sous le nom que le formulaire donne à l'identifiant : `{{ snow.host }}` dans l'exemple. Le type peut ajouter trois autres choses :

| Partie | Ce qu'elle donne | Runners |
|---|---|---|
| `extra_vars` | Des variables du playbook | Tous |
| `env` | Des variables de l'environnement du playbook | AnsibleForms seulement |
| `file` | Des fichiers, propres au job et supprimés à sa fin | AnsibleForms seulement |

Dans leurs textes, `{{ host }}` est la valeur d'un champ, et `{{ tower.filename }}` le chemin du fichier, ou `{{ tower.filename.ca }}` pour celui de `template.ca`. Un fichier peut nommer le chemin d'un autre. Sur un runner AWX, Semaphore, Rundeck ou Jenkins, le job s'exécute sans les variables d'environnement ni les fichiers, et sa sortie le dit.

---

## Bon à savoir

Ces règles évitent qu'un job s'exécute avec le mauvais identifiant :

- **Secrets** : les champs secrets sont stockés chiffrés, jamais affichés de nouveau, et masqués dans la sortie du job, quel que soit leur nom.
- **Un type utilisé** ne peut être ni renommé ni supprimé, et son dépôt ni supprimé ni désactivé.
- **Un job s'arrête** en disant pourquoi quand le type n'existe plus, qu'un champ obligatoire n'a pas de valeur, ou que deux de ses identifiants donnent des valeurs différentes à la même variable.
- **Variables refusées** : un type ne peut pas définir celles qui changent l'exécution du playbook ou de l'app, comme `PATH`, `LD_*`, `PYTHON*`, `ANSIBLE_*` ou celles de l'app.
- **Types d'AWX** : les filtres et `{% if %}` ne sont pas pris en charge ; un type qui en contient est refusé avec un message.
- **Coffres de secrets** : un identifiant personnalisé garde ses propres valeurs, il ne les lit pas dans un [coffre de secrets](../secret-stores/).
- **Un runner plus ancien**, avant la 7.15.0, refuse seulement les jobs qui ont besoin de variables d'environnement ou de fichiers.
- **Un runner perdu** : quand vous reprenez un playbook dont le runner a été perdu, ses fichiers sont recréés à de nouveaux chemins. Utilisez chaque fois la variable du type, pas une copie du chemin gardée avec `set_fact`.
{% endraw %}
