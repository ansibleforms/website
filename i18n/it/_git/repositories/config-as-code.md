---
layout: default
title: "Configurazione in git"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /config/
translated_from: 862f2f12fa5c02788878f9cc8411e025cfd0ee3b
---

# Configurazione in git
{: .no_toc }

Ogni impostazione tenuta in un repository git, letta e scritta in entrambi i sensi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori che vogliono le impostazioni, gli utenti e le connessioni di AnsibleForms revisionati e versionati in git, dalla 7.8.0.

---

## I tipi di utilizzo

Il passo **Utilizzo** di un repository, nel suo wizard e nella scheda **Utilizzo** della sua pagina, dice cosa l'app ne prende. I tipi sono raggruppati sotto sei intestazioni, ciascuna con il numero di tipi che contiene, per esempio **Designer (8)**. Ogni tipo ha la propria casella di spunta e una breve riga che dice cosa il repository contiene per esso; la casella di un'intestazione spunta o toglie la spunta a ogni tipo di quell'intestazione che si può spuntare.

| Intestazione | Tipi di utilizzo (flag) |
|---|---|
| **Designer** | **Categorie** (`use_for_categories`), **Costanti** (`use_for_constants`), **Moduli** (`use_for_forms`), **Inventari** (`use_for_inventories`), **Playbook** (`use_for_playbooks`), **Workflow** (`use_for_workflows`), **Ambienti di esecuzione** (`use_for_rte`, dalla 7.9.0), **Tipi di credenziali** (`use_for_credential_types`, dalla 7.15.0) |
| **Job** | **Pianificazioni** (`use_for_schedules`) |
| **Sistema** | **Generale** (`use_for_general`, comprese le impostazioni delle pagine **Job** e **Sicurezza**) e, in **Connessioni** fino alla 7.13, **SSH** (`use_for_ssh`), **Assistente chat** (`use_for_chat_assistant`) e **MCP** (`use_for_mcp`) |
| **Aspetto** | **Valori predefiniti** (`use_for_defaults`), **Logo** (`use_for_logo`), **Icona** (`use_for_icon`), **Nome** (`use_for_name`), **Collegamenti** (`use_for_links`), **Etichette** (`use_for_labels`), **Annunci** (`use_for_announcements`) |
| **Accesso** | **Disclaimer** (`use_for_disclaimer`), **Utenti** (`use_for_users`), **Gruppi** (`use_for_groups`), **Ruoli** (`use_for_roles`), **Deleghe** (`use_for_delegations`, dalla 7.12.0), **LDAP** (`use_for_ldap`), **SSO** (`use_for_sso`) |
| **Connessioni** | **Repository** (`use_for_repositories`), **Credenziali** (`use_for_credentials`), **Archivi di segreti** (`use_for_secret_stores`), **Registri** (`use_for_registries`, dalla 7.9.0), **Database** (`use_for_databases`), **Runner** (`use_for_runners`), **Notifiche** (`use_for_notifications`), **Syslog** (`use_for_syslog`), **Tracciamento** (`use_for_tracing`, dalla 7.13.0) |

**Moduli**, **Tipi di credenziali**, **Inventari**, **Playbook**, **Workflow** e **Ambienti di esecuzione** possono essere spuntati su più repository. Un modulo esegue i playbook del primo repository **Playbook**, a meno che non nomini il proprio con `playbookRepository`. Ogni altro tipo appartiene a un repository al massimo, e un secondo viene rifiutato dall'API e dal config seed. Un tipo che un altro repository detiene appare spuntato in grigio e disattivato, con un tooltip che nomina quel repository: `Already managed by the "platform" repository`.

Attivare o disattivare un tipo di utilizzo è una modifica riservata a un amministratore, come l'**URI** e il **Branch** (vedi [Chi può modificare un repository](adding.html#who-may-change-a-repository)).

---

## Dove un repository li tiene

Un repository contiene un tipo in qualsiasi file YAML, con qualsiasi nome, in qualsiasi cartella: la chiave di primo livello del file dice quale tipo contiene. Quella chiave è `controller_` seguito dalla chiave del tipo: `controller_credentials:`, `controller_roles:`, `controller_defaults:`. Solo gli ambienti di esecuzione ne hanno un'altra, `runner_execution_environments:`. Ogni file `.yaml` o `.yml` del repository viene esaminato, a qualsiasi profondità, esclusi i file e le cartelle nascosti. Un file può contenere più tipi, e un tipo può essere distribuito su molti file.

| Chiave | Contiene |
|---|---|
| `controller_general:`, `controller_mcp:`, `controller_ssh:`, `controller_chat_assistant:`, `controller_defaults:`, `controller_logo:`, `controller_icon:`, `controller_name:`, `controller_links:` | una mappa, per ciò di cui l'app ha un solo esemplare; al massimo un file la dà |
| `controller_users:` | un elenco di utenti, ciascuno trovato dal suo `type` (locale quando omesso) e dal suo `username` |
| `controller_disclaimer:` | un elenco di versioni, ciascuna trovata dalla sua `version` |
| `controller_approval_delegations:` | un elenco di deleghe, ciascuna trovata dal suo `user` e dal suo `start` |
| `controller_roles:`, `controller_categories:`, `controller_constants:` | i ruoli e le categorie come liste, le costanti come un'unica mappa: vedi [Ruoli](roles.html), [Categorie](categories.html), [Costanti](constants.html) |
| `runner_execution_environments:` | una lista di [ambienti di esecuzione](../rte/designer.html), ciascuno trovato dal suo `name`, unico tra i repository (`runner_rte:` prima della 7.10.0, ancora letto) |
| `controller_credential_types:` | una lista di [tipi di credenziali personalizzati](../credentials/custom-types.html), ognuno trovato dal suo `name`, unico tra i repository; dalla 7.15.0 |
| ogni altra chiave `controller_` | un elenco di voci, ciascuna trovata dal suo `name` |

Un oggetto viene trovato dal suo nome all'interno del suo tipo, mai dal suo file: una voce spostata in un altro file mantiene il suo oggetto. Una chiave semplice (`credentials:`, il `roles:` di un file di requirements Galaxy, il `labels:` di un file di variabili) non appartiene a nessun tipo, e l'app non la legge né la scrive mai. Un modulo non è mai il file di un tipo, e una chiave di un tipo per cui il repository non è usato viene lasciata com'è, con un'indicazione nell'output del pull.

### Ruoli, categorie e costanti

Ciascuno dei tre è un tipo di utilizzo a sé, tenuto da un repository al massimo, e ha una pagina propria: [Ruoli](roles.html), [Categorie](categories.html) e [Costanti](constants.html).

Ciascuno viene letto dai file del suo repository che danno la sua chiave al primo livello, con qualsiasi nome e in qualsiasi cartella; un solo file può dare tutti e tre. Ciascuno può essere distribuito su più file, con ogni ruolo, categoria o costante data una sola volta: il Designer mostra i file delle categorie e delle costanti accanto ai loro editor, dove aggiungi una cartella o un file e ne elimini uno. Una chiave che nessun repository contiene resta locale, nei file della sua cartella locale: [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) o [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH). Quelle che `config.yaml` contiene ancora, deprecato dalla 7.11.0, vi vengono spostate all'avvio.

{: .note }
> Il file combinato di prima di un repository, con chiavi semplici `roles:`, `categories:` e `constants:`, viene ancora letto nella 7.x per una chiave che nessun file dà: deprecato dalla 7.8.0 e non più letto nella 8.0, come segnalano il log del server, l'output del pull e la pagina del repository. Sposta ogni chiave in un file a sé, per esempio `roles.yaml` con `controller_roles:`. Dalla 7.9.0 la configurazione di base cede all'avvio le sue categorie e costanti alle loro cartelle locali, e mantiene i ruoli che nessun repository contiene.

L'interruttore **Usare per configurazione** di prima non esiste più: un'istanza aggiornata dà **Ruoli**, **Categorie** e **Costanti** al repository che lo aveva. Il config seed, le voci `controller_repositories:` di un repository e l'API accettano ancora `use_for_config` come alias deprecato dei tre, con un avviso.

---

## In entrambi i sensi: git e l'app

Un repository usato per un tipo resta allineato con l'app in entrambe le direzioni, mentre ciò che gira resta il database dell'app.

| Direzione | Cosa succede |
|---|---|
| Da git all'app | Dopo ogni pull, clone o reset del repository, e all'avvio del server, i suoi file vengono letti: un nome nuovo crea un oggetto, una voce cambiata lo cambia, una voce rimossa lo rimuove. Dopo un reset, un oggetto senza una voce resta invece nell'app, scollegato dal repository |
| Dall'app a git | Un salvataggio nell'app scrive nel file della voce: solo i campi cambiati, mantenendo i commenti, le altre chiavi e le altre voci del file. Un oggetto nuovo va in fondo al primo file che dà la chiave del tipo, altrimenti in un file con il nome del tipo nella radice (`credentials.yaml`, `delegations.yaml`), creato apposta; un'eliminazione rimuove la sua voce. Attende il **Push** del repository |

Ciò che una voce omette, o rimuove di proposito, segue due regole, a parte i ruoli, le categorie e gli ambienti di esecuzione:

- **Una chiave rimossa** da una voce di una lista torna al valore che riceve un oggetto nuovo; solo un segreto viene conservato. In un tipo che è una sola mappa, come `controller_defaults:`, ciò che il file omette resta come lo ha l'app.
- **`state: absent`** in una voce di una lista rimuove il suo oggetto, come fa la rimozione della voce, anche dopo un reset. Il config seed non lo accetta.

Alcune voci non vengono applicate così come sono, e l'output del pull lo dice:

| Voce | Cosa succede |
|---|---|
| Non valida | Rifiutata da sola, con la sua posizione e il motivo; l'oggetto con il suo nome resta com'era, e le altre voci vengono applicate |
| Due con lo stesso nome | Rifiutate entrambe, indicando entrambe le posizioni |
| Nomina un oggetto che non c'è ancora, come un runner la sua credenziale | Attende, e viene riletta al prossimo pull di quel tipo |
| Rimossa, mentre qualcosa usa ancora il suo oggetto | Rifiutata: l'oggetto viene conservato finché qualcosa lo usa |
| Rinominata in git | Seguita quando un nome lascia un file e vi compare un solo nome nuovo, con il resto invariato: l'oggetto conserva i suoi segreti e ciò che lo usa |
| Dichiarata anche dal [config seed](../seed/) | Non applicata: l'oggetto del seed, o il campo della pagina che dichiara, resta del seed |

### Attivare o disattivare un utilizzo

Salvare un repository con un tipo attivato o disattivato chiede prima cosa fare, e mostra cosa farà la modifica.

| Modifica | Domanda | Cosa fa |
|---|---|---|
| Attivazione | **Attiva Credenziali**: `Usare platform per Credenziali?` | Il repository viene aggiornato con un pull e le sue voci lette; git prevale su un nome che hanno entrambi; gli altri oggetti dell'app vengono scritti nel repository, in attesa del **Push**, senza i loro segreti |
| Disattivazione | **Disattiva Credenziali**: `Non usare più platform per Credenziali?` | Si fa un ultimo pull del repository, poi i suoi oggetti vengono scollegati: restano nell'app così come sono, e i file in git non vengono toccati |
| Più tipi | **Cambia l'uso**: `Cambiare a cosa serve platform?` | Una sola domanda, una sezione per tipo, confermata con **Salva l'uso** |

La domanda elenca anche cosa resta nell'app: gli oggetti del config seed, i runner che si sono [registrati da soli](../runners/list.html#registration-in-database-mode) in modalità database, e quelli in attesa di approvazione. Un messaggio dice poi cosa ha preso ogni tipo, per esempio `Credenziali: 2 letti dai suoi file, 3 scritti nel repository (in attesa del Push), 1 sostituiti da git, 0 mantenuti in questa app.`

### Cosa dice l'output del pull

**Mostra output dell'ultimo pull** del repository contiene una riga per tipo dopo l'output di git stesso.

```
Credentials: 1 created, 2 updated, 0 deleted, 5 unchanged, 1 refused
Refused connections.yaml#ops-api: password must be an ${ENV} reference: a secret is never written plain in git
Renamed prod-db to main-db (its secrets kept)
Not in git, their secrets kept from the database: smtp-login
Waiting runners.yaml#rte-lab: waits for the credential 'rte-lab' (credential), not there yet (read again when it is pulled)
```

Un oggetto tenuto in un repository mostra **Repository: platform** nella sua pagina (il nome del suo repository), con il file della sua voce nel tooltip. Salvarlo scrive quel file, e il **Push** del repository lo invia a git.

---

## Segreti

Git non contiene mai un segreto in chiaro: un campo segreto di una voce è solo un riferimento `${ENV}`, risolto dall'ambiente. Password, token, client secret e chiavi si scrivono come `${SEED_RTE_TOKEN}`, come nel [config seed](../seed/). Una voce con un segreto in chiaro, o che nomina una variabile non impostata, viene rifiutata e nominata nell'output del pull; così anche una variabile del server stesso (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …). Un segreto omesso da una voce mantiene quello nel database dell'app, e l'app scrive i propri oggetti in git senza i loro segreti.

Un segreto digitato nell'app per un oggetto la cui voce lo dà come riferimento `${ENV}` viene rifiutato: cambia la variabile, o la voce in git. Come impostare le variabili su ogni piattaforma è descritto in [Segreti dall'ambiente](../secrets-from-the-environment.html).

---

## Il designer e questi file

Il designer resta fuori dai file dei tipi di utilizzo, così la modifica di un modulo non cambia mai un'impostazione. Non elenca, legge, scrive né elimina mai un file che dà la chiave di un tipo che il suo repository detiene, né le immagini che un tale file nomina. Rifiuta anche di scrivere un file il cui contenuto darebbe la chiave di un tipo, e il caricamento dei moduli non legge mai un tale file come modulo.

---

## Ogni tipo, con un esempio

Le voci di ogni tipo sono nel formato del config seed, così un elemento del seed e una voce di repository sono intercambiabili. [Ogni tipo, con un esempio](config-types.html) mostra lo YAML di ciascuno:

- [Categorie, costanti e ruoli](config-types.html#categories-constants-and-roles){: #categories-constants-and-roles}
- [Ambienti di esecuzione](config-types.html#execution-environments){: #execution-environments}
- [Pianificazioni](config-types.html#schedules){: #schedules}
- [Generale](config-types.html#general){: #general}
- [Valori predefiniti, logo, icona, nome e collegamenti](config-types.html#defaults-logo-icon-name-and-links){: #defaults-logo-icon-name-and-links}
- [Etichette e annunci](config-types.html#labels-and-announcements){: #labels-and-announcements}
- [Disclaimer](config-types.html#disclaimer){: #disclaimer}
- [Utenti e gruppi](config-types.html#users-and-groups){: #users-and-groups}
- [Deleghe di approvazione](config-types.html#approval-delegations){: #approval-delegations}
- [LDAP e SSO](config-types.html#ldap-and-sso){: #ldap-and-sso}
- [Repository](config-types.html#repositories){: #repositories}
- [Credenziali, archivi di segreti e database](config-types.html#credentials-secret-stores-and-databases){: #credentials-secret-stores-and-databases}
- [Registri](config-types.html#registries){: #registries}
- [Runner](config-types.html#runners){: #runners}
- [Disattivato](config-types.html#turned-off){: #turned-off}
- [SSH](config-types.html#ssh){: #ssh}
- [Notifiche e syslog](config-types.html#notifications-and-syslog){: #notifications-and-syslog}
- [Assistente chat e MCP](config-types.html#chat-assistant-and-mcp){: #chat-assistant-and-mcp}
