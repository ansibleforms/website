---
layout: default
title: "Modifier dans le concepteur"
nav_order: 3
translated_from: 47a04052e34fec221e7af197577fd25a8121feb3
---

# Modifier dans le concepteur
{: .no_toc }

Dessiner un workflow, et l'essayer sans rien exécuter
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La section Workflows

**Concepteur > Workflows** liste les fichiers de workflow dans un explorateur de fichiers, avec les onglets YAML, Visuel et Aperçu de chaque section du [concepteur](../designer/).

- **Nouveau workflow** dans la barre d'outils crée un fichier de workflow, avec un workflow vide comme point de départ.
- **YAML** montre le fichier tel qu'il est écrit. Les commentaires et l'ordre des clés sont aussi conservés par les autres onglets.
- **Visuel** dessine chaque workflow du fichier sous forme de graphe, avec son nom et sa description en dessous. Un fichier contenant deux workflows les affiche tous les deux, l'un sous l'autre, chacun avec **Retirer le workflow**.
- **Aperçu** est une exécution à blanc du workflow : voir [L'essayer](#trying-it-out).

Les problèmes sont listés au-dessus du graphe, chacun avec un lien qui ouvre le YAML à sa ligne : un lien vers un nœud qui n'existe pas, une boucle, un playbook, un inventaire, un identifiant, un runner ou un dépôt que le concepteur ne connaît pas.

---

## Le graphe

Le graphe se lit de gauche à droite, de **START** jusqu'aux derniers nœuds. Chaque nœud affiche son identifiant et, en dessous, ce qu'il exécute ; les liens sont colorés selon ce qui les déclenche, comme l'indique la légende dans le graphe : en cas de succès, en cas d'échec, toujours et, depuis la 7.12.0, sous condition. Survoler un lien conditionnel affiche sa condition.

- **Cliquez sur START** pour ajouter un premier nœud : un nœud sans parent, qui s'exécute dès que le workflow démarre.
- **Cliquez sur un nœud** pour le modifier.
- **Cliquez sur un lien** pour changer ce qui le déclenche, avec la condition d'un lien conditionnel, ou pour le retirer.

---

## Ajouter un nœud

Un nouveau nœud s'ajoute avec un assistant. Cliquez sur START pour le premier, ou sur un nœud et, dans son onglet **Exécute ensuite**, sur un bouton sous **Lier à un nouveau nœud :** : **En cas de succès**, **En cas d'échec**, **Toujours** ou **Sous condition**.

1. **Ce qu'il exécute** : l'identifiant du nœud, **Exécute** (le genre de nœud et, pour un nœud playbook, où il s'exécute) et ce qu'il exécute : un playbook, un modèle ou un job, un workflow, une approbation, ou un dépôt. Une approbation a son **Délai (secondes)**, ses **Approbations requises** et **À l'expiration** ; les autres ont la condition (**S'exécute si**) et **Valeurs de** (voir [Les clés propres à AnsibleForms](file.html#ansibleforms-own-keys) et [Où un nœud s'exécute](#where-a-node-runs)).
2. **Comment il s'exécute**, pour un nœud qui exécute un playbook, un modèle ou un job : les réglages d'exécution (voir [le fichier de workflow](file.html#run-settings)). Ce sont, pour un nœud playbook, le **Dépôt** depuis lequel son playbook s'exécute (avec plusieurs dépôts de playbooks ; **Dépôt de ce workflow (name)** est celui où se trouve le fichier du workflow), l'inventaire, les identifiants, la limite, les tags, la verbosité, les modes check et diff.
3. **Où il va** : le nœud après lequel il s'exécute, dans quel cas, avec la condition d'un lien **Sous condition**, et **Tous les parents doivent converger**.

**Créer** ajoute le nœud au YAML.

---

## Où un nœud s'exécute

**Exécute** indique ce qu'un nœud exécute et où, dans une seule liste : **Playbook sur un runner AnsibleForms**, **Modèle sur AWX**, **Modèle sur Semaphore**, **Job sur Rundeck**, **Job sur Jenkins**, puis **Workflow**, **Approbation** et **Pull de dépôt**.

| Exécute | Le champ en dessous | Runner |
|---|---|---|
| **Playbook sur un runner AnsibleForms** | **Playbook** : un playbook du concepteur | **Le runner par défaut**, ou un runner AnsibleForms par son nom |
| **Modèle sur AWX** (AAP et Ascender compris) | **Modèle** : le nom du modèle, saisi | les runners AWX, chacun avec sa variante |
| **Modèle sur Semaphore** | **Modèle** : le nom du modèle, saisi | les runners Semaphore |
| **Job sur Rundeck** | **Job** : le nom du job, saisi | les runners Rundeck |
| **Job sur Jenkins** | **Job** : le nom du job, saisi | les runners Jenkins |

- **Playbook sur un runner AnsibleForms** est toujours proposé ; les autres uniquement quand l'instance a un [runner](../runners.html) de ce type.
- **Runner** ne liste que les runners de ce type, celui par défaut étant marqué et présélectionné (ou le premier par nom).
- Choisir un autre emplacement efface ce que le nœud exécute, pour qu'il soit choisi de nouveau.
- Un nœud dont le concepteur ne connaît pas le runner affiche **Modèle ou job sur** ce runner.

Le fichier de workflow ne change pas : un tel nœud est un nœud `job_template` avec un `runner:` (voir [Les clés propres à AnsibleForms](file.html#ansibleforms-own-keys)).

---

## Modifier un nœud

Cliquer sur un nœud ouvre sa boîte de dialogue, en quatre onglets, trois pour un nœud qui n'exécute ni playbook, ni modèle, ni job :

| Onglet | Ce qu'il contient |
|---|---|
| **Ce qu'il exécute** | L'identifiant, **Exécute**, ce qu'il exécute, le runner d'un playbook, d'un modèle ou d'un job, **S'exécute si** et **Valeurs de** ; pour une approbation, son délai et ses approbations requises |
| **Comment il s'exécute** | Les réglages d'exécution, avec le **Dépôt** d'un nœud playbook ; les identifiants sont choisis dans une liste, chacun ajouté dès qu'il est choisi |
| **S'exécute après** | Les liens qui mènent au nœud, et **Tous les parents doivent converger** |
| **Exécute ensuite** | Les liens qui en partent, avec **Lier à un nœud existant :** et **Lier à un nouveau nœud :** |

**Voir en YAML** ouvre le YAML sur le nœud, et **Retirer le nœud** le retire avec ses liens. Chaque modification est écrite immédiatement dans le YAML ; **Enregistrer** enregistre le fichier.

---

## L'essayer

L'onglet **Aperçu** déroule le workflow sans rien lancer, selon les règles d'AWX. Chaque nœud démarre comme un succès. Cliquez sur un nœud pour le faire échouer, et cliquez de nouveau pour le faire réussir ; le graphe montre alors quels nœuds s'exécuteraient, lesquels ne s'exécuteraient pas, et si le workflow échouerait. Un lien conditionnel commence comme ne correspondant pas ; cliquez dessus pour le passer à **correspond** et inversement. **Réinitialiser** fait de nouveau réussir chaque nœud.
