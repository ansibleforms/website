---
layout: default
title: "Mesures de sécurité"
nav_order: 3
translated_from: 2c56c99793b821f4d262f1030ac392d6909437df
---

# Mesures de sécurité
{: .no_toc }

Comment la connexion, les autorisations, les secrets et les connexions sont protégés
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Où il s'exécute

AnsibleForms est auto-hébergé, sur votre infrastructure, avec ses données dans une base de données que vous exploitez.

* Il n'y a ni service cloud AnsibleForms ni serveur de licences, et aucune télémétrie ni vérification de mises à jour.
* L'interface est servie par l'application elle-même et ne charge rien depuis un autre site.
* L'application ne se connecte qu'aux systèmes qu'un administrateur configure, listés dans [Connexions sortantes](#outbound-connections).

Les composants et ce que chacun contient :

| Composant | Ce qu'il fait | Ce qu'il contient |
|---|---|---|
| Application | L'interface web, l'API REST, le planificateur | Aucune donnée propre : tout est dans la base de données |
| MySQL ou MariaDB | La base de données de l'application | Les utilisateurs, les groupes, les identifiants (chiffrés), les jobs avec leurs extravars (champs mot de passe chiffrés) et leur sortie, le journal d'audit |
| Runner AnsibleForms | Exécute chaque playbook dans un conteneur à part, depuis l'image d'un environnement d'exécution | Les fichiers des jobs qu'il exécute, les secrets d'un job uniquement pendant l'exécution de ce job, et l'accès au socket ou à l'API du moteur de conteneurs |
| Builder AnsibleForms | Facultatif : construit les images des environnements d'exécution et les pousse vers votre registre | L'identifiant du registre et la clé de signature d'une construction, uniquement pendant qu'elle tourne |
| Dossier persistant | La configuration, les formulaires, les playbooks et les fichiers envoyés | Les fichiers qu'utilisent les formulaires et les playbooks |

Voir [Comment ça marche](../how-it-works.html) pour la vue d'ensemble, et [La frontière de sécurité](../rte/runner/#the-security-boundary) pour le runner.

---

## Connexion

Chaque page et chaque appel d'API qui lit ou modifie des données exige un utilisateur connecté. Les quelques endpoints ouverts sans connexion servent la connexion elle-même, les sondes de santé, la version, l'apparence de l'instance (nom, logo, icône, étiquettes, annonces et valeurs par défaut), la documentation de l'API, et la mise en place de la base de données lors d'un premier démarrage, que [`ALLOW_SCHEMA_CREATION`](../security/hardening.html#the-database)`=0` ferme. Les métriques et les endpoints propres aux runners vérifient à la place un jeton à eux :

| Méthode | Fonctionnement |
|---|---|
| Comptes locaux | Mots de passe hachés avec bcrypt, une [longueur minimale](../security/hardening.html#sign-in-limits-and-passwords), et le mot de passe admin par défaut, public, doit être changé à la première connexion |
| LDAP / Active Directory | L'annuaire vérifie le mot de passe, et ses groupes sont associés à des rôles. Voir [LDAP](../authentication/ldap.html) |
| OpenID Connect, Entra ID | Authentification unique via votre fournisseur d'identité, qui apporte aussi sa propre authentification multifacteur. Voir [Authentification](../authentication/) |
| Authentification JWT | Depuis la 7.10.0, l'API accepte les jetons que votre fournisseur OpenID Connect a signés pour un utilisateur, une fois que l'administrateur a ajouté le fournisseur. Voir [JWT](../authentication/jwt.html) |

* Les échecs de connexion [verrouillent le compte](../security/hardening.html#sign-in-limits-and-passwords), et la connexion est limitée en débit.
* Une connexion renvoie un jeton d'accès signé valable 30 minutes et un jeton de rafraîchissement valable 24 heures.
* Les jetons peuvent prendre fin avant leur expiration : la déconnexion, un changement de mot de passe, un utilisateur bloqué et un jeton d'API révoqué y mettent fin sur tous les nœuds à la fois, voir [Fin anticipée](../sessions-and-tokens/ending.html).
* AnsibleForms n'a pas d'authentification multifacteur propre : utilisez l'authentification unique là où elle est exigée.

---

## Autorisations

Ce qu'un utilisateur peut faire découle des rôles de ses groupes, vérifiés par le serveur à chaque requête :

* Les [rôles](../repositories/roles.html) sont définis dans git ou dans **Paramètres > Accès > Rôles** : quels formulaires un utilisateur voit, et de quelles options il dispose, comme le concepteur, les pages de paramètres ou les jobs des autres utilisateurs.
* Le serveur vérifie chaque lancement au regard des règles du formulaire (ses champs, leurs valeurs et l'accès de l'utilisateur), y compris les lancements via l'API REST, voir [Validation au lancement](../launch-validation/).
* Le rôle admin exécute n'importe quel playbook, par conception. Les autres rôles n'obtiennent que ce qui leur est accordé : un utilisateur qui a plusieurs rôles n'obtient une option que si aucun de ces rôles ne la refuse ; un seul rôle restrictif suffit donc à la retenir. L'option `admin` est l'exception : un seul rôle qui la donne suffit.

---

## Secrets stockés

Les mots de passe, jetons et clés sont chiffrés avant d'être écrits dans la base de données :

* Chaque secret stocké (identifiants, mot de passe de bind LDAP, jetons des runners, secrets client de l'authentification unique, adresses de webhook et clés d'API) est chiffré en AES-256 avec un vecteur d'initialisation aléatoire par valeur, sous le [`ENCRYPTION_SECRET`](../security/secrets/encryption-secret.html) que vous définissez.
* Aucun appel d'API ni aucune page de paramètres n'affiche un secret stocké, et les sauvegardes omettent les secrets maîtres.
* Les secrets peuvent rester dans votre coffre : [HashiCorp Vault et CyberArk](../secret-stores/) sont lus quand un job en a besoin.
* Depuis la 7.13.0, les champs mot de passe du formulaire d'un job sont chiffrés en AES-256-GCM dans le job stocké aussi, avec une clé dérivée d'`ENCRYPTION_SECRET`.
* Les secrets d'un job parviennent au runner scellés en AES-256-GCM, sous une clé dérivée de son jeton.
* Les extravars dont le nom ressemble à un secret sont masquées dans la vue du job, et les champs mot de passe le sont toujours, voir [Données des jobs](../security/hardening.html#job-data). Les secrets des identifiants qu'utilise un job sont aussi masqués dans sa sortie.

Le reste de la base de données (y compris les autres extravars des jobs et leur sortie) est stocké tel quel : protégez-le avec le chiffrement au repos et le contrôle d'accès propres à la base de données, voir [La base de données](../security/hardening.html#the-database).

---

## Journal d'audit

Chaque modification, et chaque tentative refusée, est enregistrée :

* Chaque création, modification et suppression, via l'interface ou l'API, est écrite dans le journal d'audit avec l'utilisateur, son adresse, l'action, l'objet et le résultat. Les refus et les connexions sont aussi enregistrés, y compris les échecs.
* Les valeurs qui ressemblent à des secrets sont masquées avant d'être écrites.
* Le journal est conservé 365 jours par défaut, et peut être copié vers syslog via UDP, TCP ou TLS.

---

## Dans le navigateur

L'interface est protégée contre le code injecté dans une page :

* Une [Content-Security-Policy](../security/hardening.html#the-content-security-policy) n'autorise que les scripts et les frames de l'application elle-même.
* Chaque réponse porte des en-têtes de protection : nosniff, protection contre l'intégration en frame, et HSTS en HTTPS.
* Le HTML des formulaires, des textes d'aide et des réponses du chat est assaini, et la sortie des jobs est échappée.

---

## Sur le serveur

Le code qui traite les saisies des utilisateurs évite les injections classiques :

* Les requêtes de base de données passent leurs valeurs en paramètres, jamais sous forme de texte collé dans la requête.
* Les commandes, git compris, s'exécutent à partir d'une liste d'arguments, jamais d'un shell : les caractères du shell n'ont donc aucun effet.
* Les expressions serveur passent par un [filtre d'expressions](../security/hardening.html#expressions-and-outbound-calls), et leurs appels REST par un filtre d'hôtes.
* Le [serveur MCP](../mcp/), l'[assistant de chat](../chat/) et l'endpoint des métriques sont désactivés jusqu'à ce que vous les activiez.

---

## Connexions

Le trafic vers et depuis AnsibleForms peut être chiffré de bout en bout :

* L'application sert elle-même le [HTTPS](../security/https.html), ou se place derrière votre reverse proxy.
* Un runner communique avec l'application via un WebSocket, `wss://` avec une adresse HTTPS, et l'application épingle le certificat d'un runner entrant, voir [Modes](../rte/modes.html).
* LDAP, l'authentification unique, les runners, git, les coffres de secrets et les appels REST des expressions vérifient le certificat du serveur qu'ils atteignent, sauf si un administrateur désactive la vérification pour un serveur au certificat auto-signé.

### Connexions sortantes

AnsibleForms ne se connecte qu'à ce qu'un administrateur configure :

| Connexion | Quand |
|---|---|
| LDAP, fournisseurs OpenID Connect et JWT, Entra ID (connexion Microsoft et Graph) | Quand cette méthode de connexion est configurée |
| AWX / AAP / Ascender, Semaphore, Rundeck, Jenkins | Quand un formulaire s'exécute sur ce runner |
| Un runner AnsibleForms en mode entrant | Quand un tel runner est ajouté ; dans l'autre mode, c'est le runner qui se connecte à l'application |
| Registres de conteneurs | Quand un administrateur teste l'accès à l'un d'eux |
| Serveurs git | Quand un dépôt est configuré |
| Serveur de messagerie, Slack, Teams, Telegram, webhooks | Quand un canal de notification est configuré |
| HashiCorp Vault, CyberArk | Quand un coffre de secrets est configuré |
| Collecteurs de traces OpenTelemetry, depuis la 7.13.0 | Quand l'un d'eux est configuré, sous [Traçage](../production/tracing.html) ou dans l'environnement |
| Un fournisseur de modèles (Anthropic, OpenAI et d'autres) | Uniquement avec l'[assistant de chat](../chat/) activé, qui est désactivé par défaut |
| Hôtes, API et bases de données nommés dans les formulaires | Quand les expressions d'un formulaire, ses requêtes ou un playbook les appellent |
| Serveurs syslog | Quand le transfert de l'audit ou des journaux est configuré |

---

## Les conteneurs

Les images sont construites pour s'exécuter avec le moins de privilèges possible :

* L'application, le runner, le builder et les conteneurs des jobs s'exécutent avec l'utilisateur non privilégié `node`, pas en root.
* Elles sont construites sur des images Debian slim ou Alpine épinglées par digest, voir [Développement sécurisé](development.html#code-analysis-and-dependencies).
* L'application écoute sur un seul port, 8000.

Pour les étapes qui sécurisent une nouvelle instance, suivez [Renforcement](../security/hardening.html).
