---
layout: default
title: "Comment ça marche"
nav_order: 2
translated_from: a6e5f98f580df3cff4f16e468d38a62cdee2af6a
---

# Comment ça marche
{: .no_toc }

Les éléments d'une installation, ce qui se passe lors d'un lancement, et où les données sont conservées
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Architecture

Le contrôleur est un serveur Node.js qui sert l'application web et une API REST, adossé à une base de données MySQL. Il lit les formulaires depuis des fichiers YAML et n'exécute rien lui-même : il confie chaque job à un [runner](runners.html). Un playbook part vers un [runner AnsibleForms](rte/runner/), qui exécute `ansible-playbook` dans un conteneur à part pour chaque job, depuis l'image d'un [environnement d'exécution](runtime-environments.html), et un modèle ou un job part vers AWX, AAP, Ascender, Semaphore, Rundeck ou Jenkins :

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">Architecture d'AnsibleForms</title>
<desc id="afd-desc">Le navigateur et un client MCP optionnel communiquent avec le contrôleur. Le contrôleur stocke ses données dans MySQL et dans le dossier persistant, et se connecte aux sources de données, aux coffres de secrets, aux dépôts git, aux fournisseurs de connexion, aux canaux de notification, aux serveurs syslog, aux collecteurs de traces et à un fournisseur de modèles optionnel. Il confie chaque job à un runner : un playbook à l'un d'un ou plusieurs runners AnsibleForms, chacun via un WebSocket, qui exécutent ansible-playbook dans un conteneur par job et renvoient la sortie, le conteneur depuis l'image d'un environnement d'exécution, et un modèle ou un job à AWX, AAP, Ascender, Semaphore, Rundeck ou Jenkins. Un builder AnsibleForms optionnel, à qui le contrôleur confie ses constructions, construit les images des environnements d'exécution.</desc>
<style>
.afd-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afd-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afd-solid{fill:var(--body-background-color)}
.afd-back{stroke-opacity:.45}
.afd-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afd-opt{stroke-dasharray:5 4}
.afd-t{fill:currentColor;font-size:12px;font-weight:600}
.afd-s{fill:var(--af-muted);font-size:10.5px}
.afd-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afd-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afd-go{stroke:var(--link-color);stroke-opacity:.85;stroke-width:1.5;fill:none}
</style>
<defs>
<marker id="afd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afd-box" x="20" y="70" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="99" text-anchor="middle">Navigateur</text>
<text class="afd-s" x="105" y="118" text-anchor="middle">formulaires, Designer, jobs, chat</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">Client MCP</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">optionnel</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">Contrôleur</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Application web, API REST</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">Formulaires, expressions</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">Workflows, planifications</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">Serveur MCP (optionnel)</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">Sources de données</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">bases, API REST, fichiers</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">Coffres de secrets</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Dépôts git</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">formulaires, playbooks, config</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">Authentification</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">Canaux de notification</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">mail, Slack, Teams, webhooks</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Syslog, collecteurs</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">journal, audit et traces</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">Fournisseur de modèles</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">optionnel, assistant de chat</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">Dossier persistant</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">formulaires, playbooks, rôles</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="445" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="463" text-anchor="middle">jobs, paramètres, audit</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">Runners</text>
<rect class="afd-inner afd-back afd-opt" x="398" y="416" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="392" y="422" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="386" y="428" width="158" height="60" rx="8"/>
<text class="afd-t" x="465" y="453" text-anchor="middle">Runner AnsibleForms</text>
<text class="afd-s" x="465" y="471" text-anchor="middle">un ou plusieurs</text>
<rect class="afd-inner afd-opt" x="568" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="437" text-anchor="middle">AWX</text>
<rect class="afd-inner afd-opt" x="656" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="437" text-anchor="middle">AAP</text>
<rect class="afd-inner afd-opt" x="568" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="471" text-anchor="middle">Ascender</text>
<rect class="afd-inner afd-opt" x="656" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="471" text-anchor="middle">Semaphore</text>
<rect class="afd-inner afd-opt" x="568" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="505" text-anchor="middle">Rundeck</text>
<rect class="afd-inner afd-opt" x="656" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="505" text-anchor="middle">Jenkins</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="553" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="559" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-opt" x="395" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="470" y="590" text-anchor="middle">Conteneur du job</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">d'une image EE</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">un conteneur par job</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">jobs, sortie</text>
<text class="afd-s" x="448" y="364">playbooks via un WebSocket</text>
<rect class="afd-box afd-opt" x="210" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="590" text-anchor="middle">Builder AnsibleForms</text>
<text class="afd-s" x="285" y="608" text-anchor="middle">optionnel, crée les images EE</text>
<polyline class="afd-line afd-opt" points="370,332 370,530 285,530 285,563" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="360" y1="595" x2="393" y2="595" marker-end="url(#afd-arrow)"/>
</svg>
</div>

Chaque composant du schéma a son propre rôle :

| Composant | Rôle |
|---|---|
| **Navigateur** | L'application web Vue : les formulaires, le [Concepteur](gui/designer-and-git.html), l'historique des jobs et les paramètres |
| **Contrôleur** | Évalue les formulaires, enregistre les jobs, exécute les workflows et les planifications, confie chaque job à son runner et le suit, et sert l'[API REST](api/) |
| **Runners** | Là où les jobs s'exécutent, ajoutés sous **Connexions > Runners** : un formulaire en nomme un avec `runner: <name>`, ou utilise le runner par défaut de son type (voir [Runners](runners.html)) |
| **Runner AnsibleForms** | Un ou plusieurs [runners AnsibleForms](rte/runner/) : chacun exécute les [formulaires ansible](forms/ansible.html) dans un conteneur par job, depuis l'image d'un [environnement d'exécution](runtime-environments.html) avec ses bibliothèques python et ses collections, et renvoie la sortie et le statut final au contrôleur via un WebSocket, sans identifiants de base de données (voir [Comment s'exécute un job](run/)) |
| **Builder AnsibleForms** | Optionnel : un ou plusieurs [builders](rte/builder.html), chacun construisant les [environnements d'exécution](runtime-environments.html) définis dans le concepteur et poussant leurs images vers un [registre](registries.html), d'où les runners les tirent |
| **AWX** | Optionnel, un runner : un [formulaire AWX](forms/awx.html) y lance un modèle de job ou de workflow, et le contrôleur suit sa sortie |
| **AAP** | Optionnel, un runner : comme AWX, pour Red Hat Ansible Automation Platform |
| **Ascender** | Optionnel, un runner : comme AWX, pour Ascender |
| **Semaphore** | Optionnel, un runner : un [formulaire Semaphore](forms/semaphore.html) y lance un modèle, et le contrôleur suit sa sortie |
| **Rundeck** | Optionnel, un runner : un [formulaire Rundeck](forms/rundeck.html) y lance un job, et le contrôleur suit sa sortie |
| **Jenkins** | Optionnel, un runner : un [formulaire Jenkins](forms/jenkins.html) y lance le build d'un job, et le contrôleur suit sa sortie |
| **MySQL / MariaDB** | Contient les jobs et leur sortie, le journal d'audit, ainsi que les utilisateurs, les identifiants et les paramètres avec lesquels tourne le contrôleur ; seul le contrôleur la lit et l'écrit |
| **Dossier persistant** | Contient les fichiers qu'aucun dépôt ne contient, comme les formulaires, les playbooks et les rôles, avec les clones des dépôts, les journaux et les sauvegardes |
| **Sources de données** | Alimentent les champs : [requêtes de base de données](formfields/enum.html), [API REST](expressions/rest-apis.html), fichiers et [autres fonctions](expressions/remote.html) |
| **Coffres de secrets** | Fournissent l'utilisateur et le mot de passe d'un identifiant au moment de son utilisation, voir [Coffres de secrets](secret-stores/) |
| **Dépôts git** | Conservent les formulaires, les playbooks et les workflows, et depuis la 7.8.0 aussi les utilisateurs, les identifiants, les runners et les paramètres, sous forme de fichiers YAML sous contrôle de version (voir [Configuration dans git](repositories/config-as-code.html)) |
| **Fournisseurs de connexion** | Connectent les utilisateurs : [LDAP, Entra ID et OIDC](authentication/), en plus des utilisateurs locaux |
| **Canaux de notification** | Transportent les [notifications](notifications/jobs.html) et les demandes d'approbation : [mail, Slack, Microsoft Teams, Telegram ou un webhook](notification-channels.html) |
| **Serveurs syslog** | Reçoivent le journal du serveur et le journal d'audit au fur et à mesure de leur écriture, voir [Syslog](production/logs.html#syslog) |
| **Collecteurs de traces** | Optionnels, depuis la 7.13.0 : reçoivent une trace OpenTelemetry de chaque job, voir [Traçage](production/tracing.html) |
| **Client MCP, chat** | Optionnels, tous deux désactivés par défaut : le [serveur MCP](mcp/) et l'[assistant de chat](chat/), qui a besoin d'un fournisseur de modèles |

Par défaut, un seul conteneur fait tourner le contrôleur, avec l'application web et le travail en arrière-plan, à côté d'un runner AnsibleForms. Pour plusieurs nœuds d'application derrière un répartiteur de charge et un worker qui s'occupe du travail en arrière-plan, voir [Mise à l'échelle](production/scaling.html), et pour davantage de runners [Plusieurs runners](rte/several.html).

### Technologies utilisées

Chaque élément repose sur ces composants :

| Élément | Technologie |
|---|---|
| **Contrôleur** | Node.js et Express |
| **Base de données** | MySQL ou MariaDB |
| **Interface web** | Vue 3, avec Bootstrap 5 et Font Awesome |
| **Runner AnsibleForms** | Go, qui exécute chaque job avec Docker, Podman ou Kubernetes |
| **Builder AnsibleForms** | Go, qui construit les images avec BuildKit |

---

## Ce qui se passe quand vous lancez un formulaire

Un lancement passe par les mêmes étapes, qu'il vienne du navigateur ou de l'[API REST](api/jobs.html) :

1. **Chargement** : le contrôleur lit les formulaires depuis leurs fichiers, n'envoie que ceux que les [rôles](repositories/roles.html) de l'utilisateur autorisent, et évalue les expressions côté serveur
2. **Envoi** : le navigateur transforme les valeurs des champs en extravars et les poste sur `POST /api/v2/job`
3. **Vérification** : le contrôleur recharge le formulaire pour les rôles de l'utilisateur et, avec la [validation au lancement](launch-validation/) activée, vérifie les valeurs
4. **Enregistrement** : le job est stocké avec le statut `running`, et ce qu'AnsibleForms dit au playbook sur le job (son id, le formulaire, l'utilisateur, la version) est ajouté aux extravars sous `__ansibleforms__`
5. **Approbation** : un formulaire avec un point d'[`approval`](forms/approval.html) attend qu'un approbateur accepte le job
6. **Identifiants** : pour un playbook, le contrôleur (jamais le runner) lit les identifiants du formulaire dans la base de données ou dans un [coffre de secrets](secret-stores/)
7. **Exécution** : le job part vers son runner, celui que le formulaire nomme avec `runner:` ou celui par défaut de son type. Pour un playbook, le contrôleur envoie le job à son runner AnsibleForms via le WebSocket du runner, avec ses identifiants scellés pour lui, et le runner exécute `ansible-playbook` dans un nouveau conteneur (voir [Comment s'exécute un job](run/)), et AWX, AAP, Ascender, Semaphore, Rundeck ou Jenkins exécute un modèle ou un job. Un [workflow](workflows/) exécute ses nœuds, chacun comme un job à part sur son propre runner
8. **Suivi** : le contrôleur enregistre la sortie dans la base de données au fur et à mesure qu'elle arrive, envoyée par le runner via son socket pour un playbook, ou lue depuis les autres runners. Depuis la 7.12.0, avec [`AWX_WEBSOCKET`](customization/features.html#env_AWX_WEBSOCKET) activé (il est désactivé par défaut), AWX, AAP et Ascender envoient chaque changement par leur websocket au lieu d'être interrogés régulièrement. La page du formulaire relit le job toutes les deux secondes, et la page Jobs le suit en direct à mesure que le contrôleur annonce chaque changement
9. **Fin** : le job reçoit son statut final, et ses [`notifications`](notifications/jobs.html) partent par mail et vers ses [canaux de notification](notification-channels.html) quand le formulaire les demande

---

## Où les choses sont stockées

Certaines choses ne sont conservées que dans des fichiers, d'autres que dans la base de données MySQL. Les utilisateurs, les connexions, les planifications et la plupart des paramètres sont dans la base de données, et peuvent aussi être conservés dans git :

| Quoi | Dans des fichiers | Dans la base de données MySQL |
|---|---|---|
| Formulaires, playbooks, workflows, inventaires, fichiers de variables, rôles, catégories et constantes | Toujours : dans un [dépôt git](repositories/), ou dans le dossier persistant | Non |
| [Environnements d'exécution](rte/designer.html) définis dans le concepteur | Toujours : dans un dépôt git | Non |
| Utilisateurs, groupes, identifiants, coffres de secrets, bases de données, runners, planifications, canaux de notification, connexions des utilisateurs et apparence | Quand un dépôt git est [utilisé pour eux](repositories/config-as-code.html), depuis la 7.8.0 | Toujours : la copie avec laquelle tourne le contrôleur |
| Les paramètres **Général**, **Jobs**, **Sécurité** et **MCP**, la clé SSH et les hôtes connus | Toujours : dans `.env` et le dossier SSH du serveur, et dans un dépôt git utilisé pour eux | L'**URL racine publique** seulement |
| Jobs, sortie, approbations, jobs enregistrés, jetons d'API et journal d'audit | Non | Toujours |

### Dans git
{: .no_toc }

Un dépôt conserve chaque sorte d'objet dans des fichiers YAML, lus et écrits dans les deux sens : un pull apporte les modifications des fichiers dans la base de données, et un enregistrement dans l'application réécrit les modifications dans le fichier, où elles attendent que **Push** les envoie à git. Le fichier décide alors de ce qu'est l'objet, et la base de données contient la copie qui s'exécute, avec ce qui ne va jamais dans git. Une planification, par exemple, a son formulaire et son cadencement dans le fichier, et sa dernière exécution et son statut dans la base de données seulement. Sans dépôt utilisé pour eux, ces objets ne sont que dans la base de données.

Git ne contient jamais de secret : un fichier nomme une variable, comme `${LDAP_BIND_PASSWORD}`, et le serveur garde lui-même sa valeur, chiffrée dans la base de données (voir [Secrets depuis l'environnement](secrets-from-the-environment.html)). Le [seed de configuration](seed/) est l'autre façon de déclarer ces objets dans un fichier, appliqué à chaque démarrage.

### Dans la base de données
{: .no_toc }

C'est la base de données MySQL `AnsibleForms`, créée au premier démarrage sauf si `ALLOW_SCHEMA_CREATION` vaut `0`. La dernière colonne indique ce qu'un dépôt git peut aussi contenir :

| Quoi | Contenu | Aussi dans git |
|---|---|---|
| **Jobs** | Chaque [job](jobs/), avec son statut, ses extravars et sa sortie | Non |
| **Approbations** | Qui a [approuvé ou rejeté](forms/approval.html) un job, et les [délégations](profile/approvals/delegating.html) | Oui, les délégations |
| **Jobs enregistrés** | Les valeurs de formulaire que des utilisateurs ont [enregistrées](jobs/stored-jobs.html) pour les charger à nouveau | Non |
| **Planifications** | Les [planifications](jobs/schedules.html), avec leur dernière exécution et leur statut | Oui, sans la dernière exécution ni le statut |
| **Utilisateurs et groupes** | Les [utilisateurs et groupes](users-and-groups.html) locaux, leurs mots de passe hachés, et les utilisateurs LDAP et SSO tels qu'ils ont été vus la dernière fois | Oui, sans leurs mots de passe ; d'un utilisateur LDAP ou SSO, seulement la description et une connexion bloquée |
| **Identifiants** | Les [identifiants](credentials.html), leurs secrets chiffrés avec [`ENCRYPTION_SECRET`](customization/security.html#env_ENCRYPTION_SECRET) | Oui, sans leurs secrets |
| **Connexions** | Les runners, coffres de secrets, bases de données, registres, dépôts, canaux de notification, serveurs syslog et collecteurs de traces | Oui, sans leurs secrets |
| **Connexions des utilisateurs** | Les paramètres [LDAP et SSO](authentication/) | Oui, sans leurs secrets |
| **Apparence** | Les paramètres d'[apparence](appearance.html), les étiquettes et les annonces | Oui |
| **Avertissement** | Les versions de l'[avertissement](disclaimer.html), et qui les a acceptées | Oui, les versions |
| **Jetons d'API** | Quels [jetons d'API](profile/api-token.html) les utilisateurs ont créés, pas les jetons eux-mêmes, et les sessions terminées plus tôt | Non |
| **Journal d'audit** | Qui a modifié quoi, et quand (voir [Journal d'audit](observability/audit-log.html)) | Non |

### Dans le dossier persistant
{: .no_toc }

Il contient ce qu'aucun dépôt ne contient, et ce que le serveur écrit pour lui-même. C'est `/app/dist/persistent` dans l'image et `server/persistent` depuis les sources ; chaque chemin a sa propre [variable](customization/paths.html) :

| Chemin par défaut | Variable | Contenu |
|---|---|---|
| `roles/` | [`ROLES_PATH`](customization/paths.html#env_ROLES_PATH) | Les rôles qu'aucun dépôt ne contient (voir [Rôles](repositories/roles.html)) |
| `categories/` | [`CATEGORIES_PATH`](customization/paths.html#env_CATEGORIES_PATH) | Les catégories qu'aucun dépôt ne contient (voir [Catégories](repositories/categories.html)) |
| `constants/` | [`CONSTANTS_PATH`](customization/paths.html#env_CONSTANTS_PATH) | Les constantes qu'aucun dépôt ne contient (voir [Constantes](repositories/constants.html)) |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | Les fichiers de formulaires, `.yaml` ou `.yml`, dans des sous-dossiers si vous le souhaitez |
| `vars/` | [`VARS_FILES_PATH`](customization/paths.html#env_VARS_FILES_PATH) | Les fichiers de variables que chargent les formulaires |
| `workflows/` | [`WORKFLOWS_PATH`](customization/paths.html#env_WORKFLOWS_PATH) | Les fichiers de [workflow](workflows/) |
| `inventories/` | [`INVENTORY_PATH`](customization/paths.html#env_INVENTORY_PATH) | Les inventaires |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | Les playbooks des formulaires `ansible`, et leur répertoire de travail |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | Les clones des dépôts git, avec les fichiers qu'ils contiennent |
| `forms_staging/` | [`FORMS_STAGING_PATH`](customization/paths.html#env_FORMS_STAGING_PATH) | Les formulaires enregistrés dans le concepteur et pas encore poussés vers leur dépôt |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | Les copies que le Concepteur fait avant d'enregistrer |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | Les sauvegardes de la base de données |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | Les fichiers téléversés via les champs `file` |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | Un journal et un journal d'erreurs par jour, `ansibleforms.<date>.log` et `ansibleforms.errors.<date>.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | Le certificat et la clé, quand `HTTPS` vaut `1` |
| `.env` | | Les variables d'environnement enregistrées depuis les pages de paramètres (sauf si `ALLOW_ENV_EDIT` vaut `0`) |

La clé SSH générée se trouve dans [`HOME_PATH`](customization/paths.html#env_HOME_PATH), hors du dossier persistant par défaut. Pour sauvegarder tout cela, voir [Sauvegardes](production/backups.html).
