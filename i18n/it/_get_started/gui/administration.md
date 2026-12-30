---
layout: default
title: "Amministrazione"
parent: "Tour dell'interfaccia"
nav_order: 3
redirect_from:
  - /gui/settings.html
  - /gui/ldap-configuration.html
  - /gui/credential-manager.html
  - /gui/backups.html
  - /gui/restore.html
  - /gui/server-log.html
  - /gui/swagger-interface.html
translated_from: 120b2a044c778930b1824d35300274ebde044579
---

# Amministrazione
{: .no_toc }

Il menu Impostazioni: il sistema, il suo aspetto, l'accesso e le connessioni, e le pagine di osservabilità
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Il menu Impostazioni

**Impostazioni** nell'intestazione apre le pagine di amministrazione, raggruppate nel menu a sinistra sotto **Sistema**, **Aspetto**, **Accesso** e **Connessioni**. Ogni voce compare solo a un utente con l'opzione di ruolo che la sua pagina richiede: `allowBackupOps` per **Backup**, e `showSettings` per ogni altra pagina. Dalla 7.3.0 tre opzioni ne aprono una parte senza il resto:

| Opzione di ruolo | Apre |
|---|---|
| `showAppearanceSettings` | Le pagine di **Aspetto** |
| `showAccessSettings` | Le pagine di **Accesso**, tranne **LDAP**, **SSO** e **Credenziali**, dalla 7.13.0; si può modificare solo ciò che non ha più diritti dell'utente stesso |
| `showConnectionsSettings` | Le pagine di **Connessioni**, tranne **Syslog** e **Tracciamento**, e **Credenziali** (in **Accesso** dalla 7.15.0), **SSH**, **Assistente chat** e **MCP** (in **Sistema** dalla 7.14.0); repository, archivi di segreti e credenziali protette restano modificabili solo da un admin |

Vedi [Ruoli](../repositories/role-options.html) per le opzioni di ruolo.

---

## Elenchi e pagine dei record

Dalla 7.3.0 gli elenchi delle impostazioni e le pagine dei record condividono un unico layout, con i loro controlli su una riga a sé sotto il titolo:

| Parte | Come funziona |
|---|---|
| Casella di ricerca | La prima di quella riga in ogni pagina delle impostazioni e pagina di record. Una parola restringe tutte le schede insieme: i campi, le righe o le linee corrispondenti compaiono sotto il nome della loro scheda |
| Righe per pagina | Una tabella mostra tante righe quante ne entrano nello schermo finché non si sceglie un numero di righe per pagina: 10, 20, 50 o 100 |
| Colonne | Ogni colonna con un nome si può ordinare, e una cella vuota mostra `–`. Dalla 7.1.0, trascina la linea a destra dell'intestazione di una colonna per ridimensionarla; un doppio clic le ridà la sua larghezza |
| Pulsante **Colonne** | Mostra o nasconde le colonne. **Salva come preimpostazione** conserva la scelta con un nome, in questo browser |
| **Esporta CSV** | Salva le righe spuntate, o tutte le righe che la ricerca mantiene quando nessuna è spuntata, con tutte le loro colonne |
| Caselle di controllo | Le righe le hanno solo dove si può fare qualcosa con le righe spuntate, e il menu della riga (⋮) offre la stessa azione |
| Menu della riga | Etichette brevi, come **Modifica** ed **Elimina**. Un elenco con una colonna **Abilitato** la mette per prima, e offre **Attiva** o **Disattiva** nel menu di ogni riga, a seconda dei casi |

Gli elenchi con una colonna **Abilitato** sono i provider SSO, le directory LDAP, i runner, le pianificazioni, i canali di notifica, i server syslog, gli annunci, le etichette e le versioni del disclaimer, e dalla 7.9.0 i repository, i registri, le credenziali, gli archivi di segreti, i database e i builder, e dalla 7.13.0 i collettori di tracce.

---

## Sistema

L'istanza stessa: le sue impostazioni, i suoi backup e, dalla 7.14.0, la sua chiave SSH, il suo assistente chat e il suo server MCP.

| Pagina | A cosa serve |
|---|---|
| **Generale** | Le variabili d'ambiente del server, in schede, dalla 7.14.0 **Server**, **Database**, **Cartelle**, **Conservazione**, **Backup**, **Git**, **YTT** e **Registrazione**. Lascia fuori quelle che si modificano in un'altra pagina (**Job**, **Sicurezza**, **MCP**, **Assistente chat**, le [attività di sistema](../jobs/system-tasks.html)) e quelle che solo l'ambiente imposta, come `OTEL_*`. Vedi [Variabili d'ambiente](../customization/). |
| **Job** | Dalla 7.14.0, come vengono eseguiti i job e cosa può fare un avvio, in schede: **Avvio**, **Output**, **Limiti**, **Caricamenti** e **AWX / Ascender**. Fino alla 7.13 queste impostazioni erano in **Generale**. Vedi [Funzionalità](../customization/features.html). |
| **Backup** | Crea, ripristina ed elimina i backup del database e delle cartelle locali del Designer. Vedi [Backup](../production/backups.html). |
| **SSH** | La coppia di chiavi con cui l'app si collega a git, e gli host conosciuti. In **Connessioni** fino alla 7.13. Vedi [SSH](../repositories/authentication.html#ssh-with-the-generated-key). |
| **Sicurezza** | Dalla 7.14.0, le regole che proteggono l'istanza, in schede: **Accesso**, **Token**, **HTTPS**, **Intestazioni** ed **Espressioni**. Fino alla 7.13 queste impostazioni erano in **Generale**. Vedi [Variabili di sicurezza](../customization/security.html). |
| **Assistente chat** | Il fornitore di IA dell'assistente chat. In **Connessioni** fino alla 7.13. Vedi [Assistente chat](../chat/). |
| **MCP** | Il server MCP per gli agenti di IA. In **Connessioni** fino alla 7.13. Vedi [MCP](../mcp/). |

![Impostazioni > Generale](../assets/screenshots/settings.jpg)

### Backup

L'elenco dei backup, notturni e manuali: **Crea backup** ne crea uno subito, e il menu di una riga ha **Apri**, **Scarica**, **Ripristina** ed **Elimina**. Dalla 7.11.0 **Importa backup** porta qui un backup scaricato, di questo host o di un altro.

![Impostazioni > Backup](../assets/screenshots/backups.jpg)

### Ripristino

**Ripristina** mostra cosa contiene il backup, poi lo ripristina; **Crea un nuovo backup prima del ripristino (consigliato)** è spuntato per impostazione predefinita.

![Ripristino di un backup](../assets/screenshots/restore.jpg)

---

## Aspetto

Come appare l'istanza per tutti, e i messaggi che mostra.

| Pagina | A cosa serve |
|---|---|
| **Valori predefiniti** | Il tema, la lingua, la vista dei moduli, il fuso orario, il formato della data e la larghezza del menu degli utenti che non ne hanno scelto nessuno. Vedi [Valori predefiniti](../appearance.html#defaults). |
| **Branding** | Dalla 7.12.0 un'unica pagina con tre schede: il [nome](../appearance.html#name) dell'applicazione, il [logo](../appearance.html#logo) nell'intestazione e l'[icona](../appearance.html#icon) nella scheda del browser. |
| **Collegamenti** | Il link al Designer e, dalla 7.14.0, quello all'Osservabilità, e i tuoi link e menu nell'intestazione. Vedi [Collegamenti](../appearance.html#links). |
| **Etichette** | Etichette accanto al logo, come PRODUCTION ed EU. Vedi [Etichette](../appearance.html#labels). |
| **Annunci** | Messaggi sotto l'intestazione, ognuno dal suo inizio alla sua fine. Vedi [Annunci](../announcements.html). |

---

## Accesso

Chi può accedere, e cosa può fare una volta entrato.

| Pagina | A cosa serve |
|---|---|
| **Disclaimer** | Termini che ogni utente accetta una volta, e chi ha accettato quale versione. Vedi [Disclaimer](../disclaimer.html). |
| **Credenziali** | Gli account e i segreti usati da moduli, playbook e connessioni. In **Connessioni** fino alla 7.14. Vedi [Credenziali](../credentials.html). |
| **Utenti** | Gli utenti locali, e quelli LDAP e single sign-on. Vedi [Utenti e gruppi](../users-and-groups.html). |
| **Gruppi** | I gruppi locali, e quelli LDAP e single sign-on. Vedi [Utenti e gruppi](../users-and-groups/local-group.html). |
| **Ruoli** | I ruoli: chi li ha e cosa consentono. Vedi [Ruoli](../repositories/roles.html). |
| **Deleghe** | Chi approva per chi durante la sua assenza, dalla 7.12.0. Vedi [Gestire le deleghe](../profile/approvals/managing.html). |
| **LDAP** | Accesso con una directory LDAP o Active Directory. Vedi [LDAP](../authentication/ldap.html). |
| **SSO** | Single sign-on con provider Entra ID o OpenID Connect. Vedi [Autenticazione](../authentication/). |

![Accesso > LDAP, la directory principale](../assets/screenshots/ldap.jpg)

![Accesso > Credenziali, la scheda Accesso di una credenziale](../assets/screenshots/credentials.jpg)

---

## Connessioni

I sistemi che AnsibleForms raggiunge, e con cosa vi accede.

| Pagina | A cosa serve |
|---|---|
| **Repository** | I repository git da cui provengono i moduli e i playbook. Vedi [Repository Git](../repositories/). |
| **Registri** | I registri di container in cui vengono inviati gli ambienti di esecuzione, dalla 7.9.0. Vedi [Registri](../registries.html). |
| **Archivi di segreti** | HashiCorp Vault e CyberArk, da cui si possono leggere le credenziali. Vedi [Archivi di segreti](../secret-stores/). |
| **Database** | I database che i moduli interrogano, ognuno con la sua credenziale. Vedi [Database](../databases.html). |
| **Runner** | Dove girano i job: runner AnsibleForms per i playbook, e AWX e simili per i template. Vedi [runner](../runners.html). |
| **Builder** | I builder che costruiscono le immagini degli ambienti di esecuzione, dalla 7.9.0. Vedi [Builder AnsibleForms](../rte/builder.html). La scheda **Impostazioni** di ogni builder imposta il suo **Build simultanee max**. |
| **Notifiche** | Server SMTP, Slack, Microsoft Teams, Telegram e webhook. Vedi [Canali di notifica](../notification-channels.html). |
| **Syslog** | Server syslog che ricevono il log del server, il registro di audit, o entrambi. Vedi [Syslog](../production/logs.html#syslog). |
| **Tracciamento** | I collettori a cui viene inviata la traccia OpenTelemetry di ogni job, dalla 7.13.0. Vedi [Tracciamento](../production/tracing.html). |

---

## Osservabilità

Come sta l'istanza e cosa vi è successo, in **Osservabilità** nell'intestazione dalla 7.13.0. Le pagine qui sotto sono quelle della 7.14.0; vedi [Le pagine di osservabilità](../observability/).

| Pagina | Cosa mostra |
|---|---|
| [**Riepilogo**](../observability/summary.html) | Cosa richiede attenzione, i job di un periodo e il sistema a colpo d'occhio |
| [**Job**](../observability/jobs.html) | I job pianificati, in esecuzione e in attesa ora, e quelli terminati in un periodo |
| [**Topologia**](../observability/topology.html) | I nodi controller, i runner e i builder, e come è connesso ciascuno |
| [**Stato**](../observability/status.html) | Lo stato di salute dell'istanza e dei sistemi da cui dipende |
| [**Analisi**](../observability/insights.html) | **Esecuzioni dei moduli**, **Modifiche agli host**, **Errori degli host** e **Approvazioni**: il bilancio degli ultimi giorni |
| [**Risorse**](../observability/resources.html) | **Calcolo**, **Memoria**, **Rete** e **Archiviazione**: cosa usa il server |
| [**Connessioni**](../observability/connections.html) | **Repository**, **Runner**, **Builder** e **Notifiche**: se funzionano e tengono il passo |
| [**Registro di audit**](../observability/audit-log.html) | Chi ha cambiato cosa, e se era consentito |
| [**Log del server**](../production/logs.html) | Il log del server stesso, per la risoluzione dei problemi |

### Log del server

Le righe del log per il periodo scelto accanto al titolo, oggi all'apertura, le più recenti in cima e seguite man mano che vengono scritte. Schede e un grafico contano gli errori e gli avvisi, e un clic su un giorno del grafico mostra solo quel giorno. La casella di ricerca trova un testo nelle righe, e **Esporta CSV** salva quelle trovate. Vedi [La pagina Log del server](../production/logs.html#the-server-log-page).

![Osservabilità > Log del server](../assets/screenshots/logs.jpg)

---

## Documentazione API

**Documentazione API** nel menu di aiuto (il punto interrogativo nell'intestazione) porta alla Swagger UI dell'API REST su `/api/v2/docs`. Vedi [API](../api/).

![Interfaccia Swagger](../assets/screenshots/swagger.jpg)
