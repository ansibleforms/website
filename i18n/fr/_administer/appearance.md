---
layout: default
title: "Apparence"
nav_order: 2
redirect_from:
  - /appearance/defaults.html
  - /appearance/name.html
  - /appearance/logo.html
  - /appearance/icon.html
  - /appearance/links.html
  - /appearance/labels.html
  - /appearance/environment.html
permalink: /appearance.html
translated_from: 3fcf2a4084f5ac1b4f8cefcccd8b07225ca84afa
---

# Apparence
{: .no_toc }

Les valeurs par défaut, le nom, le logo, l'icône du navigateur, les liens de l'en-tête et les étiquettes à côté du logo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : donnez à l'instance votre image, dans **Paramètres > Apparence**, avec l'option de rôle `showSettings`. L'option de rôle `showAppearanceSettings` seule ouvre aussi ces pages, annonces comprises, sans le reste des paramètres.

Les pages de ce groupe sont **Valeurs par défaut**, **Image de marque**, **Liens**, **Étiquettes** et **Annonces** ; les annonces ont leur propre page, [Annonces](announcements.html). Depuis la 7.12.0, **Image de marque** réunit le nom, le logo et l'icône dans trois onglets, **Nom**, **Logo** et **Icône** ; auparavant, chacun avait sa propre page. Une valeur par défaut, un nom, un lien ou une étiquette enregistrés s'affichent immédiatement dans tous les navigateurs ouverts.

Ces paramètres peuvent aussi être conservés dans le [seed de configuration](seed/) ou dans un dépôt, sous forme de [configuration en tant que code](repositories/config-as-code.html). Un champ que déclare le seed est en lecture seule sur sa page.

---

## Valeurs par défaut

**Valeurs par défaut** définit l'apparence de l'application pour un utilisateur qui n'a pas fait son propre choix dans ses [préférences](profile/preferences.html) ; le choix propre d'un utilisateur l'emporte toujours :

| Champ | Choix | Sans choix |
|---|---|---|
| **Thème par défaut** | Suivre le navigateur, Clair, Sombre ou Couleur, avec l'une des 12 couleurs pour Couleur | Suivre le navigateur (Clair jusqu'à la 7.2) |
| **Langue par défaut** | Les langues de l'application, conservée dans [`DEFAULT_LANGUAGE`](customization/server.html#env_DEFAULT_LANGUAGE) | Anglais |
| **Vue des formulaires par défaut** | Tuiles ou Liste, pour la page des formulaires | Tuiles |
| **Largeur du menu par défaut** | De 16 à 32 rem, pour les menus de gauche | 21 rem |
| **Fuseau horaire par défaut** | UTC, le navigateur de chaque utilisateur, ou n'importe quel fuseau par son nom | UTC |
| **Format de date par défaut** | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` ou `DD.MM.YYYY`, affiché avec la date du jour | `YYYY-MM-DD` |

La langue est une variable d'environnement et s'applique sans redémarrage. Avec [`ALLOW_ENV_EDIT`](customization/configuration.html#env_ALLOW_ENV_EDIT) à `0`, la page l'affiche en lecture seule.

La largeur du menu est celle des menus de gauche des utilisateurs qui n'ont pas réglé la leur, en glissant un bord ou dans leurs [préférences](profile/preferences.html).

Depuis la 7.11.0, la page est répartie dans les onglets des préférences du profil : **Thème** d'abord, puis les autres dans l'ordre alphabétique de leur titre dans la langue de l'utilisateur, en français **Date et heure** (fuseau horaire et format de date, avec un aperçu de l'heure actuelle), **Disposition** (vue des formulaires et largeur du menu) et **Langue**. Sa zone de recherche liste les résultats sous le nom de chaque onglet.

### Suivre le navigateur

Depuis la 7.3.0, **Suivre le navigateur** montre à chaque utilisateur le thème clair ou sombre que demande son navigateur, et change avec lui.

C'est la valeur par défaut quand aucun thème par défaut n'est choisi, si bien qu'une nouvelle installation suit le navigateur. Survoler l'une des couleurs de **Couleur** donne un aperçu de l'application dans cette couleur ; le thème que vous aviez revient quand le pointeur s'éloigne, et rien n'est conservé avant **Enregistrer**.

---

## Nom

**Image de marque > Nom** contient le **Nom de l'application**, affiché dans l'onglet du navigateur et sur la page de connexion. Vide, l'onglet du navigateur affiche `AnsibleForms` et la page de connexion n'affiche aucun nom.

---

## Logo

**Image de marque > Logo** remplace le logo d'AnsibleForms dans l'en-tête par votre propre image, affichée dans tous les thèmes :

| Règle | Valeur |
|---|---|
| Types | PNG, JPEG, WEBP, GIF et SVG |
| Taille maximale du fichier | 900 Ko |
| Taille dans l'en-tête | Au plus 200 × 33 px, proportions conservées |

Choisissez un fichier, regardez son aperçu sous **Nouveau logo**, puis cliquez sur **Téléverser**. **Logo actuel** montre le logo utilisé et la taille à laquelle l'en-tête l'affiche. **Supprimer le logo personnalisé** rétablit le logo par défaut, qui suit le thème.

---

## Icône

**Image de marque > Icône** remplace l'icône d'AnsibleForms dans l'onglet du navigateur et dans les favoris :

| Règle | Valeur |
|---|---|
| Types | PNG, ICO, SVG, WEBP, GIF et JPEG |
| Taille maximale du fichier | 256 Ko |
| Meilleur résultat | Une image carrée d'au moins 64 × 64 px, ou un SVG |

Choisissez un fichier, regardez son aperçu sous **Nouvelle icône**, puis cliquez sur **Téléverser** ; **Supprimer l'icône personnalisée** rétablit l'icône par défaut.

---

## Liens

**Liens** définit les liens de l'en-tête, pour chaque utilisateur connecté, dans deux onglets.

**Intégrés** contient l'interrupteur **Designer**, conservé dans [`SHOW_DESIGNER`](customization/features.html#env_SHOW_DESIGNER) et appliqué sans redémarrage. Désactivé, le designer disparaît pour tout le monde : son lien, sa page et son API.

Depuis la 7.14.0, elle a aussi l'interrupteur **Observabilité**, conservé dans [`SHOW_OBSERVABILITY`](customization/features.html#env_SHOW_OBSERVABILITY), activé par défaut et appliqué lui aussi sans redémarrage. Une fois désactivé :

- Les [pages d'observabilité](observability/) disparaissent pour tout le monde, admins compris, et leurs adresses sont introuvables.
- Le [journal d'audit](observability/audit-log.html) et le [journal du serveur](production/logs.html) restent pour ceux qui peuvent les lire, et le lien de l'en-tête s'appelle **Journaux**.
- Rien n'est ajouté à l'historique que gardent ces pages. Ce qui était conservé avant est supprimé au bout de 90 jours.
- L'API continue de répondre à ceux qui ont l'option de rôle.

**Personnalisés** contient vos propres liens, comme un wiki, un runbook ou un portail de support. **Ajouter un lien** ajoute une ligne avec ces champs :

| Champ | Signification |
|---|---|
| **Icône** | L'icône avant le libellé, choisie dans une liste |
| **Libellé** | Le texte du lien, 30 caractères au maximum |
| **Adresse** | Un site (`https://…`) ou une page de l'application (`/forms/all`) |
| **Nouvel onglet** | Ouvre le lien dans un nouvel onglet du navigateur |

Les boutons d'une ligne la déplacent : **→** place le lien dans le lien du dessus, qui s'ouvre alors comme un menu dans l'en-tête, **←** le ressort dans l'en-tête, et les flèches haut et bas le déplacent (un menu avec les liens qu'il contient). Un menu n'a pas besoin d'adresse propre.

L'en-tête contient au plus 5 de vos liens après les liens intégrés, et au plus 10 dans chaque menu.

---

## Étiquettes

Des étiquettes à côté du logo indiquent de quelle instance il s'agit, comme PRODUCTION ou EU.

### La liste des étiquettes

Depuis la 7.3.0, **Paramètres > Apparence > Étiquettes** contient plusieurs étiquettes à côté du logo de l'en-tête, comme PRODUCTION et EU :

| Colonne | Signification |
|---|---|
| **Activée** | Si l'étiquette s'affiche à côté du logo et sur la page de connexion |
| **Étiquette** | Son texte, affiché sous la forme de la pastille colorée que montre l'en-tête |

Les lignes suivent l'ordre de l'en-tête. Un clic sur une ligne, ou **Modifier** dans le menu de sa ligne, ouvre la page de l'étiquette ; le menu de la ligne propose aussi **Activer** ou **Désactiver**, selon le cas, **Monter** et **Descendre** pour changer l'ordre, et **Supprimer**.

L'en-tête et la page de connexion affichent les étiquettes activées dans leur ordre. Au-delà de trois, un **+N** gris regroupe les autres dans son infobulle, et un téléphone affiche la première étiquette et le **+N**. Une étiquette enregistrée s'affiche immédiatement dans tous les navigateurs ouverts.

### Ajouter une étiquette

**Ajouter une étiquette** ouvre une boîte de dialogue avec les deux champs de l'étiquette, tous deux obligatoires :

| Champ | Signification |
|---|---|
| **Étiquette** | Le texte de l'étiquette, comme PRODUCTION, 40 caractères au maximum |
| **Couleur** | Bleu, vert, ambre, orange, rouge ou gris, sous forme de pastilles rondes ; rouge au départ |

Un aperçu montre l'en-tête avec toutes les étiquettes activées et la nouvelle au fil de la saisie. Une nouvelle étiquette est activée et vient après les autres. Sa page a un seul onglet, **Détails**, avec les mêmes champs, son **Ordre** parmi les étiquettes (la plus petite valeur en premier), l'interrupteur **Activée** et l'aperçu, tous écrits par **Enregistrer**.

### L'étiquette d'environnement de la 7.2

Jusqu'à la 7.2, **Paramètres > Apparence > Environnement** définissait une seule étiquette à côté du logo.

Avec une seule étiquette, PRODUCTION EU et PRODUCTION US s'affichent toutes deux PRODUCTION quand plusieurs instances sont ouvertes côte à côte. Depuis la 7.3.0, la mise à jour fait de cette étiquette la première de la liste, avec son texte, sa couleur et le fait qu'elle s'affichait ou non, et, jusqu'à la 7.13, l'ancienne adresse **Environnement** ouvre la liste.

### Les étiquettes dans le seed de configuration

Depuis la 7.3.0, le [seed de configuration](seed/) déclare les étiquettes dans sa section `labels`, chacune avec son texte et, en option, sa couleur :

```yaml
labels:
  items:
    - name: PRODUCTION
      color: red
    - name: EU
      color: blue
      enabled: true
      position: 2
```

`color` vaut `blue`, `green`, `amber`, `orange`, `red` ou `grey`, et `position` les ordonne, la plus basse en premier. Une étiquette déclarée dans le seed est en lecture seule sur sa page, comme tout [objet géré](seed/managed-objects.html).
