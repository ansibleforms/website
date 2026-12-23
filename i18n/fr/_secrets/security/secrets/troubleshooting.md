---
layout: default
title: "Dépannage"
parent: "Clés de chiffrement"
nav_order: 4
translated_from: 0884dd258a26616ebd85c82aa661328a3f40d89b
---

# Dépannage
{: .no_toc }

Les messages au démarrage, et que faire
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : les messages sur la clé sont dans le journal du serveur, celui du worker quand `AF_ROLE` répartit le serveur. La plupart commencent par `[SECURITY]`.

---

## Les messages

Chacun dit si quelque chose a été modifié :

| Message | Que faire |
|---|---|
| `ENCRYPTION_SECRET is not set. Stored passwords are encrypted with the default key` | Un simple avertissement. [Définissez une clé](encryption-secret.html#setting-it) : les secrets stockés sont rechiffrés avec elle |
| `The stored secrets were encrypted with a key that is not ENCRYPTION_SECRET` | Le serveur ne démarre pas, et rien n'a été modifié. Donnez à `ENCRYPTION_SECRET_PREVIOUS` l'ancienne clé, ou remettez l'ancienne clé |
| `Could not re-encrypt the stored secrets with ENCRYPTION_SECRET, nothing was changed` | Le reste du message dit pourquoi. Les secrets ont toujours l'ancienne clé |
| `Re-encrypted 14 stored secrets from the default key with ENCRYPTION_SECRET` | Rien : cela a fonctionné |

---

## La clé n'a pas été changée, mais le serveur refuse de démarrer

La valeur qui arrive au serveur n'est alors pas celle que vous croyez :

| Ce qu'il faut vérifier | Pourquoi |
|---|---|
| Des guillemets autour de la valeur | `docker run --env-file` les intègre à la clé |
| Un `$` dans la valeur | Docker Compose le remplace : mettez la valeur entre guillemets simples |
| Un saut de ligne à la fin | Un `Secret` créé avec `echo` en contient un : utilisez `printf '%s'` |
| Un autre fichier ou `Secret` | Le nouveau conteneur en lit un autre qu'avant |

Plus de détails sur la page [Secrets depuis l'environnement](../../secrets-from-the-environment/troubleshooting.html).

---

## Toutes les connexions à d'autres systèmes échouent

LDAP, les runners et les dépôts refusent tous leur mot de passe en même temps quand un nœud lit les secrets avec une autre clé :

- **Sur un seul nœud** : il n'a pas le même `ENCRYPTION_SECRET` que les autres.
- **Après une restauration** : la sauvegarde a été faite avec une autre clé, voir [Restaurer la sauvegarde](backups-and-loss.html#restoring-it).
- **`Invalid key length` dans le journal** : la clé contient une lettre accentuée, voir [Créer un bon secret](encryption-secret.html#making-a-good-one).
