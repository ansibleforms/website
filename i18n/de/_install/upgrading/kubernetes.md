---
layout: default
title: "Kubernetes"
parent: "Aktualisieren"
nav_order: 4
translated_from: 4fb1f962b09645a1999473388ee9fa0d045c6813
---

# Kubernetes
{: .no_toc }

Eine mit dem Helm-Chart angelegte Installation aktualisieren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Jede Chart-Version deployt eine AnsibleForms-Version. Eine Aktualisierung installiert eine neuere Chart-Version mit Ihren bestehenden Values; die Daten auf den persistenten Volumes bleiben erhalten. Eine Aktualisierung, die nichts ändert, lässt die Pods unberührt.

---

## Vor der Aktualisierung

Bereiten Sie die Aktualisierung so vor, dass Sie zurückkehren können, falls etwas schiefgeht:

* **Erstellen Sie ein Backup** unter **Einstellungen → Backups**. Die neue Version aktualisiert das Datenbankschema bei ihrem ersten Start.
* **Sichern Sie die Datenbank** auch außerhalb des Clusters, wie [unten](#save-the-database): Ein [Zurücksetzen](#roll-back) lädt sie.
* **Ist Ihre Values-Datei eine vollständige Kopie** der Values des Charts? Sie behält die alten Images: siehe zuerst [Ihre Values-Datei](#your-values-file).
* **Lesen Sie das [Changelog](../changelog)** für die Versionen zwischen Ihrer und der neuen.
* **Wechsel auf eine neue Hauptversion?** Folgen Sie zuerst [Auf v7 aktualisieren](../upgrade-7.html).
* **Lesen Sie das [Changelog](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) des Charts** auf Änderungen an den Values.
* **Mit erzeugten Anmeldedaten** (`secrets.generate`) sichern Sie das Secret `<release>-secrets`: `ENCRYPTION_SECRET` lässt sich nicht wiederherstellen.
* **Sie kommen von 6.5?** Das Chart bekommt einen Runner und andere Einstellungen: siehe zuerst [Von 6.5 auf 7](#from-65-to-7).
* **Sie kommen von 7.2?** Der Runner im Server-Pod wechselt den Modus: siehe [Von 7.2 auf 7.3](#from-72-to-73).
* **Kommen Sie von 7.6 oder älter?** Das MySQL des Charts wechselt von 8.4 auf 9.7: siehe zuerst [Von 7.6 auf 7.7](#from-76-to-77).
* **Sie kommen von 7.8 oder älter?** Der Runner führt jeden Job in einem eigenen Pod aus: siehe [Von 7.8 auf 7.9](#from-78-to-79).
* **Sie kommen von 7.13 oder älter?** Der root-Benutzer von MySQL bleibt für jeden Host offen, bis Sie ihn schließen: siehe [Von 7.13 auf 7.14](#from-713-to-714).
* **Liegt `config.yaml` in einer ConfigMap** (`forms.configMap`)? Das ist ab 7.11.0 veraltet und wird in 8.0 nicht mehr gelesen: Bewahren Sie die Rollen, Kategorien und Konstanten in einem für sie verwendeten Repository auf.

### Die Datenbank sichern

Dies schreibt die Datenbank des eigenen MySQL des Charts in eine Datei. Ihre letzte Zeile lautet `-- Dump completed`, wenn sie vollständig ist:

```bash
kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
  sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --databases AnsibleForms' > ansibleforms-before.sql
```

### Ihre Values-Datei

Die Versionen der Images gehören zu den Values des Charts. Eine Values-Datei, die alle enthält, wie `helm show values` sie schreibt, fixiert die Images des Tages, an dem Sie sie angelegt haben: Die Aktualisierung meldet die neue Version, aber die alte läuft weiter. Behalten Sie nur die Values, die Sie geändert haben. Dies listet sie auf, als die Zeilen, die mit `>` beginnen:

```bash
diff <(helm show values ansibleforms/ansibleforms --version <the version the file was made from>) my_values.yaml
```

Kopieren Sie diese Zeilen, unter ihren übergeordneten Schlüsseln, in eine neue Datei und verwenden Sie von nun an diese. Ein Image, das Sie selbst gewählt haben, gehört ebenfalls hinein.

---

## Von 6.5 auf 7

Chart 7 fügt neben der App einen Runner hinzu und betreibt beide als uid 1000. Sein Changelog hat die ganze Liste unter [Upgrading from 6.x](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md); ab 7.9.0 kommen diese Punkte hinzu:

* Beginnen Sie mit einer Values-Datei, die [nur Ihre Änderungen](#your-values-file) enthält: Eine vollständige aus 6.5 behält das 6.5-Image und Probes, die die Datenbank nicht prüfen
* Führen Sie für MySQL 9.7 die Schritte von [Von 7.6 auf 7.7](#from-76-to-77) aus
* Lassen Sie `ANSIBLE_PATH` unter `applications.server.env`: Der Runner bekommt die Playbooks von der App
* Was die Playbooks außerhalb ihres Ordners lesen, etwa Rollen, Collections oder eine `ansible.cfg`, gehört in `containers.rte.podPerJob.mounts`: Jeder Job läuft in einem eigenen Pod
* Der Server läuft nur einmal: Entfernen Sie ein `replicas` über 1
* Mit Argo CD, Flux oder `helm template` setzen Sie `applications.server.env.ACCESS_TOKEN_SECRET` und `applications.rte.token`, die das Chart dort nicht erzeugen kann

---

## Von 7.2 auf 7.3

Chart 7.3.0 holt den Runner neben der App, bis Chart 7.9.0 den Node-Runner, aus dem Datenbankmodus, der in 7.3.0 als veraltet markiert und in 8.0.0 entfernt wird. Die App verbindet sich mit ihm auf `127.0.0.1` und hält einen WebSocket offen (`RTE_MODE=inbound`, siehe [Modi](../rte/modes.html)):

* Der Container `rte` bekommt kein `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET` oder `RTE_URL` mehr und nimmt die Dateien des Jobs vom gemeinsamen Volume (`RTE_FILES=local`)
* Der Config-Seed des Charts deklariert AnsibleForms-Anmeldedaten mit dem Token und der Adresse sowie den Runner, `rte_mode: inbound`, der sich damit anmeldet. Mit dem Seed des Charts ist nichts zu tun
* Mit `containers.rte.seedRunner: false` oder einem eigenen Config-Seed (`CONFIG_SEED_PATH`) fügt sich der Runner nicht mehr selbst hinzu. Deklarieren Sie ihn selbst, in Ihrem Seed oder unter **Verbindungen → Runner**: AnsibleForms-Anmeldedaten mit `http://127.0.0.1:<port>` und dem Token sowie einen Runner vom Typ AnsibleForms mit `rte_mode: inbound`, der sie nennt. Die Hinweise, die Helm nach der Aktualisierung ausgibt, zeigen wie

Das Chart installiert seit 7.3.0 mit `runner.enabled` auch einen einzelnen Runner (siehe [Ein Runner auf Kubernetes](../installation/kubernetes.html#a-runner-on-kubernetes)).

---

## Von 7.6 auf 7.7

Chart 7.7.0 betreibt MySQL 9.7, das LTS-Release nach 8.4. Die Datenbank wird an Ort und Stelle aktualisiert, wenn ihr Pod neu startet, sobald Sie diese Schritte ausgeführt haben, solange noch 8.4 läuft. Mit einer eigenen Datenbank (`mysql.enabled: false`) ist nichts zu tun:

1. Sichern Sie die Datenbank, wie vor jeder Aktualisierung
2. Listen Sie die Benutzer auf, die sich noch mit `mysql_native_password` anmelden, das MySQL 9 nicht mehr hat, und stellen Sie jeden von ihnen mit seinem eigenen Passwort auf `caching_sha2_password` um (`kubectl -n ansibleforms get deploy` nennt das Deployment von MySQL):

   ```bash
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Entfernen Sie `mysql_native_password=ON` aus `mysql.config` in Ihren Values, wenn Sie es hinzugefügt haben: Damit verweigert MySQL 9 den Start
4. Aktualisieren Sie das Release. Um vorerst bei 8.4 zu bleiben, setzen Sie `containers.mysql.image: mysql:8.4` in Ihren Values

---

## Von 7.8 auf 7.9

Chart 7.9.0 führt den [AnsibleForms-Runner](../rte/runner/) anstelle des Node-Runners aus, jeden Job in einem eigenen Pod (siehe [Das EE-Image wählen](../installation/kubernetes.html#4-choose-the-ee-image)):

* Playbook-Dateien vom geteilten Volume gehören ins Repository oder in `containers.rte.podPerJob.mounts`
* `containers.rte.podPerJob.enabled: false` behält den Node-Runner, jeden Job wie bisher in seinem Container
* `keepOnUninstall` behält Volumes und Schlüssel bei `helm uninstall`, siehe [Deinstallieren](../installation/kubernetes.html#uninstalling)

### Playbooks mit Rollen oder Collections vom Volume

Unter Docker bekommt jeder Job die Rollen und Collections des Volumes, in `/etc/ansible/roles` und `/etc/ansible/collections`. Unter Kubernetes bindet sein Pod nur ein, was [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-ee-image) aufführt: ein Playbook mit ihnen scheitert.

Binden Sie beide schreibgeschützt in jeden Pod eines Jobs ein, in Ihrer Values-Datei:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # im Container rte
          mountPath: /etc/ansible/roles                     # in jedem Pod eines Jobs
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

Ein Pfad muss zuerst auf dem Volume liegen, sonst legt Kubernetes einen leeren root-Ordner an: als `ansible.cfg` scheitert jeder Job.

---

## Von 7.13 auf 7.14

Chart 7.14.0 schließt den root-Benutzer von MySQL nur bei einer Neuinstallation, und ingress-nginx braucht keine eigenen Annotationen mehr:

* **Der root-Benutzer von MySQL**: Bei einer Installation, die ein Chart bis 7.13.0 angelegt hat, meldet sich root von jedem Host mit dem Datenbankpasswort der App an. MySQL liest diese Einstellungen nur bei einem leeren Datenverzeichnis, daher ändert die Aktualisierung dort nichts, und die App funktioniert weiter. Schließen Sie ihn nach einem Backup von Hand, mit den Schritten von [Closing root on an existing install](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/README.md#closing-root-on-an-existing-install) im README des Charts
* **Das root-Passwort**: Setzen Sie `applications.mysql.rootPassword` oder `containers.mysql.existingRootSecret` erst als letzten dieser Schritte. Sie ändern das Passwort in MySQL nicht, und die Befehle dieser Seite melden sich mit dem an, das sie angeben
* **ingress-nginx**: Das Chart setzt jetzt `proxy-body-size: 10g` und kein `rewrite-target` mehr. Ein eigenes `proxy-body-size` in `ingress.extraAnnotations` hat weiterhin Vorrang, entfernen Sie also ein niedrigeres (siehe [AnsibleForms öffnen](../installation/kubernetes.html#7-open-ansibleforms))

Mit einer eigenen Datenbank (`mysql.enabled: false`) gilt nur der letzte Punkt.

---

## 1. Die neue Chart-Version finden

Aktualisieren Sie das Chart-Repository und listen Sie die verfügbaren Chart-Versionen auf:

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. Das Release aktualisieren

Führen Sie denselben Befehl `helm upgrade` wie bei der Installation aus, mit Ihrer Values-Datei und der neuen Chart-Version:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <chart version>
```

Mit der OCI-Registry verwenden Sie `oci://ghcr.io/ansibleforms/charts/ansibleforms` als Chart.

---

## 3. Die Aktualisierung prüfen

Warten Sie auf die neuen Pods und listen Sie dann die Images auf, die sie ausführen. Jedes AnsibleForms-Image muss die neue Version haben; ein altes ist noch in [Ihrer Values-Datei](#your-values-file) fixiert:

```bash
kubectl -n ansibleforms get pods -w
kubectl -n ansibleforms get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```

Der Test des Charts prüft, ob die Webseite und der Port von MySQL antworten. Er prüft weder die Version noch die Anmeldung oder den Runner. Bis Chart 7.13.0 schlägt er fehl, wenn `BASE_URL` gesetzt ist:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

MySQL aktualisiert seine Dateien, wenn sich seine Version ändert. Erhöhen Sie bei einer langsamen Festplatte oder einer großen Datenbank zuerst `containers.mysql.startup.failureThreshold`, damit Kubernetes es nicht mittendrin neu startet.

In AnsibleForms zeigt **Hilfe → Info** die laufende Version, und **Observability → Übersicht → Status** zeigt den Zustand der Datenbank, des Schemas und der anderen Systeme, von denen AnsibleForms abhängt.

---

## Zurücksetzen

Der Weg zurück zu **7.11.0 oder neuer** braucht nur das alte Chart. Führen Sie ihn als Aktualisierung aus, nicht mit `helm rollback`:

```bash
helm upgrade ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <old chart version>
```

`helm rollback` bringt auch das alte MySQL-Image zurück. Von 7.7.0 oder neuer auf 7.6.x oder älter ist das MySQL 8.4, das die Dateien von 9.7 ablehnt: Helm meldet einen Erfolg, aber MySQL startet nicht. Haben Sie es bereits ausgeführt, bringt Schritt 5 unten MySQL zurück.

Eine **ältere Version** braucht auch ihre Datenbank und Konfiguration zurück (siehe [Zurück zu einer älteren Version](index.html#going-back-to-an-older-release)):

1. Suchen Sie das Backup, das AnsibleForms vor der Aktualisierung erstellt hat, mit der Beschreibung *Before the upgrade to* und der neuen Version:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent/backups && grep -H description */meta.yaml'
   ```

2. Legen Sie seine `config.yaml` und seine Formulare zurück und entfernen Sie den Ordner `roles`, den 7.11.0 hinzugefügt hat (unter 7.9.0 auch `categories` und `constants`), mit den seitdem darin gemachten Änderungen:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent && cp backups/<folder>/config.yaml config.yaml && rm -rf roles && cp -r backups/<folder>/forms/. forms/'
   ```

3. Stoppen Sie die App:

   ```bash
   kubectl -n ansibleforms scale deploy/ansibleforms-server --replicas=0
   kubectl -n ansibleforms wait --for=delete pod -l app.kubernetes.io/component=server --timeout=90s
   ```

4. Leeren Sie die Datenbank und laden Sie die Datei, die Sie [gesichert](#save-the-database) haben:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms"'
   kubectl -n ansibleforms exec -i deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < ansibleforms-before.sql
   ```

5. Installieren Sie das alte Chart, mit MySQL weiterhin auf 9.7, was auch die App wieder startet:

   ```bash
   helm upgrade ansibleforms ansibleforms/ansibleforms \
     --namespace ansibleforms \
     --values my_values.yaml \
     --version <old chart version> \
     --set containers.mysql.image=mysql:9.7
   ```

Behalten Sie `containers.mysql.image: mysql:9.7` in Ihren Values, solange Sie ein Chart betreiben, das älter als 7.7.0 ist.
