---
layout: default
title: "Paramètres d'un runner"
parent: "Connecter un runner"
nav_order: 3
translated_from: 637e32d020f4fb10bb86eb864a669066e31d2ddb
---

# Paramètres d'un runner
{: .no_toc }

Ses onglets, les paramètres d'un runner AnsibleForms, Tester la connexion
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Onglets

La page d'un runner affiche ses champs dans des onglets, plus ce qui s'exécute sur lui :

| Onglet | Ce qu'il contient |
|---|---|
| Détails | Le nom, la description, le **Type** et la **Version**, puis les interrupteurs **Par défaut** et **Activé**. Pour un runner AnsibleForms aussi son **Mode**, le `RTE_MODE` avec lequel il tourne (voir [Modes](../rte/modes.html)), et en mode socket sa **Connexion** |
| Paramètres | Pour un runner AnsibleForms seulement : son **Image par défaut**, son **Image** et ses paramètres (voir [L'onglet Paramètres](#the-settings-tab)) |
| Identifiants | L'**Identifiant** avec lequel il se connecte, un identifiant de Connexions > Identifiants du type du runner, qui contient son jeton ou son accès et l'adresse de son serveur. Celui d'un runner AnsibleForms contient son `RTE_TOKEN`, et son adresse sauf s'il est sortant. **Projet** pour Semaphore, Rundeck et Jenkins |
| Formulaires | Les formulaires qui s'exécutent sur lui, et comment : **Le nomme** ou **Comme runner par défaut**. Une ligne ouvre le formulaire |
| Jobs | Les 100 derniers jobs exécutés sur lui, avec leur statut, leur début, leur fin et leur durée. Une ligne ouvre le job |

Chaque onglet a sa propre adresse, comme `/settings/runners/<id>/rte` pour Paramètres, si bien qu'un lien ou un favori l'ouvre. Un runner sans cet onglet s'ouvre sur Détails.

**Nom** est le nom avec lequel le runner se connecte, son `RTE_NAME`. Après l'avoir renommé ici, mettez le nouveau nom dans `RTE_NAME` là où tourne le runner et redémarrez-le, sinon un runner avec un `CONTROLLER_URL` demande à rejoindre l'instance comme un nouveau runner sous l'ancien nom. Modifiez aussi le `runner:` des formulaires qui le nomment. Depuis la 7.14.0, les jobs qu'il a exécutés suivent le nouveau nom ; jusqu'à la 7.13, ils gardent l'ancien.

**Type** et **Mode** sont en lecture seule : un runner garde son type, et son mode est celui avec lequel il a rejoint le contrôleur. **Version** est la version d'un runner AnsibleForms, un tiret jusqu'à ce qu'il se connecte ; pour un autre produit, celle qu'a lue son dernier test de connexion.

**Connexion** est un badge, **Connecté** ou **Non connecté**. Au survol, **Connecté** montre le nœud du contrôleur qui détient son socket, la version du runner, et combien de ses jobs tournent. **Non connecté** signifie qu'aucun nœud du contrôleur ne détient de socket vers lui : vérifiez que le runner tourne, son adresse ou `CONTROLLER_URL`, et son jeton.

Les deux interrupteurs de l'onglet Détails sont des champs comme les autres, écrits par **Enregistrer**. **Par défaut** fait du runner celui par défaut de son type ; il se désactive en faisant d'un autre runner celui par défaut. **Activé** active ou désactive le runner : désactivé, aucun job ne lui est envoyé, y compris comme runner par défaut de son type (voir [Par défaut et Activé](list.html#default-and-enabled)).

Un runner qui a demandé à rejoindre s'ouvre avec un encadré jaune, **Ce runner demande à rejoindre**, avec son empreinte et ce qu'il a dit de lui-même, et **Approuver** et **Refuser** (voir [Approuver un runner](list.html#approving-a-runner)). Un runner du [seed de configuration](../seed/) l'indique en haut de sa page, et est en lecture seule. Sans le rôle **admin**, la page de tout runner est en lecture seule.

---

## L'onglet Paramètres

L'onglet Paramètres gère un runner AnsibleForms depuis le contrôleur, sans modifier son environnement là où il tourne.

**Paramètres.** Un runner en mode sortant ou entrant a quatre paramètres, chacun vide par défaut :

| Paramètre | Équivalent de | Ce qu'il fait |
|---|---|---|
| Jobs simultanés max. | [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Combien de playbooks il exécute à la fois, `10` par défaut et `10000` au maximum ; `0` ne fixe aucune limite |
| Cache des fichiers | [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Quelle quantité des fichiers de job envoyés par le contrôleur il conserve, en Mo, `1024` par défaut et `1048576` au maximum ; `0` n'en garde aucun |
| Délai d'arrêt | [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Combien de temps un [runner Node](../rte/run.html) qui s'arrête attend ses playbooks en cours, `25` secondes par défaut et `86400` au maximum. Le runner AnsibleForms ne l'utilise pas : les conteneurs de ses jobs continuent pendant qu'il redémarre |
| Fichiers de job | [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | **Transfert** : le contrôleur envoie les fichiers d'un job avec le job. **Local** : il exécute depuis ses propres dossiers montés |

**Quelle valeur l'emporte.** Une valeur sur la page l'emporte sur la même variable définie sur le runner. Un champ laissé vide utilise la variable propre du runner, sinon la valeur par défaut. Sous chaque champ, la page indique laquelle : **Remplace RTE_MAX_JOBS défini sur le runner (3)**, ou **Vide : le runner utilise sa propre RTE_MAX_JOBS, 3** ; le texte indicatif montre la valeur que représente un champ vide.

**Comment ils atteignent le runner.** Les paramètres sont stockés avec le runner dans la base de données du contrôleur. Le contrôleur les envoie par le socket du runner quand il se connecte et chaque fois qu'ils sont enregistrés, et le runner les applique immédiatement : un cache plus petit est réduit, une nouvelle limite compte à partir du job suivant. Le runner ne les garde qu'en mémoire et n'écrit aucun fichier : après un redémarrage, il les reçoit à nouveau en se connectant, avant son premier job.

Un runner Node en mode base de données (obsolète) n'a pas de socket : il lit ces paramètres depuis ses propres variables, et l'onglet l'indique.

**Image par défaut.** Depuis la 7.9.0, un [runner](../rte/runner/) connecté, qui exécute chaque job dans un conteneur à part, a une **Image par défaut** sur cet onglet : l'image dans laquelle ses jobs s'exécutent quand leur formulaire n'en nomme aucune. Il propose `rte-full`, `rte-core` et les environnements d'exécution du concepteur dont la construction a réussi. Laissée sur **Sa propre image (RTE_IMAGE)**, les jobs s'exécutent dans le `RTE_IMAGE` du runner. Un formulaire nomme la sienne avec `executionEnvironment` (voir [Son environnement d'exécution](../forms/ansible.html#its-execution-environment)). Un runner Node exécute chaque job dans sa propre image : son onglet n'a pas ce champ.

**Image.** L'image choisie quand le runner a été ajouté dans l'interface, pour démarrer son conteneur à partir d'elle, avec un bouton pour la copier. C'est une note : ce qu'exécute le runner se change là où il tourne.

---

## Tester la connexion

Les boutons en haut à droite agissent sur le runner tel qu'il est enregistré. À côté d'**Enregistrer** se trouvent **Tester la connexion** et **Supprimer**, et dans l'onglet Identifiants **Ajouter un identifiant**, qui crée un identifiant du type du runner et le choisit. Un jeton ou un mot de passe n'est plus jamais affiché une fois enregistré : changez-le sur l'identifiant.

**Tester la connexion** vérifie que le runner répond et accepte son jeton ou son accès, et l'indique dans un message : **La connexion au runner est OK**, ou la raison de l'échec. Pour un runner AnsibleForms, le message ajoute sa version et le nœud du contrôleur qui détient son socket, et pour un runner Node sa version d'ansible-core. Il n'exécute aucun job. Pour un runner AnsibleForms, il vérifie aussi le contrat que parle le runner (voir [Le contrat](../rte/images.html#the-contract)) :

| Mode | Ce que lit le test | Quand il échoue |
|---|---|---|
| Sortant ou Entrant | Qui détient son socket, tel que chaque nœud du contrôleur l'enregistre, et ce qu'a dit le runner à sa connexion. Il n'appelle rien | Aucun nœud du contrôleur ne détient de socket vers lui : *the runner '&lt;name&gt;' (outbound) is not connected: it has not dialed the controller: check its CONTROLLER_URL, its token and the network from the runner to the controller*, ou pour un runner entrant, *no controller node could dial it at &lt;address&gt;: check its RTE_URL, its token and the network from the controller to the runner*. Ou le runner parle un autre contrat que le 3 |
| Base de données (obsolète) | Le `/rte/v1/health` du runner, appelé avec son jeton | Le runner ne répond pas à son adresse, refuse le jeton, ou parle un autre contrat que le 2 |

Depuis la 7.14.0, le test échoue aussi pour un runner qui est connecté mais ne peut pas utiliser son moteur (Docker, Podman ou Kubernetes), par exemple avec un mauvais `ENGINE_SOCKET_GID`, et en donne la raison : *the runner '&lt;name&gt;' is connected but cannot use its engine, so no job can run: permission denied*. La page **Statut** indique alors **cannot run jobs** pour lui. Le runner lui-même doit être en 7.14.0 ou plus récent : un plus ancien ne le signale pas, et son test indique OK.

Le badge **Connexion** de l'onglet Détails montre l'état du socket sans test : un runner qui ne peut pas utiliser son moteur y est **Connecté**.
