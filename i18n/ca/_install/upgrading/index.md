---
layout: default
title: "Actualització"
nav_order: 3
has_children: true
has_toc: false
permalink: /upgrading/
translated_from: 340923d9908e6789983cba2eb45ec50bc5016499
---

# Actualització
{: .no_toc }

Porta AnsibleForms a una versió més nova
{: .fs-6 .fw-300 }

---

Per als administradors d'una instància en marxa: passa a una versió més nova, amb el mateix mètode amb què la vas instal·lar.

---

## En aquesta secció

El procediment d'actualització depèn de com vas instal·lar AnsibleForms. Cada mètode es descriu a la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| [Actualitzar a la v7](../upgrade-7.html) | Què cal canviar mentre encara ets a la 6.5, abans de passar a la 7 |
| [Amb l'instal·lador](../installation/installer.html#upgrade) | `ansibleforms-installer upgrade`, per a una instal·lació que ha fet l'instal·lador o de la qual pot prendre el control: còpia de seguretat, notes de la versió i tornada enrere |
| [Docker](docker.html) | Baixa la imatge nova i torna a crear el contenidor amb la mateixa configuració |
| [Docker Compose](docker-compose.html) | Baixa la imatge nova i reinicia el projecte de docker-compose |
| [Des del codi font](from-source.html) | Baixa el codi nou, torna'l a compilar i reinicia l'aplicació |
| [Kubernetes](kubernetes.html) | Actualitza el repositori del chart i executa `helm upgrade` amb els teus valors |

{: .note }
> **Primer, una còpia de seguretat** Fes una còpia de seguretat abans d'actualitzar (**Configuració → Còpies de seguretat**). L'esquema de la base de dades s'actualitza en el primer inici de la versió nova, així que la còpia de seguretat és el teu punt de retorn si alguna cosa va malament. Des de la 7.3.0 el worker també en fa una ell mateix abans d'actualitzar des d'una versió anterior, amb el nom de la versió, tret que [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP) sigui `0`.

La versió que reps depèn de l'etiqueta d'imatge que executes: `latest` segueix la versió major més nova, mentre que una etiqueta com ara `7` es queda en aquella versió major. Totes les etiquetes es llisten a [Etiquetes d'imatge](../installation/#image-tags).

---

## De la 7.13 a la 7.14

La 7.14.0 agrupa els ajustos segons per a què serveixen, i uns quants han desaparegut o es llegeixen d'una altra manera. Comprova això després de l'actualització, sigui quin sigui el mètode:

* **Ajustos que han canviat de lloc**: els ajustos de les tasques tenen una pàgina pròpia, **Configuració > Sistema > Tasques**, i els de l'inici de sessió, els tokens, HTTPS, les capçaleres i les expressions són a **Configuració > Sistema > Seguretat**. **SSH**, **Assistent de xat** i **MCP** han passat de **Connexions** a **Sistema**. Els seus valors es queden com estan
* **El nivell de registre de la consola**: la consola segueix [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL). Si `LOG_CONSOLE_LEVEL` (`notice` quan no està definit) era diferent, `docker logs` i `kubectl logs` mostren més o menys línies que abans
* **El filtre de la sortida de les tasques**: el seu valor per defecte és la paraula `low`, ja no el text `[low]`. Un valor que hagis definit tu es manté (vegeu [Seguir una tasca](../jobs/following.html#follow-a-job))
* **La cerca del registre del servidor**: busca el text que escrius, ja no una expressió regular

Quatre variables ja no es llegeixen. Treu-les de l'entorn: una que encara estigui definida s'anomena al registre en arrencar, i una al `controller_general:` d'un repositori s'ignora i s'anomena a la sortida del pull:

| Variable | Què val ara |
|---|---|
| `LOG_CONSOLE_LEVEL` | `LOG_LEVEL` és també el nivell de la consola |
| `JOBS_LIST_SIZE` | La llista de tasques mostra totes les tasques, per pàgines |
| `LOG_VIEW_LINES` | El registre del servidor mostra totes les línies, per pàgines |
| `RTE_FILES_MAX_MB` | Les carpetes que s'envien a un runner no tenen límit de mida |

Les adreces antigues de les pàgines que han canviat de lloc no es troben, i no redirigeixen. Canvia els marcadors i els enllaços que les fan servir:

| Fins a la 7.13 | Des de la 7.14.0 |
|---|---|
| `/settings/general/authentication` | `/settings/security` |
| `/settings/general/security` | `/settings/security`, o `/settings/jobs` per a la validació del llançament, les extravars que cal emmascarar i els camps de l'usuari |
| `/settings/general/jobs` | `/settings/jobs`, o `/settings/general/folders` per a les carpetes |
| `/settings/environment` | `/settings/labels` |
| `/observability/resources` | `/observability/compute`, `/observability/memory`, `/observability/network` i `/observability/storage` |
| `/observability/summary/<tab>` | `/observability/jobs/<tab>` |

---

## Tornar a una versió anterior

Una versió anterior s'inicia amb una base de dades que ha actualitzat una de més nova, i pot semblar que està bé, però ja no troba tot el que l'actualització ha mogut. El que restaures depèn de la versió a la qual tornes:

| Tornar a | Què cal restaurar | Per què |
|---|---|---|
| 7.11.0 o més nova | Res | Aquestes versions llegeixen la mateixa base de dades i els mateixos fitxers |
| 7.8.0 a 7.10.x | El `config.yaml` de la còpia de seguretat, o la còpia sencera | Els rols van passar de `config.yaml` a una carpeta pròpia a la 7.11.0, i les categories i les constants a la 7.9.0. Sense ells no hi ha formularis, i no s'executa cap tasca |
| 7.7.x o anterior | La còpia sencera | La 7.8.0 també va canviar com desa el seu moment una programació d'una sola vegada, i la 7.6.0 va canviar el nom d'una columna de la configuració |
| 6.5 | La còpia sencera | Les connexions AWX, la configuració del correu i les definicions de fonts de dades s'han mogut o ja no hi són, i la 6.5 mostra la seva pàgina de l'esquema en lloc dels formularis |

Fes servir una còpia de seguretat feta **abans** de l'actualització: la teva, o la que fa el mateix AnsibleForms abans d'actualitzar la base de dades, des de la 7.3.0, amb la descripció *Before the upgrade to* i la versió nova. Des de la 7.15.0 la retenció de còpies acaba eliminant aquesta última, així que descarrega-la si la pots necessitar més endavant. Una de feta amb la versió nova conté un `config.yaml` buit. Tot el que es va desar després de la còpia, tasques incloses, es perd amb una restauració sencera.

Tres coses valen per a tots els mètodes:

* **Buida primer la base de dades**, i després carrega la còpia de seguretat: si no, les taules que només té la versió més nova s'hi quedarien, i confondrien la pròxima actualització
* **Suprimeix la carpeta `roles`** un cop hagi tornat `config.yaml`, quan baixes de la 7.11.0, i per sota de la 7.9.0 també `categories` i `constants`, mai a la 7.9 ni a la 7.10, que les fan servir: la versió anterior ignora el que suprimeixes, però la pròxima actualització les faria servir en lloc del teu `config.yaml`
* **Mantén MySQL a la 9.7** si l'actualització l'hi va passar: MySQL 8.4 es nega a arrencar amb els fitxers de la 9.7, mentre que les versions anteriors d'AnsibleForms funcionen amb la 9.7

Els passos de cada mètode són a **Tornar enrere** a la seva pàgina: [Docker Compose](docker-compose.html#roll-back), [Docker](docker.html#roll-back), [Des del codi font](from-source.html#roll-back) i [Kubernetes](kubernetes.html#roll-back). L'[instal·lador](../installation/installer.html#load-a-backup-by-hand) ofereix la seva pròpia tornada enrere quan la versió nova no respon, que restaura la base de dades i, des de l'instal·lador 7.14.0, el `config.yaml` d'una versió anterior a la 7.11.0. Una base de dades externa a Kubernetes l'has de restaurar tu.
