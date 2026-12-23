---
layout: default
title: "Kubernetes"
parent: "Aggiornamento"
nav_order: 4
translated_from: 06ca93b0794bea35157131a67d87d5960d8f503b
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
* **Leggi il [changelog](../changelog)** delle release tra la tua versione e quella nuova.
* **Passi a una nuova major?** Segui prima [Aggiornare alla v7](../upgrade-7.html).
* **Leggi il [changelog](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) del chart** per le modifiche ai valori.
* **Con credenziali generate** (`secrets.generate`), fai il backup del Secret `<release>-secrets`: `ENCRYPTION_SECRET` non si può recuperare.
* **Arrivi dalla 7.2?** Il runner nel pod del server cambia modalità: vedi [Dalla 7.2 alla 7.3](#from-72-to-73).
* **Arrivi dalla 7.6 o precedente?** Il MySQL del chart passa dalla 8.4 alla 9.7: vedi prima [Dalla 7.6 alla 7.7](#from-76-to-77).
* **Arrivi dalla 7.8?** Il runner esegue ogni job in un pod tutto suo: vedi [Dalla 7.8 alla 7.9](#from-78-to-79).
* **`config.yaml` è in una ConfigMap** (`forms.configMap`)? È deprecato dalla 7.11.0 e non viene più letto nella 8.0: tieni i ruoli, le categorie e le costanti in un repository usato per loro.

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

Aspetta i nuovi pod, poi esegui il test del chart, che controlla sia il server web sia la connessione al database:

```bash
kubectl -n ansibleforms get pods -w
helm test ansibleforms --namespace ansibleforms --logs
```

In AnsibleForms, **Aiuto → Informazioni** mostra la versione in esecuzione, e **Impostazioni → Stato** mostra lo stato di salute del database, dello schema e degli altri sistemi da cui dipende AnsibleForms.

---

## Tornare indietro

Helm conserva la cronologia della release. Per tornare alla revisione precedente:

```bash
helm history ansibleforms --namespace ansibleforms
helm rollback ansibleforms --namespace ansibleforms
```

Se non si avvia sul database aggiornato, ripristina il tuo backup (vedi il [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart).
