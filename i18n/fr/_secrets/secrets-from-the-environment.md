---
layout: default
title: "Secrets depuis l'environnement"
nav_order: 3
has_children: true
has_toc: false
translated_from: 7cabf1f4c40242061cf8395bfe9d30b452ad600b
---

# Secrets depuis l'environnement
{: .no_toc }

Fournir un mot de passe ou un jeton au seed de configuration ou à un dépôt git sans l'y écrire
{: .fs-6 .fw-300 }

---

Pour les administrateurs qui gardent la configuration d'AnsibleForms dans un fichier : comment une `${VARIABLE}` y reçoit sa valeur, sur chaque plateforme.

---

## Fonctionnement

Le [seed de configuration](seed/) et les fichiers d'un [dépôt git](repositories/config-as-code.html) nomment un secret au lieu de le contenir. La valeur vient d'une variable d'environnement du serveur :

```yaml
controller_credentials:
  - name: ldap-bind
    credential_type: ldap
    user: cn=ansibleforms,ou=services,dc=example,dc=com
    password: ${LDAP_BIND_PASSWORD}
```

Voici comment commence le fichier d'un dépôt ; dans le seed de configuration, les mêmes entrées vont sous `credentials:` et son `items:`, voir [Exemple](seed/example.html).

Un secret demande donc deux étapes :

1. Écrivez `${LDAP_BIND_PASSWORD}` dans le fichier, à la place du mot de passe.
2. Définissez `LDAP_BIND_PASSWORD` dans l'environnement du serveur, comme le montrent les pages ci-dessous.

Les variables se définissent là où tourne l'**application**, sur chaque nœud d'application quand il y en a plusieurs. Un runner n'en a pas besoin.

---

## Dans cette section

Commencez par la page de votre plateforme :

| Page | Contenu |
|---|---|
| [Variables dans un fichier](secrets-from-the-environment/variables-in-files.html) | Comment en écrire une, et en quoi le seed et un dépôt diffèrent |
| [Kubernetes](secrets-from-the-environment/kubernetes.html) | Un `Secret`, External Secrets, Sealed Secrets, SOPS et l'injecteur Vault |
| [Docker et Podman](secrets-from-the-environment/docker-and-podman.html) | Compose, `docker run`, les secrets Podman et Swarm, ou un script |
| [Sans conteneur](secrets-from-the-environment/without-a-container.html) | L'installation native, un service à vous, ou un shell |
| [Changer un secret](secrets-from-the-environment/changing-a-secret.html) | Une nouvelle valeur, sur chaque plateforme |
| [Dépannage](secrets-from-the-environment/troubleshooting.html) | Les messages, et comment vérifier qu'une variable est arrivée |

---

## Sans variables d'environnement

Un [coffre de secrets](secret-stores/) évite les variables : AnsibleForms lit le secret dans HashiCorp Vault ou CyberArk quand il en a besoin.

```yaml
controller_credentials:
  - name: production-db
    credential_type: database
    db_type: mysql
    host: db.example.com
    port: 3306
    secret_store: vault
    secret_ref: secret/forms/production-db
```

Le fichier nomme alors l'endroit où se trouve le secret, et non une variable. Un secret modifié est utilisé sans redémarrage, une fois écoulée la durée de cache du coffre (60 secondes sauf modification). Seul l'accès au coffre lui-même a encore besoin d'une variable, ou se saisit dans l'application.
