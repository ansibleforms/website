---
layout: default
title: "Come funziona"
nav_order: 2
translated_from: a6e5f98f580df3cff4f16e468d38a62cdee2af6a
---

# Come funziona
{: .no_toc }

Le parti di un'installazione, cosa succede a un avvio, e dove vengono conservati i dati
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Architettura

Il controller è un server Node.js che serve l'applicazione web e un'API REST, appoggiandosi a un database MySQL. Legge i moduli da file YAML e non esegue nulla da sé: passa ogni job a un [runner](runners.html). Un playbook va a un [runner AnsibleForms](rte/runner/), che esegue `ansible-playbook` in un container proprio per ogni job, dall'immagine di un [ambiente di esecuzione](runtime-environments.html), e un template o un job va ad AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">Architettura di AnsibleForms</title>
<desc id="afd-desc">Il browser e un client MCP facoltativo comunicano con il controller. Il controller salva i suoi dati in MySQL e nella cartella persistente, e si collega a origini dati, archivi di segreti, repository git, provider di accesso, canali di notifica, server syslog, collettori di tracce e un fornitore di modelli facoltativo. Passa ogni job a un runner: un playbook a uno di uno o più runner AnsibleForms, ciascuno tramite un WebSocket, che eseguono ansible-playbook in un container per job e rimandano l'output, il container dall'immagine di un ambiente di esecuzione, e un template o un job ad AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins. Un builder AnsibleForms facoltativo, a cui il controller affida le build, costruisce le immagini degli ambienti di esecuzione.</desc>
<style>
.afd-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afd-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afd-solid{fill:var(--body-background-color)}
.afd-back{stroke-opacity:.45}
.afd-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afd-opt{stroke-dasharray:5 4}
.afd-t{fill:currentColor;font-size:12px;font-weight:600}
.afd-s{fill:var(--af-muted);font-size:10.5px}
.afd-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afd-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afd-go{stroke:var(--link-color);stroke-opacity:.85;stroke-width:1.5;fill:none}
</style>
<defs>
<marker id="afd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afd-box" x="20" y="70" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="99" text-anchor="middle">Browser</text>
<text class="afd-s" x="105" y="118" text-anchor="middle">moduli, designer, job, chat</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">Client MCP</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">facoltativo</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">Controller</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">App web e API REST</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">Moduli, espressioni</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">Workflow, pianificazioni</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">Server MCP (facoltativo)</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">Origini dati</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">database, API REST, file</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">Archivi di segreti</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Repository git</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">moduli, playbook, config</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">Provider di accesso</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">Canali di notifica</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">mail, Slack, Teams, webhook</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Syslog, tracciamento</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">log, registro di audit, tracce</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">Fornitore di modelli</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">facoltativo, assistente chat</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">Cartella persistente</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">moduli, playbook, ruoli</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="445" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="463" text-anchor="middle">job, impostazioni, audit</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">Runner</text>
<rect class="afd-inner afd-back afd-opt" x="398" y="416" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="392" y="422" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="386" y="428" width="158" height="60" rx="8"/>
<text class="afd-t" x="465" y="453" text-anchor="middle">Runner AnsibleForms</text>
<text class="afd-s" x="465" y="471" text-anchor="middle">uno o più</text>
<rect class="afd-inner afd-opt" x="568" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="437" text-anchor="middle">AWX</text>
<rect class="afd-inner afd-opt" x="656" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="437" text-anchor="middle">AAP</text>
<rect class="afd-inner afd-opt" x="568" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="471" text-anchor="middle">Ascender</text>
<rect class="afd-inner afd-opt" x="656" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="471" text-anchor="middle">Semaphore</text>
<rect class="afd-inner afd-opt" x="568" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="505" text-anchor="middle">Rundeck</text>
<rect class="afd-inner afd-opt" x="656" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="505" text-anchor="middle">Jenkins</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="553" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="559" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-opt" x="395" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="470" y="590" text-anchor="middle">Container del job</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">da un'immagine RTE</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">un container per job</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">job, output</text>
<text class="afd-s" x="448" y="364">playbook tramite un WebSocket</text>
<rect class="afd-box afd-opt" x="210" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="590" text-anchor="middle">Builder AnsibleForms</text>
<text class="afd-s" x="285" y="608" text-anchor="middle">facoltativo, crea immagini EE</text>
<polyline class="afd-line afd-opt" points="370,332 370,530 285,530 285,563" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="360" y1="595" x2="393" y2="595" marker-end="url(#afd-arrow)"/>
</svg>
</div>

I componenti del diagramma hanno ognuno un ruolo proprio:

| Componente | Ruolo |
|---|---|
| **Browser** | L'applicazione web Vue: i moduli, il [Designer](gui/designer-and-git.html), la cronologia dei job e le impostazioni |
| **Controller** | Valuta i moduli, registra i job, esegue i workflow e le pianificazioni, passa ogni job al suo runner e lo segue, e serve l'[API REST](api/) |
| **Runner** | Dove girano i job, aggiunti in **Connessioni > Runner**: un modulo ne nomina uno con `runner: <name>`, o usa il runner predefinito del suo tipo (vedi [runner](runners.html)) |
| **Runner AnsibleForms** | Uno o più [runner AnsibleForms](rte/runner/): ognuno esegue i [moduli ansible](forms/ansible.html) in un container per job, dall'immagine di un [ambiente di esecuzione](runtime-environments.html) con le sue librerie python e collection, e rimanda l'output e lo stato finale al controller tramite un WebSocket, senza credenziali del database (vedi [Come gira un job](run/)) |
| **Builder AnsibleForms** | Facoltativo: uno o più [builder](rte/builder.html), ognuno costruisce gli [ambienti di esecuzione](runtime-environments.html) definiti nel Designer e ne invia le immagini a un [registro](registries.html), da cui i runner le scaricano |
| **AWX** | Facoltativo, un runner: un [modulo AWX](forms/awx.html) vi avvia un template di job o di workflow, e il controller ne segue l'output |
| **AAP** | Facoltativo, un runner: come AWX, per Red Hat Ansible Automation Platform |
| **Ascender** | Facoltativo, un runner: come AWX, per Ascender |
| **Semaphore** | Facoltativo, un runner: un [modulo Semaphore](forms/semaphore.html) vi avvia un template, e il controller ne segue l'output |
| **Rundeck** | Facoltativo, un runner: un [modulo Rundeck](forms/rundeck.html) vi avvia un job, e il controller ne segue l'output |
| **Jenkins** | Facoltativo, un runner: un [modulo Jenkins](forms/jenkins.html) vi avvia la build di un job, e il controller ne segue l'output |
| **MySQL / MariaDB** | Contiene i job e il loro output, il registro di audit, e gli utenti, le credenziali e le impostazioni con cui lavora il controller; solo il controller lo legge e lo scrive |
| **Cartella persistente** | Contiene i file che nessun repository contiene, come i moduli, i playbook e i ruoli, con i cloni dei repository, i log e i backup |
| **Origini dati** | Riempiono i campi: [query su database](formfields/enum.html), [API REST](expressions/rest-apis.html), file e [altre funzioni](expressions/remote.html) |
| **Archivi di segreti** | Forniscono l'utente e la password di una credenziale al momento dell'uso, vedi [Archivi di segreti](secret-stores/) |
| **Repository git** | Tengono i moduli, i playbook e i workflow, e dalla 7.8.0 anche gli utenti, le credenziali, i runner e le impostazioni, come file YAML sotto controllo di versione (vedi [Configurazione in git](repositories/config-as-code.html)) |
| **Provider di accesso** | Fanno accedere gli utenti: [LDAP, Entra ID e OIDC](authentication/), accanto agli utenti locali |
| **Canali di notifica** | Portano le [notifiche](notifications/jobs.html) e le richieste di approvazione: [mail, Slack, Microsoft Teams, Telegram o un webhook](notification-channels.html) |
| **Server syslog** | Ricevono il log e il registro di audit man mano che vengono scritti, vedi [Syslog](production/logs.html#syslog) |
| **Collettori di tracce** | Facoltativi, dalla 7.13.0: ricevono una traccia OpenTelemetry di ogni job, vedi [Tracciamento](production/tracing.html) |
| **Client MCP, chat** | Facoltativi, entrambi disattivati per impostazione predefinita: il [server MCP](mcp/) e l'[assistente chat](chat/), che ha bisogno di un fornitore di modelli |

Per impostazione predefinita un solo container esegue il controller, con l'app web e il lavoro in background, accanto a un runner AnsibleForms. Per più nodi dell'app dietro un load balancer e un worker che esegue il lavoro in background, vedi [Scalabilità](production/scaling.html), e per più runner [Più runner](rte/several.html).

### Costruito con

Ogni parte è costruita su questi componenti:

| Parte | Tecnologia |
|---|---|
| **Controller** | Node.js ed Express |
| **Database** | MySQL o MariaDB |
| **Interfaccia web** | Vue 3, con Bootstrap 5 e Font Awesome |
| **Runner AnsibleForms** | Go, esegue ogni job con Docker, Podman o Kubernetes |
| **Builder AnsibleForms** | Go, con la costruzione delle immagini tramite BuildKit |

---

## Cosa succede quando avvii un modulo

Un avvio passa per gli stessi passi sia che arrivi dal browser sia dall'[API REST](api/jobs.html):

1. **Caricamento** : il controller legge i moduli dai loro file, invia solo quelli consentiti dai [ruoli](repositories/roles.html) dell'utente, e valuta le espressioni lato server
2. **Invio** : il browser trasforma i valori dei campi in extravars e le invia a `POST /api/v2/job`
3. **Controllo** : il controller ricarica il modulo per i ruoli dell'utente e, con la [validazione all'avvio](launch-validation/) attiva, controlla i valori
4. **Registrazione** : il job viene salvato con stato `running`, e ciò che AnsibleForms dice al playbook sul job (il suo id, il modulo, l'utente, la versione) viene aggiunto alle extravars come `__ansibleforms__`
5. **Approvazione** : un modulo con un punto di [`approval`](forms/approval.html) aspetta finché un approvatore non accetta il job
6. **Credenziali** : per un playbook, il controller (mai il runner) legge le credenziali del modulo dal database o da un [archivio di segreti](secret-stores/)
7. **Esecuzione** : il job va al suo runner, quello che il modulo nomina con `runner:` o il predefinito del suo tipo. Per un playbook, il controller invia il job al suo runner AnsibleForms tramite il WebSocket del runner, con le credenziali sigillate per esso, e il runner esegue `ansible-playbook` in un nuovo container (vedi [Come gira un job](run/)), e AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins esegue un template o un job. Un [workflow](workflows/) esegue i suoi nodi, ognuno come job a sé sul proprio runner
8. **Monitoraggio** : il controller salva l'output nel database man mano che arriva, inviato dal runner tramite il suo socket per un playbook, o letto dagli altri runner. Dalla 7.12.0, con [`AWX_WEBSOCKET`](customization/features.html#env_AWX_WEBSOCKET) attivo (è disattivato per impostazione predefinita), AWX, AAP e Ascender inviano ogni cambiamento tramite il loro websocket invece di essere interrogati. La pagina del modulo rilegge il job ogni due secondi, e la pagina Job lo segue in tempo reale man mano che il controller annuncia ogni cambiamento
9. **Fine** : il job riceve il suo stato finale, e le sue [`notifications`](notifications/jobs.html) partono via mail e verso i suoi [canali di notifica](notification-channels.html) quando il modulo le richiede

---

## Dove vengono conservate le cose

Alcune cose sono conservate solo in file, altre solo nel database MySQL. Gli utenti, le connessioni, le pianificazioni e la maggior parte delle impostazioni sono nel database, e si possono tenere anche in git:

| Cosa | In file | Nel database MySQL |
|---|---|---|
| Moduli, playbook, workflow, inventari, file di variabili, ruoli, categorie e costanti | Sempre: in un [repository git](repositories/), o nella cartella persistente | No |
| [Ambienti di esecuzione](rte/designer.html) definiti nel Designer | Sempre: in un repository git | No |
| Utenti, gruppi, credenziali, archivi di segreti, database, runner, pianificazioni, canali di notifica, accessi e aspetto | Quando un repository git è [usato per loro](repositories/config-as-code.html), dalla 7.8.0 | Sempre: la copia con cui lavora il controller |
| Le impostazioni **Generale**, **Job**, **Sicurezza** e **MCP**, la chiave SSH e gli host conosciuti | Sempre: in `.env` e nella cartella SSH del server, e in un repository git usato per loro | Solo l'**URL radice pubblica** |
| Job, output, approvazioni, job salvati, token API e il registro di audit | No | Sempre |

### In git
{: .no_toc }

Un repository tiene ogni tipo di oggetto in file YAML, letti e scritti in entrambi i sensi: un pull porta nel database le modifiche dei file, e un salvataggio nell'app le riscrive nel file, dove aspettano che **Push** le invii a git. Il file decide allora che cos'è l'oggetto, e il database contiene la copia in uso, con ciò che non va mai in git. Una pianificazione, per esempio, ha il suo modulo e i suoi orari nel file, e la sua ultima esecuzione e il suo stato solo nel database. Senza un repository usato per loro, questi oggetti sono solo nel database.

Git non contiene mai un segreto: un file nomina una variabile, come `${LDAP_BIND_PASSWORD}`, e il server ne conserva il valore da sé, cifrato nel database (vedi [Segreti dall'ambiente](secrets-from-the-environment.html)). Il [config seed](seed/) è l'altro modo di dichiarare questi oggetti in un file, applicato a ogni avvio.

### Nel database
{: .no_toc }

È il database MySQL `AnsibleForms`, creato al primo avvio a meno che `ALLOW_SCHEMA_CREATION` non sia `0`. L'ultima colonna dice cosa può contenere anche un repository git:

| Cosa | Contenuto | Anche in git |
|---|---|---|
| **Job** | Ogni [job](jobs/), con il suo stato, le sue extravars e il suo output | No |
| **Approvazioni** | Chi ha [approvato o rifiutato](forms/approval.html) un job, e le [deleghe](profile/approvals/delegating.html) | Sì, le deleghe |
| **Job salvati** | I valori dei moduli che gli utenti hanno [salvato](jobs/stored-jobs.html) per ricaricarli | No |
| **Pianificazioni** | Le [pianificazioni](jobs/schedules.html), con la loro ultima esecuzione e il loro stato | Sì, senza l'ultima esecuzione e lo stato |
| **Utenti e gruppi** | Gli [utenti e gruppi](users-and-groups.html) locali, con le password salvate come hash, e gli utenti LDAP e SSO come visti l'ultima volta | Sì, senza le loro password; di un utente LDAP o SSO, solo la descrizione e un accesso bloccato |
| **Credenziali** | Le [credenziali](credentials.html), con i segreti cifrati con [`ENCRYPTION_SECRET`](customization/security.html#env_ENCRYPTION_SECRET) | Sì, senza i loro segreti |
| **Connessioni** | I runner, gli archivi di segreti, i database, i registri, i repository, i canali di notifica, i server syslog e i collettori di tracce | Sì, senza i loro segreti |
| **Accessi** | Le impostazioni [LDAP e SSO](authentication/) | Sì, senza i loro segreti |
| **Aspetto** | Le impostazioni dell'[aspetto](appearance.html), le etichette e gli annunci | Sì |
| **Disclaimer** | Le versioni del [disclaimer](disclaimer.html), e chi le ha accettate | Sì, le versioni |
| **Token API** | Quali [token API](profile/api-token.html) hanno creato gli utenti, non i token stessi, e le sessioni terminate in anticipo | No |
| **Registro di audit** | Chi ha cambiato cosa, e quando (vedi [Registro di audit](observability/audit-log.html)) | No |

### Nella cartella persistente
{: .no_toc }

Contiene ciò che nessun repository contiene, e ciò che il server scrive per sé. È `/app/dist/persistent` nell'immagine e `server/persistent` dai sorgenti; ogni percorso ha la sua [variabile](customization/paths.html):

| Percorso predefinito | Variabile | Contenuto |
|---|---|---|
| `roles/` | [`ROLES_PATH`](customization/paths.html#env_ROLES_PATH) | I ruoli che nessun repository contiene (vedi [Ruoli](repositories/roles.html)) |
| `categories/` | [`CATEGORIES_PATH`](customization/paths.html#env_CATEGORIES_PATH) | Le categorie che nessun repository contiene (vedi [Categorie](repositories/categories.html)) |
| `constants/` | [`CONSTANTS_PATH`](customization/paths.html#env_CONSTANTS_PATH) | Le costanti che nessun repository contiene (vedi [Costanti](repositories/constants.html)) |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | I file dei moduli, `.yaml` o `.yml`, in sottocartelle se vuoi |
| `vars/` | [`VARS_FILES_PATH`](customization/paths.html#env_VARS_FILES_PATH) | I file di variabili caricati dai moduli |
| `workflows/` | [`WORKFLOWS_PATH`](customization/paths.html#env_WORKFLOWS_PATH) | I file di [workflow](workflows/) |
| `inventories/` | [`INVENTORY_PATH`](customization/paths.html#env_INVENTORY_PATH) | Gli inventari |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | I playbook dei moduli `ansible`, e la loro directory di lavoro |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | I cloni dei repository git, con i file che contengono |
| `forms_staging/` | [`FORMS_STAGING_PATH`](customization/paths.html#env_FORMS_STAGING_PATH) | I moduli salvati nel Designer e non ancora inviati al loro repository |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | Le copie che il Designer fa prima di salvare |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | I backup del database |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | I file caricati tramite i campi `file` |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | Un log e un log degli errori al giorno, `ansibleforms.<date>.log` e `ansibleforms.errors.<date>.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | Il certificato e la chiave, quando `HTTPS` è `1` |
| `.env` | | Le variabili d'ambiente salvate dalle pagine delle impostazioni (a meno che `ALLOW_ENV_EDIT` non sia `0`) |

La chiave SSH generata si trova in [`HOME_PATH`](customization/paths.html#env_HOME_PATH), per impostazione predefinita fuori dalla cartella persistente. Per fare il backup di tutto questo, vedi [Backup](production/backups.html).
