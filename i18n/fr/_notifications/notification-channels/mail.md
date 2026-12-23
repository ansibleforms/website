---
layout: default
title: "Mail"
parent: "Canaux"
nav_order: 1
translated_from: a49cc61a5d7bcb893b5236725a1d13ae0862dbd7
---

# Mail
{: .no_toc }

Le mail via un serveur SMTP, et le serveur mail par défaut
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## À quoi il sert

Un canal mail est un serveur mail par lequel AnsibleForms envoie : les demandes d'approbation qu'un formulaire demande, ses notifications de jobs, et les mails de l'application elle-même. Ce peut être un serveur SMTP, ou Microsoft 365 depuis la 7.6.0, décrit dans [Microsoft 365](microsoft-365.html). Vous pouvez en garder plusieurs, par exemple un par service, et un formulaire en choisit un en le nommant dans `channels:`. Un formulaire qui ne nomme aucun canal mail envoie ses mails par celui **par défaut**.

---

## Ce qu'il faut d'abord

L'adresse et le port du serveur mail, s'il utilise TLS, et le compte avec lequel il se connecte, s'il y en a un. Dans AnsibleForms, tout cela va dans un identifiant : sous [Connexions > Identifiants](../credentials.html), créez un identifiant **smtp** contenant le **Serveur mail**, le **Port mail**, **Utiliser TLS** et l'accès. Un relais qui accepte du mail sans accès reçoit un identifiant smtp avec **Sans connexion** : seulement le serveur, le port et TLS, sans utilisateur ni mot de passe.

---

## L'ajouter

Sous **Connexions > Notifications**, **Ajouter un canal de notification**, donnez-lui un nom comme `mail-ops`, et choisissez le type **Mail**. Deux étapes suivent :

- **Identifiants** : l'**Identifiant** que vous avez créé, celui en smtp, ou un identifiant Microsoft Entra ID pour envoyer via Microsoft 365. Avec Entra ID, **Envoyer par** apparaît aussi ; voir [Microsoft 365](microsoft-365.html).
- **Expéditeur** : **Expéditeur mail**, l'adresse dont les destinataires voient venir le mail, comme `ansibleforms@example.com`.

Le premier canal mail devient celui par défaut.

---

## Le canal mail par défaut

Un seul canal mail à la fois est celui par défaut, marqué d'une pastille **Par défaut** dans la liste. **Définir par défaut** dans le menu d'une ligne le déplace vers un autre canal, tout comme l'interrupteur **Par défaut** de l'onglet **Détails** de la page d'un canal.

Depuis la 7.6.0, l'application n'envoie aucun mail tant qu'aucun canal mail n'est celui par défaut, ou tant que celui par défaut est désactivé ; seul un formulaire qui nomme son propre canal mail envoie encore par celui-là. Avant la 7.6.0, les paramètres mail se trouvaient sur la page des paramètres ; la mise à jour les a transformés en un canal mail par défaut nommé `default`, avec un nouvel identifiant smtp `mail-login` pour son accès.

---

## Les anciens canaux avec leur propre serveur

Un canal créé avant que les identifiants contiennent un serveur garde sur sa page son propre **Serveur mail**, **Port mail** et **Utiliser TLS**, et se connecte avec l'accès de son identifiant. Un canal sans aucun identifiant est un relais : il envoie sans accès par le serveur de sa page. Dès qu'un canal nomme un identifiant qui a un serveur, le serveur saisi sur le canal est oublié.

---

## Ce qu'il envoie

Une demande d'approbation est un mail avec le titre et le message du formulaire et, depuis la 7.12.0, trois boutons : **Approuver**, **Rejeter** et **Ouvrir la tâche**. Approuver et Rejeter ouvrent la revue du job dans AnsibleForms avec ce choix prêt ; l'approbateur confirme encore là-bas. Une notification de job est un mail avec son titre, son texte et un bouton vers le job ; quand un job se termine, le texte est la sortie du job. Tant que l'**URL racine publique** (**Système > Général**, onglet **Serveur**) est vide, aucun des deux n'est envoyé et le journal le dit, bien qu'**Envoyer un test** fonctionne.

---

## En code

Dans un dépôt ou dans le seed de configuration, un canal mail nomme son identifiant :

```yaml
controller_notifications:
  - name: mail-ops
    type: mail
    credential: smtp-login
    from_address: ansibleforms@example.com
    is_active: true          # le canal mail par défaut
```

Dans le [seed de configuration](../seed/), la même entrée va sous `notifications:` (`notification_channels:` avant la 7.8.0, toujours lu mais obsolète) ; les anciennes clés `mail_*` sous `settings:` fonctionnent toujours mais sont obsolètes elles aussi. Voir [En code](../notifications/as-code.html).

---

## Tester

**Envoyer un test** demande une adresse et y envoie un mail de test par le canal tel qu'il est enregistré. Cela fonctionne sur un canal désactivé, et en cas d'échec, la boîte de dialogue dit pourquoi.
