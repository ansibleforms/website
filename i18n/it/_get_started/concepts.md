---
layout: default
title: "Concetti"
nav_order: 3
translated_from: 47a680671c91cc1711e72bcf90416e2d6573f5e9
---

# Concetti
{: .no_toc }

I termini usati in questa documentazione, ognuno collegato alla sua pagina
{: .fs-6 .fw-300 }

---

## Glossario

I termini in ordine alfabetico:

| Termine | Significato |
|---|---|
| **[Runner AnsibleForms](rte/runner/)** | Il runner che esegue i playbook e i workflow, di tipo **AnsibleForms** nell'app; esegue ogni job in un container o pod proprio |
| **[Punto di approvazione](forms/approval.html)** | Una pausa in un job finché un numero sufficiente dei suoi approvatori non lo approva, o uno di loro non lo rifiuta |
| **[Builder](rte/builder.html)** | Un servizio che costruisce gli ambienti di esecuzione definiti nel Designer e ne invia le immagini a un registro; non esegue job |
| **[Categoria](repositories/categories.html)** | Un gruppo nell'albero dei moduli mostrato nella pagina Moduli, tenuto sotto `controller_categories:` |
| **[Config seed](seed/)** | Un file YAML (`CONFIG_SEED_PATH`) che dichiara gli oggetti di amministrazione, come runner e credenziali |
| **[Configurazione in git](repositories/config-as-code.html)** | Configurazione come codice: le impostazioni, l'accesso e le connessioni tenuti in un repository git, letti e scritti in entrambi i sensi |
| **[Costante](repositories/constants.html)** | Un valore che ogni modulo può indicare in un segnaposto, `$(NAME)`, tenuto sotto `controller_constants:` |
| **[Controller](how-it-works.html#architecture)** | Il server AnsibleForms: l'interfaccia web, l'API e il database che sta dietro; passa ogni job a un runner e non esegue nessun playbook da sé |
| **[Credenziale](credentials.html)** | Un login salvato, cifrato con `ENCRYPTION_SECRET`: un utente e una password (e host, porta, database), o dalla 7.3.0 l'indirizzo e i segreti di un servizio, come una directory LDAP, un provider SSO, un runner o un HashiCorp Vault |
| **[Designer](designer/)** | L'editor nel browser per categorie, costanti, moduli, playbook, inventari, file di variabili, workflow e ambienti di esecuzione, usato da una persona alla volta |
| **[Ambiente di esecuzione](runtime-environments.html)** | In breve EE: l'immagine in cui gira un job, con python, ansible-core e le collection (`ansibleforms-rte-full` o una tua) |
| **[Espressione](expressions/)** | JavaScript che calcola il valore di un campo, nel browser (`runLocal: true`) o sul server |
| **[Extravars](formfields/)** | Le variabili inviate al playbook o al template, costruite dai valori dei campi |
| **[Modulo](forms/)** | Una definizione YAML che raccoglie input ed esegue un playbook, un template o un workflow |
| **[Campo del modulo](formfields/)** | Un input di un modulo, come `text`, `enum` o `checkbox`; il suo valore diventa un'extravar |
| **[Job](jobs/)** | Un'esecuzione di un modulo, con il suo stato, le extravars e l'output, conservata nella cronologia dei job |
| **[Token di adesione](runners/list.html#join-tokens)** | Un token (`afj_...`) che approva subito un nuovo runner o builder, senza attendere un admin |
| **[Validazione all'avvio](launch-validation/)** | Il controllo che il server stesso fa di un avvio, delle sue regole e delle sue extravars, chiunque lo invii |
| **[Runner Node](rte/run.html)** | Il primo runner di AnsibleForms, il server avviato con `AF_ROLE=rte`, che esegue ogni playbook nel proprio container; deprecato, rimosso nella 8.0 |
| **[Canale di notifica](notification-channels.html)** | Un server di posta, un canale Slack o Teams, una chat Telegram o un webhook a cui vanno le notifiche e le richieste di approvazione |
| **[Cartella persistente](customization/paths.html)** | La cartella che contiene i file che AnsibleForms deve conservare tra riavvii e aggiornamenti |
| **[Segnaposto](expressions/placeholders.html)** | Un riferimento scritto `$(name)`, sostituito dal valore di un altro campo, di una costante o dell'utente corrente |
| **[Registro](registries.html)** | Il registro dei container a cui le immagini degli ambienti di esecuzione vengono inviate e da cui vengono scaricate |
| **[Repository](repositories/)** | Un remoto git che AnsibleForms clona e tiene aggiornato, per i moduli, i playbook o le impostazioni indicati dai suoi tipi di utilizzo |
| **[Ruolo](repositories/roles.html)** | Un insieme di utenti e gruppi; un modulo elenca i ruoli che possono vederlo ed eseguirlo, `default` per tutti |
| **[Opzione di ruolo](repositories/role-options.html)** | Un interruttore di un ruolo che permette una funzionalità ai suoi membri, come `showDesigner` o `allowJobRelaunch` |
| **[Runner](runners.html)** | Dove gira un job, aggiunto in **Connessioni > Runner**: un runner AnsibleForms per i playbook, o AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins per template e job. Un modulo ne sceglie uno con `runner:`, o gira sul runner predefinito del suo tipo |
| **[Pianificazione](jobs/schedules.html)** | Un modulo impostato per essere eseguito in seguito, una volta a un'ora scelta o ripetutamente |
| **[Archivio di segreti](secret-stores/)** | Una connessione a HashiCorp Vault o CyberArk che fornisce l'utente e la password di una credenziale |
| **[Subform](forms/subform.html)** | Un insieme riutilizzabile di campi che descrive le righe di un campo `list` o l'oggetto di un campo `yaml` |
| **[Worker](production/scaling.html#roles)** | Il lavoro in background del controller, come le pianificazioni, i backup e le sincronizzazioni dei repository; un processo a sé quando ci sono più nodi del controller |
| **[Workflow](workflows/)** | Un grafo di playbook, approvazioni e altri workflow collegati in caso di successo, di fallimento o sempre, con la sintassi di AWX |
{: .terms }
