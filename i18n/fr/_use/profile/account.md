---
layout: default
title: "Compte et mot de passe"
parent: "Votre profil"
nav_order: 1
redirect_from:
  - /profile/password.html
translated_from: ab3c7e87b08637f36762e4741aa481ed45ae19be
---

# Compte et mot de passe
{: .no_toc }

Sous quel nom vous êtes connecté, et comment changer le mot de passe d'un compte local
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour chaque utilisateur : les vues **Compte** et **Mot de passe** de votre [profil](./).

---

## Compte

La vue Compte montre sous quel nom vous êtes connecté et ce qui détermine vos accès. Depuis la 7.12.0, elle a trois onglets, chacun un tableau comme sa liste sous **Paramètres > Accès**, qui ne montre que vous :

- **Utilisateur** : votre ligne de la liste des utilisateurs, avec votre nom d'utilisateur, sa source (un compte local, LDAP, Microsoft Entra ID ou OpenID Connect), votre adresse mail et votre dernière connexion. Un clic dessus ouvre votre propre page, où vous changez votre description et, pour un compte local, l'adresse à laquelle AnsibleForms vous envoie ses mails. L'adresse mail d'un compte LDAP, Entra ID ou OpenID Connect vient de son annuaire à chaque connexion.
- **Groupes** : les groupes qui viennent avec votre connexion, comme `local/admins` ou `ldap/Domain Admins`.
- **Rôles** : les [rôles](../repositories/roles.html) qui correspondent à ces groupes et à votre utilisateur. Ils déterminent les formulaires que vous voyez et les options dont vous disposez.

Chaque onglet a sa propre adresse (`/profile/account/groups`, `/profile/account/roles`) et sa propre recherche, ses colonnes et son export, comme toute liste. Avant la 7.12.0, la vue était une carte de lignes.

---

## Mot de passe

Saisissez votre mot de passe actuel et deux fois le nouveau, puis cliquez sur **Changer le mot de passe**. Cela met fin à toutes vos sessions : vous vous reconnectez donc avec le nouveau mot de passe.

Les comptes LDAP, Entra ID et OpenID Connect changent plutôt leur mot de passe auprès de ce fournisseur.
