---
layout: default
title: "Administration"
parent: "Visite de l'interface"
nav_order: 3
redirect_from:
  - /gui/settings.html
  - /gui/ldap-configuration.html
  - /gui/credential-manager.html
  - /gui/backups.html
  - /gui/restore.html
  - /gui/server-log.html
  - /gui/swagger-interface.html
translated_from: 120b2a044c778930b1824d35300274ebde044579
---

# Administration
{: .no_toc }

Le menu Paramètres : le système, son apparence, les accès et les connexions, et les pages d'observabilité
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Le menu Paramètres

**Paramètres** dans l'en-tête ouvre les pages d'administration, regroupées dans le menu de gauche sous **Système**, **Apparence**, **Accès** et **Connexions**. Chaque entrée n'apparaît qu'à un utilisateur qui a l'option de rôle dont sa page a besoin : `allowBackupOps` pour **Sauvegardes**, et `showSettings` pour toutes les autres pages. Depuis la 7.3.0, trois options en ouvrent une partie sans le reste :

| Option de rôle | Ouvre |
|---|---|
| `showAppearanceSettings` | Les pages **Apparence** |
| `showAccessSettings` | Les pages **Accès**, sauf **LDAP**, **SSO** et **Identifiants**, depuis la 7.13.0 ; seul ce qui n'a pas plus de droits que l'utilisateur lui-même peut être modifié |
| `showConnectionsSettings` | Les pages **Connexions**, sauf **Syslog** et **Traçage**, ainsi que **Identifiants** (sous **Accès** depuis la 7.15.0), **SSH**, **Assistant de chat** et **MCP** (sous **Système** depuis la 7.14.0) ; les dépôts, les coffres de secrets et les identifiants protégés restent modifiables par un admin seulement |

Voir [Rôles](../repositories/role-options.html) pour les options de rôle.

---

## Listes et pages d'enregistrement

Depuis la 7.3.0, les listes des paramètres et les pages d'enregistrement partagent une même mise en page, avec leurs contrôles sur une ligne à part sous le titre :

| Élément | Fonctionnement |
|---|---|
| Champ de recherche | En premier sur cette ligne dans chaque page de paramètres et chaque page d'enregistrement. Un mot filtre tous les onglets à la fois : les champs, lignes ou entrées qui correspondent s'affichent sous le nom de leur onglet |
| Taille de page | Un tableau affiche autant de lignes que l'écran en contient tant qu'aucune taille de page n'est choisie : 10, 20, 50 ou 100 |
| Colonnes | Chaque colonne nommée se trie, et une cellule vide affiche `–`. Faites glisser le trait à droite de l'en-tête d'une colonne pour la redimensionner, depuis la 7.1.0 ; un double-clic lui rend sa propre largeur |
| Bouton **Colonnes** | Affiche ou masque des colonnes. **Enregistrer le préréglage** garde le choix sous un nom, dans ce navigateur |
| **Exporter en CSV** | Enregistre les lignes cochées, ou toutes celles que garde la recherche quand aucune n'est cochée, avec toutes leurs colonnes |
| Cases à cocher | Les lignes n'en ont que là où l'on peut faire quelque chose avec les lignes cochées, et le menu de ligne (⋮) propose la même action |
| Menu de ligne | Des libellés courts, comme **Modifier** et **Supprimer**. Une liste avec une colonne **Activé** la met en premier, et propose **Activer** ou **Désactiver** dans chaque menu de ligne, selon le cas |

Les listes avec une colonne **Activé** sont les fournisseurs SSO, les annuaires LDAP, les runners, les planifications, les canaux de notification, les serveurs syslog, les annonces, les étiquettes et les versions de l'avertissement, et depuis la 7.9.0 les dépôts, les registres, les identifiants, les coffres de secrets, les bases de données et les builders, et depuis la 7.13.0 les collecteurs de traces.

---

## Système

L'instance elle-même : ses paramètres, ses sauvegardes et, depuis la 7.14.0, sa clé SSH, son assistant de chat et son serveur MCP.

| Page | À quoi elle sert |
|---|---|
| **Général** | Les variables d'environnement du serveur, en onglets, depuis la 7.14.0 **Serveur**, **Base de données**, **Dossiers**, **Conservation**, **Sauvegardes**, **Git**, **YTT** et **Journalisation**. Il y manque celles que modifie une autre page (**Jobs**, **Sécurité**, **MCP**, **Assistant de chat**, les [tâches système](../jobs/system-tasks.html)) et celles que seul l'environnement définit, comme `OTEL_*`. Voir [Variables d'environnement](../customization/). |
| **Jobs** | Depuis la 7.14.0, comment les jobs s'exécutent et ce qu'un lancement peut faire, en onglets : **Lancement**, **Sortie**, **Limites**, **Envois** et **AWX / Ascender**. Jusqu'à la 7.13, ces paramètres étaient dans **Général**. Voir [Fonctionnalités](../customization/features.html). |
| **Sauvegardes** | Faire, restaurer et supprimer des sauvegardes de la base de données et des dossiers locaux du concepteur. Voir [Sauvegardes](../production/backups.html). |
| **SSH** | La paire de clés avec laquelle l'application se connecte à git, et les hôtes connus. Sous **Connexions** jusqu'à la 7.13. Voir [SSH](../repositories/authentication.html#ssh-with-the-generated-key). |
| **Sécurité** | À partir de la 7.14.0, les règles qui protègent l'instance, en onglets : **Connexion**, **Jetons**, **HTTPS**, **En-têtes** et **Expressions**. Jusqu'à la 7.13, ces paramètres étaient dans **Général**. Voir [Variables de sécurité](../customization/security.html). |
| **Assistant de chat** | Le fournisseur d'IA de l'assistant de chat. Sous **Connexions** jusqu'à la 7.13. Voir [Assistant de chat](../chat/). |
| **MCP** | Le serveur MCP pour les agents d'IA. Sous **Connexions** jusqu'à la 7.13. Voir [MCP](../mcp/). |

![Paramètres > Général](../assets/screenshots/settings.jpg)

### Sauvegardes

La liste des sauvegardes, nocturnes et manuelles : **Créer une sauvegarde** en fait une tout de suite, et le menu d'une ligne propose **Ouvrir**, **Télécharger**, **Restaurer** et **Supprimer**. Depuis la 7.11.0, **Importer une sauvegarde** ajoute une sauvegarde téléchargée, de cet hôte ou d'un autre.

![Paramètres > Sauvegardes](../assets/screenshots/backups.jpg)

### Restaurer

**Restaurer** montre le contenu de la sauvegarde, puis la restaure ; **Créer une nouvelle sauvegarde avant la restauration (recommandé)** est coché par défaut.

![Restaurer une sauvegarde](../assets/screenshots/restore.jpg)

---

## Apparence

L'aspect de l'instance pour tout le monde, et les messages qu'elle affiche.

| Page | À quoi elle sert |
|---|---|
| **Valeurs par défaut** | Le thème, la langue, l'affichage des formulaires, le fuseau horaire, le format de date et la largeur du menu des utilisateurs qui n'en ont choisi aucun. Voir [Valeurs par défaut](../appearance.html#defaults). |
| **Image de marque** | Depuis la 7.12.0, une seule page avec trois onglets : le [nom](../appearance.html#name) de l'application, le [logo](../appearance.html#logo) dans l'en-tête et l'[icône](../appearance.html#icon) dans l'onglet du navigateur. |
| **Liens** | Le lien du Concepteur et, depuis la 7.14.0, celui d'Observabilité, et vos propres liens et menus dans l'en-tête. Voir [Liens](../appearance.html#links). |
| **Étiquettes** | Des étiquettes à côté du logo, comme PRODUCTION et EU. Voir [Étiquettes](../appearance.html#labels). |
| **Annonces** | Des messages sous l'en-tête, chacun de son début à sa fin. Voir [Annonces](../announcements.html). |

---

## Accès

Qui peut se connecter, et ce qu'il peut faire une fois connecté.

| Page | À quoi elle sert |
|---|---|
| **Avertissement** | Des conditions que chaque utilisateur accepte une fois, et qui a accepté quelle version. Voir [Avertissement](../disclaimer.html). |
| **Identifiants** | Les comptes et les secrets qu'utilisent les formulaires, les playbooks et les connexions. Sous **Connexions** jusqu'à la 7.14. Voir [Identifiants](../credentials.html). |
| **Utilisateurs** | Les utilisateurs locaux, et ceux de LDAP et de l'authentification unique. Voir [Utilisateurs et groupes](../users-and-groups.html). |
| **Groupes** | Les groupes locaux, et ceux de LDAP et de l'authentification unique. Voir [Utilisateurs et groupes](../users-and-groups/local-group.html). |
| **Rôles** | Les rôles : qui les a et ce qu'ils permettent. Voir [Rôles](../repositories/roles.html). |
| **Délégations** | Qui approuve pour qui pendant son absence, depuis la 7.12.0. Voir [Gérer les délégations](../profile/approvals/managing.html). |
| **LDAP** | La connexion avec un annuaire LDAP ou Active Directory. Voir [LDAP](../authentication/ldap.html). |
| **SSO** | L'authentification unique avec des fournisseurs Entra ID ou OpenID Connect. Voir [Authentification](../authentication/). |

![Accès > LDAP, l'annuaire principal](../assets/screenshots/ldap.jpg)

![Accès > Identifiants, l'onglet Connexion d'un identifiant](../assets/screenshots/credentials.jpg)

---

## Connexions

Les systèmes qu'AnsibleForms contacte, et ce avec quoi il s'y connecte.

| Page | À quoi elle sert |
|---|---|
| **Dépôts** | Les dépôts git d'où viennent les formulaires et les playbooks. Voir [Dépôts git](../repositories/). |
| **Registres** | Les registres de conteneurs où les environnements d'exécution sont poussés, depuis la 7.9.0. Voir [Registres](../registries.html). |
| **Coffres de secrets** | HashiCorp Vault et CyberArk, où les identifiants peuvent être lus. Voir [Coffres de secrets](../secret-stores/). |
| **Bases de données** | Les bases de données que les formulaires interrogent, chacune avec son identifiant. Voir [Bases de données](../databases.html). |
| **Runners** | Là où les jobs s'exécutent : des runners AnsibleForms pour les playbooks, et AWX et consorts pour les modèles. Voir [Runners](../runners.html). |
| **Builders** | Les builders qui construisent les images des environnements d'exécution, depuis la 7.9.0. Voir [Builder AnsibleForms](../rte/builder.html). L'onglet **Paramètres** de chaque builder fixe son **Nombre max. de builds simultanés**. |
| **Notifications** | Serveurs SMTP, Slack, Microsoft Teams, Telegram et webhooks. Voir [Canaux de notification](../notification-channels.html). |
| **Syslog** | Des serveurs syslog qui reçoivent le journal du serveur, le journal d'audit, ou les deux. Voir [Syslog](../production/logs.html#syslog). |
| **Traçage** | Les collecteurs auxquels la trace OpenTelemetry de chaque job est envoyée, depuis la 7.13.0. Voir [Traçage](../production/tracing.html). |

---

## Observabilité

Comment va l'instance et ce qui s'y est passé, sous **Observabilité** dans l'en-tête depuis la 7.13.0. Les pages ci-dessous sont celles de la 7.14.0 ; voir [Les pages d'observabilité](../observability/).

| Page | Ce qu'elle montre |
|---|---|
| [**Résumé**](../observability/summary.html) | Ce qui demande votre attention, les jobs d'une période et le système en un coup d'œil |
| [**Jobs**](../observability/jobs.html) | Les jobs planifiés, en cours et en attente en ce moment, et ceux qui se sont terminés dans une période |
| [**Topologie**](../observability/topology.html) | Les nœuds contrôleurs, les runners et les builders, et comment chacun est connecté |
| [**Statut**](../observability/status.html) | L'état de santé de l'instance et des systèmes dont elle dépend |
| [**Analyses**](../observability/insights.html) | **Exécutions de formulaires**, **Changements des hôtes**, **Échecs des hôtes** et **Approbations** : le bilan des derniers jours |
| [**Ressources**](../observability/resources.html) | **Calcul**, **Mémoire**, **Réseau** et **Stockage** : ce que le serveur utilise |
| [**Connexions**](../observability/connections.html) | **Dépôts**, **Runners**, **Builders** et **Notifications** : s'ils fonctionnent et suivent le rythme |
| [**Journal d'audit**](../observability/audit-log.html) | Qui a modifié quoi, et si c'était autorisé |
| [**Journal du serveur**](../production/logs.html) | Le journal propre du serveur, pour le dépannage |

### Journal du serveur

Les lignes du journal pour la période choisie à côté du titre, aujourd'hui à l'ouverture, les plus récentes en premier et suivies au fil de leur écriture. Des cartes et un graphique comptent les erreurs et les avertissements, et un clic sur un jour du graphique n'affiche que ce jour. La zone de recherche trouve un texte dans les lignes, et **Exporter en CSV** enregistre celles qu'elle trouve. Voir [La page Journal du serveur](../production/logs.html#the-server-log-page).

![Observabilité > Journal du serveur](../assets/screenshots/logs.jpg)

---

## Documentation API

**Documentation API** dans le menu d'aide (le point d'interrogation dans l'en-tête) mène à l'interface Swagger de l'API REST sur `/api/v2/docs`. Voir [API](../api/).

![Interface Swagger](../assets/screenshots/swagger.jpg)
