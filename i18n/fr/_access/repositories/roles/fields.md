---
layout: default
title: "Champs d'un rôle"
parent: "Rôles"
nav_order: 3
translated_from: 82c0140d333e5426a2644fe15d6fb04abe87c11a
---

# Champs d'un rôle
{: .no_toc }

Tout ce qu'un rôle peut contenir
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les admins qui écrivent les rôles à la main, ou qui veulent savoir ce qu'un rôle peut limiter.

---

## Les champs

Chaque entrée de `controller_roles:` a ces champs ; un rôle nomme au moins un groupe ou un utilisateur, le rôle `default` mis à part.

| Champ | Ce qu'il contient |
|---|---|
| `name` | Le nom du rôle, unique parmi les rôles ; un formulaire le liste dans ses `roles` |
| `description` | À quoi sert le rôle, affiché dans la liste des rôles |
| `groups` | Les groupes dont les membres reçoivent le rôle, chacun avec son préfixe : `local/operators`, `ldap/Domain Admins` |
| `users` | Les utilisateurs qui reçoivent le rôle, chacun avec son préfixe : `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | Ce que les utilisateurs du rôle peuvent faire, voir [Options de rôle](../role-options.html) |
| `credentials` | Les identifiants que les utilisateurs du rôle peuvent utiliser, sous forme d'expressions régulières sur le nom entier (depuis la 7.0.0) |
| `secretStores` | Les coffres de secrets que les utilisateurs du rôle peuvent lire en ligne, par nom (depuis la 7.0.0) |
| `runners` | Les runners sur lesquels les jobs du rôle peuvent s'exécuter, par nom (depuis la 7.0.0) |

Le rôle `default` n'accepte que `name`, `description` et `options`, sans l'option `admin` : un groupe, un utilisateur ou une limite y est refusé.

---

## Limites sur les identifiants, les coffres de secrets et les runners

Un utilisateur dont aucun rôle ne liste `credentials` peut utiliser tous les identifiants. Dès que l'un de ses rôles les liste, il peut utiliser ce qu'autorise l'un des rôles qui les listent, et le rôle `admin` n'est jamais limité ; `__self__` est la base de données propre à AnsibleForms. Un lancement qui a besoin d'un identifiant que les rôles n'autorisent pas est refusé avant la création du job. Quand les rôles listent `credentials` mais aucun `secretStores`, un secret lu directement dans une expression doit lui aussi correspondre à `credentials`, avec sa référence entière, comme `vault:secret/myapp/.*`. `secretStores` et `runners` se combinent entre rôles de la même façon : `runners` limite le `runner` du formulaire, ou le runner par défaut quand il n'en nomme aucun.
