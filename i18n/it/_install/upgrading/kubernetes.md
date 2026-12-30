---
layout: default
title: "Kubernetes"
parent: "Aggiornamento"
nav_order: 4
translated_from: 4fb1f962b09645a1999473388ee9fa0d045c6813
---

# Kubernetes
{: .no_toc }

Aggiorna un'installazione fatta con il chart Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Ogni versione del chart distribuisce una release di AnsibleForms. Un aggiornamento installa una versione più recente del chart con i tuoi valori esistenti; i dati sui volumi persistenti vengono conservati. Un aggiornamento che non cambia nulla lascia intatti i pod.

---

## Prima di aggiornare

Prepara l'aggiornamento in modo da poter tornare indietro se qualcosa va storto:

* **Fai un backup** in **Impostazioni → Backup**. La nuova release aggiorna lo schema del database al suo primo avvio.
* **Salva il database** anche fuori dal cluster, come descritto [sotto](#save-the-database): serve per [tornare indietro](#roll-back).
* **Il tuo file dei valori è una copia completa** di quello del chart? Mantiene le vecchie immagini: vedi prima [Il tuo file dei valori](#your-values-file).
* **Leggi il [changelog](../changelog)** delle release tra la tua versione e quella nuova.
* **Passi a una nuova major?** Segui prima [Aggiornare alla v7](../upgrade-7.html).
* **Leggi il [changelog](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) del chart** per le modifiche ai valori.
* **Con credenziali generate** (`secrets.generate`), fai il backup del Secret `<release>-secrets`: `ENCRYPTION_SECRET` non si può recuperare.
* **Arrivi dalla 6.5?** Il chart riceve un runner e altre impostazioni: vedi prima [Dalla 6.5 alla 7](#from-65-to-7).
* **Arrivi dalla 7.2?** Il runner nel pod del server cambia modalità: vedi [Dalla 7.2 alla 7.3](#from-72-to-73).
* **Arrivi dalla 7.6 o precedente?** Il MySQL del chart passa dalla 8.4 alla 9.7: vedi prima [Dalla 7.6 alla 7.7](#from-76-to-77).
* **Arrivi dalla 7.8 o precedente?** Il runner esegue ogni job in un pod tutto suo: vedi [Dalla 7.8 alla 7.9](#from-78-to-79).
* **Arrivi dalla 7.13 o precedente?** Il root di MySQL resta aperto a qualsiasi host finché non lo chiudi: vedi [Dalla 7.13 alla 7.14](#from-713-to-714).
* **`config.yaml` è in una ConfigMap** (`forms.configMap`)? È deprecato dalla 7.11.0 e non viene più letto nella 8.0: tieni i ruoli, le categorie e le costanti in un repository usato per loro.

### Salva il database

Questo comando scrive in un file il database del MySQL del chart stesso. La sua ultima riga è `-- Dump completed` quando è completo:

```bash
kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
  sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --databases AnsibleForms' > ansibleforms-before.sql
```

### Il tuo file dei valori

Le versioni delle immagini fanno parte dei valori del chart. Un file dei valori che li contiene tutti, come lo scrive `helm show values`, fissa le immagini del giorno in cui l'hai creato: l'aggiornamento riporta la nuova versione, ma la vecchia release resta in esecuzione. Tieni solo i valori che hai cambiato. Questo comando li elenca, sono le righe che iniziano con `>`:

```bash
diff <(helm show values ansibleforms/ansibleforms --version <the version the file was made from>) my_values.yaml
```

Copia quelle righe, sotto le loro chiavi superiori, in un nuovo file, e da ora in poi usa quello. Anche un'immagine che hai scelto tu va lì.

---

## Dalla 6.5 alla 7

Il chart 7 aggiunge un runner accanto all'app, ed esegue entrambi come uid 1000. Il suo changelog ha l'elenco completo sotto [Upgrading from 6.x](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md); dalla 7.9.0 si aggiungono questi punti:

* Parti da un file dei valori con [solo le tue modifiche](#your-values-file): uno completo della 6.5 mantiene l'immagine 6.5, e delle probe che non controllano il database
* Esegui i passi di [Dalla 7.6 alla 7.7](#from-76-to-77) per MySQL 9.7
* Lascia `ANSIBLE_PATH` sotto `applications.server.env`: il runner riceve i playbook dall'app
* Ciò che i playbook leggono fuori dalla loro cartella, come ruoli, collection o un `ansible.cfg`, va in `containers.rte.podPerJob.mounts`: ogni job viene eseguito in un pod tutto suo
* Il server gira in una sola istanza: rimuovi un `replicas` superiore a 1
* Con Argo CD, Flux o `helm template`, imposta `applications.server.env.ACCESS_TOKEN_SECRET` e `applications.rte.token`, che lì il chart non può creare

---

## Dalla 7.2 alla 7.3

Il chart 7.3.0 porta il runner accanto all'app, il runner Node fino al chart 7.9.0, fuori dalla modalità database, deprecata nella 7.3.0 e rimossa nella 8.0.0. L'app lo contatta su `127.0.0.1` e tiene aperto un WebSocket (`RTE_MODE=inbound`, vedi [Modalità](../rte/modes.html)):

* Il container `rte` non riceve più `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET` né `RTE_URL`, e prende i file del job dal volume condiviso (`RTE_FILES=local`)
* Il config seed del chart dichiara una credenziale AnsibleForms con il token e l'indirizzo, e il runner, `rte_mode: inbound`, che accede con essa. Con il seed del chart, non c'è nulla da fare
* Con `containers.rte.seedRunner: false`, o con un tuo config seed (`CONFIG_SEED_PATH`), il runner non si aggiunge più da solo. Dichiaralo tu, nel tuo seed o in **Connessioni → Runner**: una credenziale AnsibleForms con `http://127.0.0.1:<port>` e il token, e un runner di tipo AnsibleForms con `rte_mode: inbound` che la nomina. Le note che Helm stampa dopo l'aggiornamento mostrano come

Dalla 7.3.0 il chart installa anche un runner da solo, con `runner.enabled` (vedi [Un runner su Kubernetes](../installation/kubernetes.html#a-runner-on-kubernetes)).

---

## Dalla 7.6 alla 7.7

Il chart 7.7.0 esegue MySQL 9.7, la release LTS successiva alla 8.4. Il database si aggiorna sul posto quando il suo pod si riavvia, una volta che hai eseguito questi passi mentre gira ancora la 8.4. Con un database tuo (`mysql.enabled: false`), non c'è nulla da fare:

1. Fai il backup del database, come prima di ogni aggiornamento
2. Elenca gli utenti che accedono ancora con `mysql_native_password`, che MySQL 9 non ha più, e porta ciascuno a `caching_sha2_password` con la sua password (`kubectl -n ansibleforms get deploy` mostra il nome del deployment di MySQL):

   ```bash
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Togli `mysql_native_password=ON` da `mysql.config` nei tuoi valori, se l'avevi aggiunto: con esso MySQL 9 si rifiuta di avviarsi
4. Aggiorna la release. Per restare per ora sulla 8.4, imposta `containers.mysql.image: mysql:8.4` nei tuoi valori

---

## Dalla 7.8 alla 7.9

Il chart 7.9.0 esegue il [runner AnsibleForms](../rte/runner/) al posto del runner Node, ogni job in un pod tutto suo (vedi [Scegli l'immagine EE](../installation/kubernetes.html#4-choose-the-ee-image)):

* File del playbook sul volume condiviso: nel suo repository o in `containers.rte.podPerJob.mounts`
* `containers.rte.podPerJob.enabled: false` mantiene il runner Node, ogni job nel suo container come prima
* `keepOnUninstall` conserva volumi e chiavi con `helm uninstall`, vedi [Disinstallazione](../installation/kubernetes.html#uninstalling)

### Playbook che usano ruoli o collection del volume

Su Docker ogni job riceve i ruoli e le collection del volume, in `/etc/ansible/roles` e `/etc/ansible/collections`. Su Kubernetes il pod di un job monta solo ciò che elenca [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-ee-image), e un playbook che li usa fallisce.

Montali nel pod di ogni job, in sola lettura, nel tuo file dei valori:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # nel container rte
          mountPath: /etc/ansible/roles                     # nel pod di ogni job
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

Un percorso deve esistere prima sul volume, o Kubernetes crea una cartella vuota di root: come `ansible.cfg`, blocca ogni job.

---

## Dalla 7.13 alla 7.14

Il chart 7.14.0 chiude il root di MySQL solo in una nuova installazione, e ingress-nginx non richiede più annotazioni tue:

* **Il root di MySQL**: in un'installazione fatta da un chart fino al 7.13.0, root accede da qualsiasi host con la password del database dell'app. MySQL legge queste impostazioni solo su una cartella dei dati vuota, quindi l'aggiornamento lì non cambia nulla e l'app continua a funzionare. Chiudilo a mano, dopo un backup, con i passi di [Closing root on an existing install](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/README.md#closing-root-on-an-existing-install) nel README del chart
* **La password di root**: imposta `applications.mysql.rootPassword` o `containers.mysql.existingRootSecret` solo come ultimo di quei passi. Non cambiano la password in MySQL, e i comandi di questa pagina accedono con quella che indicano
* **ingress-nginx**: il chart ora imposta `proxy-body-size: 10g` e non imposta più `rewrite-target`. Un tuo `proxy-body-size` in `ingress.extraAnnotations` prevale comunque, quindi rimuovine uno più basso (vedi [Apri AnsibleForms](../installation/kubernetes.html#7-open-ansibleforms))

Con un database tuo (`mysql.enabled: false`), vale solo l'ultimo punto.

---

## 1. Trova la nuova versione del chart

Aggiorna il repository del chart ed elenca le versioni del chart disponibili:

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. Aggiorna la release

Esegui lo stesso comando `helm upgrade` dell'installazione, con il tuo file dei valori e la nuova versione del chart:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <chart version>
```

Con il registry OCI, usa `oci://ghcr.io/ansibleforms/charts/ansibleforms` come chart.

---

## 3. Controlla l'aggiornamento

Aspetta i nuovi pod, poi elenca le immagini che eseguono. Ogni immagine di AnsibleForms deve avere la nuova versione; una vecchia è ancora fissata nel [tuo file dei valori](#your-values-file):

```bash
kubectl -n ansibleforms get pods -w
kubectl -n ansibleforms get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```

Il test del chart controlla che la pagina web e la porta di MySQL rispondano. Non controlla la versione, l'accesso né il runner. Fino al chart 7.13.0 fallisce quando `BASE_URL` è impostato:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

MySQL aggiorna i suoi file quando la sua versione cambia. Su un disco lento o con un database grande, aumenta prima `containers.mysql.startup.failureThreshold`, così Kubernetes non lo riavvia a metà.

In AnsibleForms, **Aiuto → Informazioni** mostra la versione in esecuzione, e **Osservabilità → Panoramica → Stato** mostra lo stato di salute del database, dello schema e degli altri sistemi da cui dipende AnsibleForms.

---

## Tornare indietro

Tornare alla **7.11.0 o a una più recente** richiede solo il vecchio chart. Fallo come un aggiornamento, invece che con `helm rollback`:

```bash
helm upgrade ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <old chart version>
```

`helm rollback` riporta anche la vecchia immagine MySQL. Dalla 7.7.0 o più recente alla 7.6.x o più vecchia si tratta di MySQL 8.4, che rifiuta i file della 9.7: Helm segnala un successo, ma MySQL non si avvia. Se l'hai già eseguito, il passo 5 qui sotto rimette in funzione MySQL.

Una **release più vecchia** ha bisogno anche del suo database e della sua configurazione (vedi [Tornare a una release più vecchia](index.html#going-back-to-an-older-release)):

1. Trova il backup che AnsibleForms ha fatto prima dell'aggiornamento, descritto come *Before the upgrade to* e la nuova versione:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent/backups && grep -H description */meta.yaml'
   ```

2. Rimetti il suo `config.yaml` e i suoi moduli, e rimuovi la cartella `roles` aggiunta dalla 7.11.0 (sotto la 7.9.0 anche `categories` e `constants`), con le modifiche fatte al loro interno da allora:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent && cp backups/<folder>/config.yaml config.yaml && rm -rf roles && cp -r backups/<folder>/forms/. forms/'
   ```

3. Ferma l'app:

   ```bash
   kubectl -n ansibleforms scale deploy/ansibleforms-server --replicas=0
   kubectl -n ansibleforms wait --for=delete pod -l app.kubernetes.io/component=server --timeout=90s
   ```

4. Svuota il database e carica il file che hai [salvato](#save-the-database):

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms"'
   kubectl -n ansibleforms exec -i deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < ansibleforms-before.sql
   ```

5. Installa il vecchio chart, mantenendo MySQL sulla 9.7, cosa che riavvia anche l'app:

   ```bash
   helm upgrade ansibleforms ansibleforms/ansibleforms \
     --namespace ansibleforms \
     --values my_values.yaml \
     --version <old chart version> \
     --set containers.mysql.image=mysql:9.7
   ```

Mantieni `containers.mysql.image: mysql:9.7` nei tuoi valori finché esegui un chart più vecchio del 7.7.0.
