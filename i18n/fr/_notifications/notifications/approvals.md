---
layout: default
title: Demandes d'approbation
nav_order: 4
translated_from: 31b667454aa68727a0ae909452ee407818919c83
---

# Demandes d'approbation
{: .no_toc }

Demander une approbation par mail ou canal, et décider depuis le message
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Qui est sollicité

Quand un job atteint un [point d'approbation](../forms/approval.html), il attend et la demande de l'approbation part :

- `notifications` : les adresses mail qui reçoivent le mail d'approbation ;
- `channels` : les [canaux de notification](../notification-channels.html) qui reçoivent le message d'approbation, Slack, Microsoft Teams, Telegram ou un webhook. Un canal mail de la liste envoie le mail d'approbation par ce serveur au lieu du serveur par défaut.

```yaml
approval:
  title: Production database change
  message: Change $(db_name) on $(environment)
  notifications:
    - dba-team@example.com
  channels:
    - dba-teams
    - dba-slack
  roles:
    - dba
```

Avec des [étapes](../forms/approval.html#approvers-and-stages), chaque étape envoie sa propre demande à son début, titrée avec l'étape (« Titre : DBAs (étape 2 sur 2) »). Une étape peut nommer ses propres `notifications` et `channels` ; sans eux, elle utilise ceux de l'approbation.

---

## Liens Approuver et Rejeter

Depuis 7.12.0 la demande a trois boutons, **Approuver**, **Rejeter** et **Ouvrir le job** : sur la carte Teams, sur le message Slack, dans le mail, et comme liens dans le texte Telegram. Un webhook reçoit les deux premiers comme `{{approveLink}}` et `{{rejectLink}}`.

**Approuver** et **Rejeter** ouvrent la boîte de revue du job avec ce choix rempli, après une connexion si besoin (authentification unique aussi) :

```text
https://af.example.com/jobs/42?decide=approve&round=89c33307-...
```

Un lien ne décide rien seul : l'approbateur clique encore le choix dans la boîte, vérifié comme tout autre vote, donc un scanner de mail qui l'ouvre ne change rien. Un lien d'une étape terminée dit que l'approbation est déjà décidée, et qui ne peut pas décider en est informé. Sans **URL racine publique** (**Système > Général**, onglet **Serveur**, voir [Reverse proxy](../production/reverse-proxy.html)), les messages n'ont pas de liens.

---

## Une fois une étape décidée

Depuis 7.12.0 les canaux apprennent comment elle s'est terminée :

| Canal | Ce qu'il reçoit |
|---|---|
| Microsoft Teams, Slack | Un court suivi quand l'étape se termine : « Job 42: approved by maria at 10:42 », ou rejeté, expiré, abandonné, supprimé |
| Telegram | Son message modifié à chaque vote, avec qui a voté et quand, et sans ses liens Approuver et Rejeter une fois l'étape terminée |
| Mail, webhook | Rien de plus |

Les heures sont dans le fuseau de l'application (**Paramètres > Apparence > Valeurs par défaut**). Un suivi arrive une fois par étape, quel que soit le nombre de votants. Le vote d'un délégué dit pour qui : « approved by john, for ldap/maria » (voir [Délégation](../forms/approval.html#delegation)).
