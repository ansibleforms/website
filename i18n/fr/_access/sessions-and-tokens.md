---
layout: default
title: "Sessions et jetons"
nav_order: 5
has_children: true
has_toc: false
translated_from: e815e95741f4052e70cdafa49cff7993263e0863
---

# Sessions et jetons
{: .no_toc }

Combien de temps durent une connexion et un jeton d'API, et ce qui y met fin plus tôt
{: .fs-6 .fw-300 }

---

Pour les administrateurs : réglez combien de temps les utilisateurs restent connectés, et sachez mettre fin immédiatement à une session ou à un jeton.

---

## Ce qui donne accès

Tout ce qui appelle AnsibleForms présente un jeton, et il en existe trois sortes :

| Jeton | Qui l'utilise | Combien de temps il dure |
|---|---|---|
| Une **session** | Un navigateur, après une connexion | Tant qu'elle est utilisée ; `24h` sans utilisation par défaut, voir [Sessions du navigateur](sessions-and-tokens/sessions.html) |
| Un **jeton d'API** | Un script, un pipeline ou un agent IA, au nom de l'utilisateur qui l'a créé | Le nombre de jours choisi à sa création, `90` au plus par défaut, ou sans limite, voir [Jetons d'API](sessions-and-tokens/api-tokens.html) |
| Un **jeton de votre fournisseur d'identité** | Une intégration qui détient déjà le jeton de son utilisateur, depuis la 7.10.0 | La durée que lui donne le fournisseur, voir [Authentification JWT](authentication/jwt.html) |

AnsibleForms signe les deux premiers avec une même clé, et tient une liste de ceux auxquels il a mis fin, partagée par tous les nœuds d'application. On peut donc toujours mettre fin à une session ou à un jeton d'API avant son expiration.

---

## Dans cette section

Chaque sujet a sa propre page :

| Page | Contenu |
|---|---|
| [Sessions du navigateur](sessions-and-tokens/sessions.html) | Comment une session reste active, combien de temps elle dure, et quand un nouveau rôle lui parvient |
| [Jetons d'API](sessions-and-tokens/api-tokens.html) | Qui peut en créer un, combien de temps il vit, et de qui il a les rôles |
| [Fin anticipée](sessions-and-tokens/ending.html) | Déconnecter un utilisateur, révoquer un jeton, ou mettre fin à toutes les sessions d'un coup |
| [La clé de signature](sessions-and-tokens/signing-key.html) | La clé derrière chaque jeton, sur un ou plusieurs nœuds |
| [Dépannage](sessions-and-tokens/troubleshooting.html) | Des utilisateurs déconnectés trop tôt, et des scripts qui reçoivent un 401 |
