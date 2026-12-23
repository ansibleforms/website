---
layout: default
title: "Còpies de seguretat i una clau perduda"
parent: "Claus de xifratge"
nav_order: 3
translated_from: 4c5560ee1fa13372ed6f357101c4e3fcb592e37f
---

# Còpies de seguretat i una clau perduda
{: .no_toc }

Restaurar en un altre amfitrió, o començar de nou sense la clau antiga
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: una còpia de seguretat conté els secrets desats xifrats, i mai la clau que necessiten.

---

## Què necessita una còpia de seguretat

Una còpia de seguretat deixa fora `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` i `ACCESS_TOKEN_SECRET` expressament: qui trobi la còpia no en pot llegir els secrets. Guarda amb cada còpia, en un altre lloc, la clau que es feia servir quan es va fer. Vegeu [Còpies de seguretat](../../production/backups.html).

---

## Restaurar-la

El que cal definir depèn de la clau del servidor on restaures:

| El servidor té | Què cal fer |
|---|---|
| La clau amb què es va fer la còpia | Res més: restaura-la |
| Una altra clau, com ara en un amfitrió nou o si la clau ha canviat des de llavors | Restaura-la, defineix `ENCRYPTION_SECRET_PREVIOUS` amb la clau de la còpia i reinicia: els secrets restaurats es [tornen a xifrar](changing.html) amb la clau del servidor |

Fins a aquest reinici, tot el que fa servir un secret desat no pot iniciar sessió.

---

## Quan s'ha perdut la clau

Res no pot recuperar els secrets desats: ni AnsibleForms, ni una còpia de seguretat. Mira primer als llocs on n'hi pot haver una còpia:

- El `Secret` al clúster. El que ha generat el chart de Helm sobreviu a `helm uninstall`.
- El fitxer d'entorn de l'aplicació, i les còpies de seguretat d'aquest amfitrió.
- Un contenidor que encara s'executa, o un d'aturat: `docker inspect <container>` en mostra les variables.

Sense la clau, el servidor es nega a arrencar, ja que no pot llegir el que hi ha desat. Per continuar sense els secrets antics:

1. Atura el servidor, i fes una còpia de la base de dades.
2. Defineix un `ENCRYPTION_SECRET` nou, i aquesta vegada guarda'n una còpia.
3. Treu la marca de la clau antiga de la base de dades:

   ```sql
   UPDATE AnsibleForms.settings SET encryption_check = NULL;
   ```

4. Inicia el servidor. Els secrets desats encara hi són, però són il·legibles.
5. Torna a introduir cada secret: les credencials, les adreces dels webhooks, i la clau d'API de l'assistent de xat quan no és una credencial.

{: .warning }
> Fes això només quan la clau s'ha perdut de debò. Si la trobes més tard, només es podrà llegir amb ella la còpia de la base de dades del pas 1.

Els usuaris locals inicien sessió com abans. Els secrets guardats al [config seed](../../seed/) tornen en arrencar, i els d'un [repositori](../../repositories/config-as-code.html) amb el seu proper pull.
