---
layout: default
title: "Constantes"
parent: "Fichiers de formulaire"
nav_order: 3
redirect_from:
  - /config/constants.html
translated_from: 8fd8db19654800dd11e73ed66ca364f927b2d479
---

# Constantes
{: .no_toc }

Des valeurs que chaque formulaire peut réutiliser, sous controller_constants: dans git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les concepteurs : les constantes contiennent les valeurs que partagent de nombreux formulaires, l'adresse d'un serveur ou une liste de datacenters, écrites une fois et nommées dans n'importe quel formulaire.

---

## Les constantes dans un dépôt

Les constantes sont une map sous `controller_constants:`, lue depuis le dépôt qui a le type d'usage **Constantes**, un dépôt au plus.

```yaml
# constants/constants.yaml
controller_constants:
  SERVERX: 172.16.0.1          # $(SERVERX)
  VCENTER:
    fqdn: vcenter.demo.local   # $(VCENTER.fqdn)
    ip: 172.16.0.2
  DATACENTERS:
    - Amsterdam
    - Brussels
```

Le type d'usage **Constantes** se trouve sous **Designer** dans l'étape **Utilisation** d'un dépôt (voir [Les types d'usage](config-as-code.html#the-usage-types)). Tout fichier YAML du dépôt, de n'importe quel nom et dans n'importe quel dossier, qui donne `controller_constants:` au premier niveau contient des constantes : un seul fichier peut toutes les contenir, ou elles peuvent être réparties sur plusieurs, chaque constante n'étant donnée qu'une fois. Un dépôt qui n'en contient encore aucune reçoit les premières dans `constants/constants.yaml`.

La valeur d'une constante est libre : un texte, un nombre, un booléen, une liste ou une map, imbriqués aussi profondément que vous le souhaitez. Sa clé est son nom, unique parmi les clés du même niveau.

Sans dépôt pour elles, les constantes sont depuis la 7.9.0 des fichiers du dossier local [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH), dans le même format, et un **Pousser** dans le concepteur les déplace dans un dépôt (voir [Pousser un contenu local](designer.html#pushing-local-content)).

---

## Comment les formulaires les utilisent

Chaque formulaire a toutes les constantes, nommées comme on nomme un champ, dans un [espace réservé](../expressions/placeholders.html) : `$(SERVERX)`, ou une partie de l'une d'elles avec `$(VCENTER.fqdn)`.

```yaml
- name: server
  type: expression
  expression: "'$(SERVERX)'"
- name: datacenter
  type: enum
  expression: "$(DATACENTERS)"
- name: vcenter
  type: local_out
  expression: "'$(VCENTER.fqdn)'"
```

Un espace réservé entre dans une constante comme il entre dans un champ expression : `$(VCENTER)` donne toute la map (comme expression entière, seulement avec `runLocal: true`), `$(VCENTER.fqdn)` l'une de ses valeurs, `$(DATACENTERS[0])` le premier élément d'une liste. Une valeur des `varsFiles` du formulaire se nomme de la même façon : gardez donc leurs noms distincts de ceux des constantes.

Une constante n'est pas une extravar en soi : le playbook reçoit les champs du formulaire, pas ses constantes. Pour en transmettre une, donnez-la à un champ, comme le fait plus haut le champ `local_out` `vcenter` (voir [Expressions locales](../expressions/local.html)). Un job enregistré ne garde jamais une constante, et lit celle du moment. Il en va de même pour une relance avec changements, ou sous la validation au lancement `enforce` ; toute autre relance, [à l'identique](../launch-validation/relaunching.html#two-kinds-of-relaunch), envoie de nouveau les valeurs de la première exécution.

---

## Les modifier dans le concepteur

La section **Constantes** du concepteur modifie les constantes, avec l'[option de rôle](role-options.html) `allowFormDesign` ; sans elle, elles sont en lecture seule. Son explorateur de fichiers liste les fichiers qui donnent `controller_constants:`, où **Nouveau dossier** et **Nouveau fichier** en ajoutent un et le × rouge d'une ligne en supprime un. Le fichier ouvert s'affiche dans trois onglets :

| Onglet | Ce qu'il montre |
|---|---|
| **Visuel** | Les constantes sous forme d'arborescence : **Ajouter une constante**, une clé montée ou descendue, placée sous la clé du dessus ou sortie de sous sa clé. **Ajouter une sous-clé** se trouve dans **Modifier les constantes** de la barre d'outils |
| **YAML** | Le fichier tel qu'il est, ses commentaires gardés, avec sa seule clé de premier niveau `controller_constants:` |
| **Aperçu** | Chaque constante avec sa référence, `$(NAME)`, à copier, et les formulaires qui l'utilisent |

**Enregistrer** écrit le fichier, et avec un dépôt la modification attend son **Pousser**, comme tout enregistrement du concepteur (voir [Concepteur et push](designer.html)). Dans la section Formulaires, **Insérer une constante** dans la barre d'outils place la référence d'une constante au curseur du YAML.
