---
layout: default
title: "Còpies de seguretat"
nav_order: 6
redirect_from:
  - /production/backups-and-logs.html
translated_from: bcdd491ac62c7e80be847814314e9cb0d815c764
---

# Còpies de seguretat
{: .no_toc }

Còpies nocturnes, què contenen, restauracions, i què més cal conservar
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Què has de copiar

La còpia de seguretat nocturna cobreix la base de dades i els fitxers locals del Dissenyador. La resta l'has de copiar tu:

| Què | A la còpia nocturna | Què cal fer |
|---|---|---|
| La base de dades | Sí | Res |
| Els formularis, rols, categories, constants, workflows, fitxers de variables i inventaris locals | Sí | Res |
| El fitxer d'entorn de les pàgines de configuració, `.env` | Sí, sense els seus secrets mestres | Desa els secrets, com s'explica a sota |
| `ENCRYPTION_SECRET` i `ACCESS_TOKEN_SECRET` | Mai, per disseny | Desa'ls al teu gestor de secrets: sense el secret de xifratge, les credencials d'una còpia de seguretat no es poden llegir |
| Les mateixes còpies de seguretat | No: són al mateix volum que la instància | Copia [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) a un altre amfitrió, o [baixa-les](#download-and-import) |
| Els playbooks locals, les pujades, els certificats i els registres | No | Fes una còpia de seguretat de la [carpeta persistent](../how-it-works.html#in-the-persistent-folder), o desa els playbooks en un repositori |
| La clau SSH i els amfitrions coneguts | No | Fes una còpia de seguretat de la carpeta `.ssh` de [`HOME_PATH`](../customization/paths.html#env_HOME_PATH) |
| Els clons dels repositoris git | No: es poden tornar a clonar | Fes **Push** del que hi està pendent, perquè un canvi sense push només és al clon |

Amb el projecte Docker Compose, una còpia de tota la carpeta `data/` conté tots els fitxers, incloses la clau SSH, les funcions personalitzades i els rols i les col·leccions d'Ansible.

---

## Còpies nocturnes

AnsibleForms fa una còpia de seguretat de si mateix cada nit a mitjanit, a la zona horària de [`LOG_TZ`](../customization/logging.html#env_LOG_TZ) (UTC per defecte). Des de la 7.8.0 és el procés del sistema **Copiar la base de dades**, l'hora del qual un administrador canvia a **Tasques > Sistema** ([`NIGHTLY_BACKUP_CRON`](../customization/system-tasks.html#env_NIGHTLY_BACKUP_CRON)); vegeu [Processos del sistema](../jobs/system-tasks.html). Aquests ajustos la controlen:

| Variable | Predeterminat | Significat |
|----------|---------|---------|
| [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) | `%PERSISTENT_FOLDER%/backups` | On s'escriuen les còpies de seguretat, cadascuna en una carpeta amb marca de temps |
| [`NIGHTLY_BACKUP_RETENTION`](../customization/retention.html#env_NIGHTLY_BACKUP_RETENTION) | `30` | Quantes còpies automàtiques es conserven, les nocturnes i les d'abans d'una actualització; `0` les conserva totes; fins a la 7.5 el valor per defecte era `7` |
| [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) | `mariadb-dump --ssl-verify-server-cert=OFF` | L'ordre que bolca la base de dades |
| [`MYSQL_COMMAND`](../customization/retention.html#env_MYSQL_COMMAND) | `mariadb --ssl-verify-server-cert=OFF` | L'ordre que reprodueix un bolcat en restaurar |
| [`BACKUP_COMMAND_TIMEOUT_SECONDS`](../customization/retention.html#env_BACKUP_COMMAND_TIMEOUT_SECONDS) | `3600` | Quant de temps poden durar el bolcat i la restauració |

Els usuaris amb l'opció de rol `allowBackupOps` també poden fer una còpia de seguretat en qualsevol moment amb **Crea una còpia de seguretat** a la pàgina **Còpies de seguretat**. La retenció només elimina aquestes còpies automàtiques, i només hi compten les còpies amb un bolcat utilitzable, de manera que una sèrie de nits fallides mai no fa fora l'última còpia bona.

Abans que una actualització canviï la base de dades, el worker fa primer una còpia de seguretat normal, una per versió, anomenada *Before the upgrade to &lt;version&gt;*. Es mostra a la pàgina **Còpies de seguretat**. Des de la 7.15.0 la retenció la compta i l'elimina juntament amb les nocturnes; abans no s'eliminava mai. Si falla (no hi ha eina de bolcat, no es pot escriure a `BACKUP_PATH`), l'actualització s'atura i n'explica el motiu, de manera que l'aplicació mai no arrenca sobre una base de dades a mig actualitzar. [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP)`=0` actualitza sense còpia de seguretat.

Les ordres poden ser embolcalls com ara `docker exec <container> mysqldump`, si la seva primera paraula existeix localment. Des de la 7.3.0 s'executen sense shell: les cometes i `$NAME` de l'entorn de l'ordre funcionen, però `;`, `|`, `&&`, `>` i `<` es rebutgen.

---

## Permisos de la base de dades

El bolcat s'executa com a [`DB_USER`](../customization/server.html#env_DB_USER), i no necessita més permisos que els que necessita la mateixa aplicació:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

El bolcat es fa amb `--no-tablespaces`, de manera que no cal el permís `PROCESS` de tot el servidor, i omet les taules que descriuen els processos en execució (`nodes`, `cache_epochs`, `designer_lock`, `runner_leases`, `runner_checks`). La restauració el reprodueix amb el mateix usuari. La pàgina **Estat** mostra un avís a la comprovació **Usuari de la base de dades** quan l'usuari té permisos sobre totes les bases de dades, com en té `root`.

---

## Què conté una còpia de seguretat

Cada còpia de seguretat és una carpeta sota `BACKUP_PATH`, amb el nom de la seva marca de temps UTC (`YYYYMMDDHHmmss`), que conté:

| Fitxer | Contingut |
|------|---------|
| `ansibleforms.sql` | El bolcat de la base de dades `AnsibleForms`: usuaris, grups, credencials, tasques, ajustos, el rastre d'auditoria |
| `config.yaml` | El fitxer de [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH), obsolet des de la 7.11.0, mentre hi sigui |
| `forms/` | La carpeta de [`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH) |
| `roles/`, `categories/`, `constants/` | Les carpetes de [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) i [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH), des de la 7.11.0 |
| `workflows/`, `vars/`, `inventories/` | Les carpetes de [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), [`VARS_FILES_PATH`](../customization/paths.html#env_VARS_FILES_PATH) i [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH), des de la 7.11.0 |
| `staging/` | La carpeta de [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH), des de la 7.11.0 |
| `managed.env` | El fitxer d'entorn que escriuen les pàgines de configuració, sense `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` ni `ACCESS_TOKEN_SECRET` |
| `meta.yaml` | La descripció de la còpia de seguretat |

Cada carpeta va amb els seus enllaços simbòlics, llistats a `<folder>-links.json`; una carpeta no definida o que no hi és s'omet. La pàgina de còpies de seguretat mostra un camp per carpeta inclosa.

Els playbooks de [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) **no** són a la còpia de seguretat: són del runner i poden ser grans. Desa'ls en un repositori, o fes tu mateix la còpia d'aquesta carpeta o del volum persistent.

Una còpia de seguretat el bolcat de la qual falla s'elimina de nou i es registra com a error. La pàgina **Estat** avisa quan no hi ha cap còpia o quan la més recent té més de dos dies, mostra un problema quan la més recent no té cap bolcat utilitzable, i comprova que l'eina de bolcat existeix.

En canvi, [`OLD_BACKUP_DAYS`](../customization/retention.html#env_OLD_BACKUP_DAYS) conserva els punts de restauració del dissenyador (60 dies per defecte).

---

## Baixar i importar

Una còpia de seguretat surt de l'amfitrió, i hi torna o va a un altre, com un sol fitxer `.tar.gz` des de la pàgina **Còpies de seguretat**:

| Acció | Què fa |
|---|---|
| **Baixa** | Al menú de la fila d'una còpia de seguretat i a la seva pàgina, des de la 7.4.0. Desa la carpeta de la còpia com a `ansibleforms-backup-<folder>.tar.gz`. |
| **Importa una còpia de seguretat** | A sobre de la llista, des de la 7.11.0. Agafa un fitxer baixat i una descripció opcional, que substitueix la de l'arxiu, i l'afegeix a la llista com una còpia nova. Encara no es restaura res. |

Una importació admet com a màxim 10 GiB, i 20 GiB un cop desempaquetada. Es rebutja un arxiu que no sigui una còpia de seguretat feta per AnsibleForms, o que no tingui cap bolcat de la base de dades. Totes dues accions s'escriuen al [rastre d'auditoria](../observability/audit-log.html). Un fitxer baixat conté tota la base de dades i el fitxer d'entorn amb les seves altres credencials, com ara `DB_PASSWORD`, així que guarda'l amb la mateixa seguretat que la instància mateixa.

---

## Restaurar una còpia de seguretat

Restaura des de la [pàgina **Còpies de seguretat**](../gui/administration.html#restore), amb **Crea una còpia de seguretat nova abans de restaurar** marcat. Una restauració:

* reprodueix `ansibleforms.sql`, que substitueix tota la base de dades; des de la 7.3.0 una còpia d'una versió anterior es torna a actualitzar després, com a l'inici d'una versió nova, i s'informa d'un pedaç que falla. Des de la 7.14.0 les taules que la còpia no conté, afegides per una versió més nova, s'eliminen abans d'aquesta actualització, o es podrien perdre el token d'una connexió AWX i l'inici de sessió del servidor de correu
* torna a copiar `config.yaml` quan la còpia en té un, i substitueix cada carpeta que conté per la seva còpia: els fitxers que no són a la còpia s'eliminen en lloc de conservar-se, els enllaços i el mode de la carpeta es mantenen, i una còpia fallida torna la carpeta al seu estat anterior. Una carpeta que la còpia no conté, com en una còpia d'abans de la 7.11.0 que només conté els formularis, es queda com està
* **no** restaura `managed.env`, perquè descriu l'amfitrió d'on prové la còpia. El botó **Restaura l'entorn** el torna a posar si es demana, conserva el fitxer actual com a `.env.bak`, i necessita un reinici.

Per tornar a una versió anterior, restaura la còpia amb **aquella** versió en marxa, o a mà, mai amb la més nova, que torna a actualitzar la base de dades de seguida: consulta [Tornar a una versió anterior](../upgrading/index.html#going-back-to-an-older-release).

Una còpia de seguretat sense un bolcat utilitzable es rebutja; des de la 7.14.0 també una amb el bolcat tallat, abans de tocar res. Una restauració que falla a mig camí deixa la base de dades restaurada en part: corregeix la causa i torna a executar la restauració, abans que AnsibleForms es reiniciï.

Les tasques que s'estaven executant quan es va fer la còpia tornen com a `abandoned`, perquè ja no les segueix res.

En un amfitrió nou, defineix el mateix `ENCRYPTION_SECRET` abans de restaurar, o les credencials desades no es podran desxifrar. Amb una altra clau, vegeu [Restaurar-la](../security/secrets/backups-and-loss.html#restoring-it).
