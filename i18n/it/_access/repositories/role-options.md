---
layout: default
title: "Opzioni dei ruoli"
parent: "Ruoli"
nav_order: 4
translated_from: 8bacc8464c010752d84613b4131b1f6b3129273c
---

# Opzioni dei ruoli
{: .no_toc }

Cosa permette un ruolo ai suoi membri, e come si combinano le opzioni di più ruoli
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli admin: ogni opzione di un [ruolo](roles.html), cosa permette e chi la ha quando nessun ruolo dice altro.

---

## Le opzioni

Le `options` di un ruolo attivano o disattivano funzionalità per i suoi membri. La pagina del ruolo le mostra in cinque gruppi, ogni opzione con una (i) che dice cosa concede, lo stesso testo mostrato dalla vista **Permessi** del profilo:

| Opzione | Permette all'utente di | Predefinito |
|---|---|---|
| **Impostazioni** | | |
| `showSettings` | Vedere e modificare ogni pagina delle impostazioni; il log del server e i backup hanno opzioni proprie | Solo admin |
| `showAppearanceSettings` | Modificare le impostazioni dell'aspetto, senza le altre impostazioni (dalla 7.3.0) | Disattivato |
| `showAccessSettings` | Gestire gli utenti, i gruppi, le deleghe e il disclaimer, fino ai propri diritti, senza le altre impostazioni (dalla 7.13.0) | Disattivato |
| `showConnectionsSettings` | Gestire le impostazioni delle connessioni (credenziali, runner e altro), e SSH, l'assistente chat e MCP, senza le altre impostazioni (dalla 7.3.0) | Disattivato |
| `allowBackupOps` | Fare il backup del database e ripristinarlo | Solo admin |
| **Osservabilità** | | |
| `showObservability` | Vedere ogni [pagina di osservabilità](../observability/) tranne i due log, senza le impostazioni (dalla 7.13.0) | Solo admin |
| `showLogs` | Vedere il log del server | Solo admin |
| `showAuditLog` | Vedere il registro di audit, senza le altre impostazioni (dalla 7.3.0) | Solo admin |
| **Designer** | | |
| `showDesigner` | Vedere e usare il designer | Solo admin |
| `allowFormDesign` | Modificare i moduli, le categorie e le costanti nel designer. Senza, sola lettura (dalla 7.3.0) | Attivo |
| `designAllForms` | Vedere e modificare tutti i moduli nel designer. Senza, solo i moduli dei ruoli dell'utente (dalla 7.5.0) | Attivo |
| `allowPlaybookDesign` | Modificare i playbook nel designer: salvarli, crearli, rimuoverli e farne push. Senza, sola lettura | Attivo |
| `designAllPlaybooks` | Vedere e modificare tutti i playbook nel designer. Senza, solo quelli usati dai moduli dell'utente o che nessun modulo usa ancora (dalla 7.5.0) | Attivo |
| `allowWorkflowDesign` | Modificare i workflow nel designer: salvarli, crearli, rimuoverli e farne push. Senza, sola lettura | Attivo |
| `designAllWorkflows` | Vedere e modificare tutti i workflow nel designer. Senza, solo quelli usati dai moduli dell'utente o che nessun modulo usa ancora (dalla 7.5.0) | Attivo |
| `allowInventoryDesign` | Modificare gli inventari nel designer: salvarli, crearli, rimuoverli e farne push. Senza, sola lettura | Attivo |
| `allowVarsFileDesign` | Modificare i file di variabili nel designer: salvarli, crearli, rimuoverli e farne push. Senza, sola lettura | Attivo |
| `allowRteDesign` | Modificare gli [ambienti di esecuzione](../rte/designer.html) nel designer. Senza, sola lettura (dalla 7.8.0) | Attivo |
| `allowRteBuild` | Costruire gli ambienti di esecuzione su un [builder](../rte/builder.html) (dalla 7.8.0) | Solo admin |
| `manageBuilders` | Aggiungere, modificare, approvare, rifiutare e rimuovere i builder (dalla 7.8.0). Prima della 7.14.0 il server accettava queste azioni solo da un admin | Solo admin |
| **Job** | | |
| `showJobs` | Vedere la pagina dei job | Attivo |
| `showAllJobLogs` | Vedere i job di tutti gli utenti, non solo i propri | Solo admin |
| `manageAllJobs` | Interrompere, eliminare e rilanciare i job di tutti gli utenti; eliminare e rilanciare richiedono anche le due opzioni qui sotto (dalla 7.3.0). Dalla 7.14.0 i job di un modulo con `abortable: false` li interrompe solo un admin | Solo admin |
| `showExtravars` | Vedere le extravars di un modulo e di un job | Attivo |
| `showDebugButtons` | Vedere i pulsanti di debug in un modulo | Attivo |
| `showArtifacts` | Vedere gli artefatti di un job: ciò che restituisce un job AWX, o ciò che un playbook ha raccolto con `set_stats` | Attivo |
| `allowVerboseMode` | Eseguire i job in modalità verbose | Attivo |
| `allowCheckMode` | Eseguire i job in [modalità check](../jobs/actions.html#check-mode), una simulazione (dalla 7.13.0) | Attivo |
| `allowJobRelaunch` | Rilanciare un job con i dati del modulo di un'esecuzione precedente | Solo admin |
| `allowJobDeletion` | Eliminare i job: i propri, o quelli di tutti gli utenti con `manageAllJobs`. Senza, la cronologia dei job resta intera (dalla 7.3.0) | Attivo |
| `allowScheduledJobs` | Creare e gestire pianificazioni ricorrenti e una tantum, nella pagina **Pianificazioni** (vedi l'avviso qui sotto) | Solo admin |
| `allowPlannedJobs` | Pianificare un job da eseguire una volta a un'ora stabilita (**Esegui più tardi**) | Attivo |
| `allowStoredJobs` | Salvare i dati di un modulo e caricarli di nuovo in seguito | Attivo |
| `allowStoredJobsShare` | Condividere un [job salvato](../jobs/stored-jobs.html) con altri utenti, che lo caricano dal modulo; resta loro (dalla 7.5.0) | Solo admin |
| `allowStoredJobsViewAll` | Vedere e caricare i job salvati che altri utenti hanno condiviso (dalla 7.5.0) | Solo admin |
| `allowFileUploads` | Caricare file tramite i campi file di un modulo (dalla 7.3.0) | Attivo |
| `allowApprovalDelegation` | Affidare le proprie approvazioni a un altro utente per un periodo, in [Profilo > Approvazioni](../profile/approvals/delegating.html) (dalla 7.12.0) | Attivo |
| **Accesso e integrazioni** | | |
| `admin` | Essere amministratore, come i membri del ruolo `admin`: ogni modulo, il designer, le impostazioni e gli utenti (dalla 7.6.0) | Disattivato; sempre attivo per `admin`, mai per `default` |
| `allowLogin` | Accedere ad AnsibleForms | Attivo |
| `allowChat` | Usare l'[assistente chat](../chat/), quando è abilitato | Attivo |
| `allowMcp` | Usare il [server MCP](../mcp/) da un agente IA, quando è abilitato | L'`allowChat` del ruolo |
| `allowApiTokens` | Creare [token API](../profile/api-token.html) per gli script, fino alla durata massima consentita dall'istanza (dalla 7.3.0) | Solo admin |
| `extendedTokenExpiration` | Creare anche token API che non scadono mai; richiede `allowApiTokens` | Disattivato |

---

## Opzioni che ne includono altre

Alcune opzioni ne includono altre, e la pagina del ruolo mostra quelle incluse attive e in grigio:

- **`showSettings`** concede anche `showAppearanceSettings`, `showAccessSettings`, `showConnectionsSettings`, `showObservability` e `showAuditLog`.
- **`manageAllJobs`** concede anche `showAllJobLogs`, perché agire sui job di tutti gli utenti significa vederli.
- **Le opzioni di design** contano solo con `showDesigner`, e `extendedTokenExpiration` solo con `allowApiTokens`.
- **`allowStoredJobsShare`** e **`allowStoredJobsViewAll`** contano solo con `allowStoredJobs`.

Fino alla 7.2.0, `showAllJobLogs` permetteva anche a un utente di interrompere ed eliminare i job che mostrava; dalla 7.3.0 serve `manageAllJobs`. Un ruolo di prima della 7.3.0 con `extendedTokenExpiration` e senza `allowApiTokens` riceve `allowApiTokens`, così mantiene i suoi token.

`designAllForms`, `designAllPlaybooks` e `designAllWorkflows` sono sempre attive per gli admin, e ciò che il designer mostra a un utente senza di esse è descritto in [Designer limitati](../designer/#limited-designers).

`admin` rende amministratori gli utenti di un ruolo comunque si chiami: ricevono il ruolo `admin` all'accesso, con i suoi valori predefiniti. Solo un amministratore lo attiva per un ruolo che ha membri, o aggiunge membri a un ruolo così, e un salvataggio dei ruoli che toglierebbe l'amministrazione all'amministratore che salva viene rifiutato.

---

## Come si combinano più ruoli

**Solo admin** significa attivo per gli utenti che hanno il ruolo `admin`, e disattivo per tutti gli altri. Quando un utente corrisponde a più ruoli, le opzioni si combinano così:

- **Tra i ruoli dell'utente**, un'opzione è attiva solo quando tutti i ruoli che la impostano sono d'accordo: vince un `false` esplicito. `admin` è l'eccezione: basta un solo ruolo che la conceda.
- **Il ruolo `default`** completa le opzioni che nessuno degli altri ruoli dell'utente imposta, quindi può contenere i valori predefiniti per tutti.
- **Le opzioni non impostate da nessuna parte** prendono il valore predefinito della tabella.

`showExtraVars`, con la V maiuscola, è accettata come grafia alternativa di `showExtravars`; quando una delle due grafie è `false`, l'opzione è disattivata.

---

## Opzioni da concedere con cautela

Due opzioni possono fare più danni di quanto suggerisca il loro nome, una per ciò che concede e una per ciò che toglie.

{: .warning }
> Considera `allowScheduledJobs` un'opzione di livello admin. Le pianificazioni non appartengono all'utente che le ha create: ogni utente con l'opzione vede e può modificare tutte le pianificazioni. Una pianificazione inoltre viene eseguita con diritti di admin, per qualsiasi modulo, qualunque sia l'accesso di chi l'ha creata. Concedila solo ai ruoli di cui ti fideresti come admin.

{: .warning }
> `allowLogin: false` sul ruolo `default` blocca fuori ogni utente i cui altri ruoli non impostano `allowLogin: true`, compresi gli admin. Riconcedila ai ruoli che devono accedere prima di salvare. L'app rifiuta un salvataggio che toglierebbe l'accesso o le impostazioni all'admin che salva, ma non agli altri admin, e una modifica fatta in git non viene controllata sotto questo aspetto.
