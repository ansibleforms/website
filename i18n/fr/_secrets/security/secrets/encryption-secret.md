---
layout: default
title: "Le secret de chiffrement"
parent: "Clés de chiffrement"
nav_order: 1
translated_from: 98557f4c081f8acaa6321aed4fbfc051df9f45b6
---

# Le secret de chiffrement
{: .no_toc }

Ce qu'il chiffre, comment en créer un bon, et quels serveurs en ont besoin
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : [`ENCRYPTION_SECRET`](../../customization/security.html#env_ENCRYPTION_SECRET) est la clé de tous les secrets stockés dans la base de données.

---

## Ce qu'il chiffre

Chaque secret stocké est chiffré en AES-256, avec une valeur de départ aléatoire qui lui est propre, si bien que deux mots de passe identiques ne se ressemblent pas dans la base de données :

| Secret stocké | Où vous le saisissez |
|---|---|
| Mots de passe, jetons, clés client et phrases secrètes des clés | [Identifiants](../../credentials.html) |
| Adresses de webhook Slack et Teams | [Canaux de notification](../../notification-channels.html) |
| La clé d'API du modèle, quand elle a été donnée sans identifiant | L'[assistant de chat](../../chat/) dans le seed de configuration ou un dépôt ; l'application demande un identifiant |
| Les facts et les variables d'un playbook en pause, jusqu'à la fin de son job | Nulle part : les [points de reprise](../../jobs/pausing.html) les conservent |
| Les champs mot de passe d'un job lancé, depuis la 7.13.0 | Le formulaire |

Les champs mot de passe des jobs ne sont pas rechiffrés quand [la clé change](changing.html). Une relance d'un job créé avec l'ancienne clé est alors refusée, sauf si [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) contient encore cette clé : lancez de nouveau le formulaire et saisissez le mot de passe.

Ceux-ci n'en dépendent pas :

- **Les mots de passe des utilisateurs locaux** sont conservés sous forme de hachage à sens unique, si bien que personne ne peut les relire, avec ou sans la clé.
- **Les sessions et les jetons d'API** sont signés avec [`ACCESS_TOKEN_SECRET`](../../sessions-and-tokens/signing-key.html).
- **Les secrets d'un [coffre de secrets](../../secret-stores/)** y restent ; seul l'accès au coffre lui-même est dans la base de données.

---

## Créer un bon secret

Ceci génère 32 caractères aléatoires, soit tout ce que la clé peut contenir :

```bash
openssl rand -base64 24
```

| Règle | Pourquoi |
|---|---|
| 32 caractères | Seuls les 32 premiers comptent. Un secret plus court est complété par un texte qui est public dans le code source, il est donc plus faible qu'il n'en a l'air |
| Des lettres simples, des chiffres et des signes, sans accents | S'il contient une lettre accentuée, rien ne peut être chiffré |
| Différent de `ACCESS_TOKEN_SECRET` | Si l'un fuite, il ne révèle pas l'autre |

---

## Définir la clé

Définissez-le dans l'environnement du serveur, avant de stocker le premier identifiant :

| Où tourne le serveur | Où le définir |
|---|---|
| Kubernetes | Les values du chart, un `Secret` généré ou un à vous : voir [Kubernetes](../../installation/kubernetes.html#3-set-the-credentials) |
| Docker et Podman | Le fichier d'environnement de l'application : voir [Docker](../../installation/docker.html) |
| Installation native | `app.env` : voir [Natif](../../installation/native.html) |

Les pages de paramètres refusent de le modifier, et l'API ne le renvoie jamais.

---

## Quels serveurs en ont besoin

Chaque serveur qui lit la base de données a besoin de la même valeur :

| Serveur | En a besoin |
|---|---|
| Chaque nœud du contrôleur et le worker | Oui, le même sur tous : voir [Mise à l'échelle](../../production/scaling.html) |
| Un runner en mode socket, `outbound` ou `inbound` | Non |
| Un [runner Node](../../rte/run.html) dans le mode base de données obsolète, qui s'enregistre lui-même | Oui, voir [Modes](../../rte/modes.html) |

Ne le donnez à rien d'autre : avec la clé et une copie de la base de données, n'importe qui peut lire tous les secrets stockés.
