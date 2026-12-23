---
layout: default
title: "Concepts"
nav_order: 3
translated_from: 47a680671c91cc1711e72bcf90416e2d6573f5e9
---

# Concepts
{: .no_toc }

Les termes utilisés dans cette documentation, chacun avec un lien vers sa page
{: .fs-6 .fw-300 }

---

## Glossaire

Les termes par ordre alphabétique :

| Terme | Signification |
|---|---|
| **[Runner AnsibleForms](rte/runner/)** | Le runner qui exécute les playbooks et les workflows, de type **AnsibleForms** dans l'application ; il exécute chaque job dans un conteneur ou un pod à part |
| **[Point d'approbation](forms/approval.html)** | Une pause dans un job jusqu'à ce qu'assez de ses approbateurs l'approuvent, ou que l'un d'eux le rejette |
| **[Builder](rte/builder.html)** | Un service qui construit les environnements d'exécution définis dans le concepteur et pousse leurs images vers un registre ; il n'exécute aucun job |
| **[Catégorie](repositories/categories.html)** | Un groupe dans l'arborescence des formulaires affichée sur la page Formulaires, conservé sous `controller_categories:` |
| **[Seed de configuration](seed/)** | Un fichier YAML (`CONFIG_SEED_PATH`) qui déclare les objets d'administration, comme les runners et les identifiants |
| **[Configuration dans git](repositories/config-as-code.html)** | La configuration en tant que code : les paramètres, les accès et les connexions conservés dans un dépôt git, lus et écrits dans les deux sens |
| **[Constante](repositories/constants.html)** | Une valeur que tout formulaire peut nommer dans un espace réservé, `$(NAME)`, conservée sous `controller_constants:` |
| **[Contrôleur](how-it-works.html#architecture)** | Le serveur AnsibleForms : l'interface web, l'API et la base de données derrière elles ; il confie chaque job à un runner et n'exécute lui-même aucun playbook |
| **[Identifiant](credentials.html)** | Un accès enregistré, chiffré avec `ENCRYPTION_SECRET` : un utilisateur et un mot de passe (plus hôte, port, base de données), ou depuis la 7.3.0 l'adresse et les secrets d'un service, comme un annuaire LDAP, un fournisseur SSO, un runner ou un HashiCorp Vault |
| **[Concepteur](designer/)** | L'éditeur dans le navigateur pour les catégories, les constantes, les formulaires, les playbooks, les inventaires, les fichiers de variables, les workflows et les environnements d'exécution, qu'une seule personne utilise à la fois |
| **[Environnement d'exécution](runtime-environments.html)** | EE en abrégé : l'image dans laquelle s'exécute un job, avec python, ansible-core et les collections (`ansibleforms-rte-full` ou une des vôtres) |
| **[Expression](expressions/)** | Du JavaScript qui calcule la valeur d'un champ, dans le navigateur (`runLocal: true`) ou sur le serveur |
| **[Extravars](formfields/)** | Les variables envoyées au playbook ou au modèle, construites à partir des valeurs des champs |
| **[Formulaire](forms/)** | Une définition YAML qui recueille des saisies et exécute un playbook, un modèle ou un workflow |
| **[Champ de formulaire](formfields/)** | Une saisie d'un formulaire, comme `text`, `enum` ou `checkbox` ; sa valeur devient une extravar |
| **[Job](jobs/)** | Une exécution d'un formulaire, avec son statut, ses extravars et sa sortie, conservée dans l'historique des jobs |
| **[Jeton d'adhésion](runners/list.html#join-tokens)** | Un jeton (`afj_...`) qui approuve aussitôt un nouveau runner ou builder, sans attendre un admin |
| **[Validation au lancement](launch-validation/)** | La vérification d'un lancement, de ses règles et de ses extravars par le serveur lui-même, quel que soit son expéditeur |
| **[Runner Node](rte/run.html)** | Le premier runner d'AnsibleForms, le serveur démarré avec `AF_ROLE=rte`, qui exécute chaque playbook dans son propre conteneur ; obsolète, supprimé dans la 8.0 |
| **[Canal de notification](notification-channels.html)** | Un serveur de messagerie, un canal Slack ou Teams, un chat Telegram ou un webhook vers lequel partent les notifications et les demandes d'approbation |
| **[Dossier persistant](customization/paths.html)** | Le dossier qui contient les fichiers qu'AnsibleForms doit conserver entre les redémarrages et les mises à niveau |
| **[Espace réservé](expressions/placeholders.html)** | Une référence écrite `$(name)`, remplacée par la valeur d'un autre champ, d'une constante ou de l'utilisateur actuel |
| **[Registre](registries.html)** | Le registre de conteneurs où sont poussées et d'où sont tirées les images des environnements d'exécution |
| **[Dépôt](repositories/)** | Un dépôt git distant qu'AnsibleForms clone et tient à jour, pour les formulaires, les playbooks ou les paramètres que nomment ses types d'usage |
| **[Rôle](repositories/roles.html)** | Un ensemble d'utilisateurs et de groupes ; un formulaire liste les rôles qui peuvent le voir et l'exécuter, `default` pour tout le monde |
| **[Option de rôle](repositories/role-options.html)** | Un interrupteur d'un rôle qui autorise une fonctionnalité à ses membres, comme `showDesigner` ou `allowJobRelaunch` |
| **[Runner](runners.html)** | L'endroit où un job s'exécute, ajouté sous **Connexions > Runners** : un runner AnsibleForms pour les playbooks, ou AWX, AAP, Ascender, Semaphore, Rundeck ou Jenkins pour les modèles et les jobs. Un formulaire en choisit un avec `runner:`, ou s'exécute sur le runner par défaut de son type |
| **[Planification](jobs/schedules.html)** | Un formulaire prévu pour s'exécuter plus tard, une fois à un moment choisi ou de façon répétée |
| **[Coffre de secrets](secret-stores/)** | Une connexion à HashiCorp Vault ou CyberArk qui fournit l'utilisateur et le mot de passe d'un identifiant |
| **[Sous-formulaire](forms/subform.html)** | Un ensemble réutilisable de champs qui décrit les lignes d'un champ `list` ou l'objet d'un champ `yaml` |
| **[Worker](production/scaling.html#roles)** | Le travail d'arrière-plan du contrôleur, comme les planifications, les sauvegardes et les synchronisations de dépôts ; un processus à part quand il y a plusieurs nœuds du contrôleur |
| **[Workflow](workflows/)** | Un graphe de playbooks, d'approbations et d'autres workflows liés en cas de succès, en cas d'échec ou toujours, dans la syntaxe d'AWX |
{: .terms }
