---
layout: default
title: "Kubernetes"
parent: "Installation"
nav_order: 4
translated_from: a14e1ee987a74b0dfa7057a8b6ca8c6e31afd8d8
---

# Kubernetes
{: .no_toc }

AnsibleForms und seine MySQL-Datenbank mit dem Helm-Chart installieren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Das Helm-Chart deployt AnsibleForms mit MySQL und dem Runner, der seine Playbooks ausführt (siehe die [Values-Referenz](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md)). Der [Installer](installer.html) installiert das Chart ebenfalls, anhand weniger Fragen, und aktualisiert auch ein Release, das er nicht installiert hat. Dasselbe Chart installiert auch einen einzelnen Runner oder Builder, für ein AnsibleForms, das anderswo läuft (siehe [Ein Runner auf Kubernetes](#a-runner-on-kubernetes) und [Ein Builder auf Kubernetes](#a-builder-on-kubernetes)).

---

## Voraussetzungen

Bevor Sie beginnen, benötigen Sie:

* **Kubernetes-Cluster** : mit einem `kubectl`, das so konfiguriert ist, dass es ihn erreicht
* **Helm 3** : um das Chart zu installieren und zu aktualisieren
* **Speicher** : eine StorageClass für dynamische Bereitstellung oder vorab angelegte PersistentVolumes
* **Ingress-Controller** : um AnsibleForms über einen Ingress erreichbar zu machen, der Standard des Charts; ohne einen setzen Sie `ingress.enabled: false`

---

## 1. Die Chart-Values holen

Holen Sie die Standard-Values des Charts in eine Datei zum Nachschlagen, aus dem Chart-Repository oder aus der OCI-Registry:

<div class="af-tabs" data-tab-group="helmsource">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="repo" aria-selected="true">Chart-Repository</button>
<button type="button" role="tab" class="af-tab" data-tab="oci" aria-selected="false">OCI-Registry</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="repo" markdown="1">

```bash
helm repo add ansibleforms https://ansibleforms.com/helm-charts/
helm repo update
helm show values ansibleforms/ansibleforms > default_values.yaml
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="oci" markdown="1" hidden>

Kein Repository hinzuzufügen: Das Chart wird aus der GitHub Container Registry gezogen.

```bash
helm show values oci://ghcr.io/ansibleforms/charts/ansibleforms > default_values.yaml
```

</div>
</div>

Legen Sie dann eine eigene Datei `my_values.yaml` an, mit **nur den Values, die Sie ändern**, wie die nächsten Schritte zeigen. Die Standardwerte enthalten die Version jedes Images, daher würde eine vollständige Kopie nach einer [Aktualisierung](../upgrading/kubernetes.html#your-values-file) die alte Version weiterlaufen lassen.

---

## 2. Den Speicher konfigurieren

Sowohl AnsibleForms als auch MySQL speichern ihre Daten auf einem persistenten Volume. Setzen Sie für jedes die StorageClass und die Größe:

```yaml
storages:
  server:
    className: longhorn
    size: 5Gi
    accessMode: ReadWriteOnce
  mysql:
    className: longhorn
    size: 5Gi
    accessMode: ReadWriteOnce
```

Ein leerer `className` verwendet die Standard-StorageClass des Clusters. Der Zugriffsmodus ist standardmäßig `ReadWriteMany`, den viele Storage-Klassen nicht anbieten; `ReadWriteOnce` reicht bei einer einzelnen Replika. Für vorab angelegte PersistentVolumes siehe das [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) des Charts.

---

## 3. Die Anmeldedaten setzen

AnsibleForms braucht ein Admin-Konto, ein Datenbankpasswort und ein `ENCRYPTION_SECRET`, den Schlüssel, der die in AnsibleForms gespeicherten Anmeldedaten verschlüsselt. Um diesen Schlüssel später zu ändern, setzen Sie [`ENCRYPTION_SECRET_PREVIOUS`](../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) für einen Start auf den alten: Jedes gespeicherte Secret wird dann mit dem neuen Schlüssel neu verschlüsselt. Sie können sie auf eine von drei Arten angeben:

<div class="af-tabs" data-tab-group="helmcreds">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="values" aria-selected="true">In der Values-Datei</button>
<button type="button" role="tab" class="af-tab" data-tab="generate" aria-selected="false">Vom Chart erzeugt</button>
<button type="button" role="tab" class="af-tab" data-tab="existing" aria-selected="false">Bestehendes Secret</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="values" markdown="1">

Setzen Sie sie in `my_values.yaml`. Das Chart speichert sie in einem Secret namens `<release>-secrets`:

```yaml
applications:
  server:
    env:
      ADMIN_USERNAME: admin
      ADMIN_PASSWORD: a-strong-password
      ENCRYPTION_SECRET: a-random-string-of-32-characters
  mysql:
    password: a-strong-database-password
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="generate" markdown="1" hidden>

Lassen Sie das Chart bei der ersten Installation alles erzeugen, was Sie nicht angeben. Es behält danach bei jeder Aktualisierung dieselben Werte:

```bash
--set secrets.generate=true
```

Das funktioniert nicht mit Argo CD oder Flux, die das Chart ohne Zugriff auf den Cluster rendern (siehe [Argo CD und Flux](#argo-cd-and-flux)). Das erzeugte Secret überlebt `helm uninstall`; sichern Sie es, denn `ENCRYPTION_SECRET` lässt sich nicht wiederherstellen.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="existing" markdown="1" hidden>

Lassen Sie das Chart auf ein Secret zeigen, das Sie selbst verwalten, zum Beispiel mit External Secrets, Sealed Secrets oder SOPS. Das Chart legt dann keines an:

```yaml
secrets:
  existingSecret: ansibleforms-credentials
```

Das Secret muss `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET`, `ADMIN_USERNAME` und `ADMIN_PASSWORD` enthalten.

</div>
</div>

**Der root-Benutzer von MySQL.** Bei einer Neuinstallation ab Chart 7.14.0 meldet sich root am MySQL des Charts nur aus dessen Pod an, mit einem eigenen Passwort. Das Chart erzeugt es einmal im Secret `<release>-keys`, auch mit `secrets.existingSecret`. Um es selbst zu wählen, setzen Sie `applications.mysql.rootPassword` oder nennen Sie in `containers.mysql.existingRootSecret` ein eigenes Secret mit dem Schlüssel `MYSQL_ROOT_PASSWORD`; MySQL übernimmt es nur beim ersten Start. Solange `applications.mysql.user` `root` ist, und bei einer Installation, die ein älteres Chart angelegt hat, hat root das Datenbankpasswort und meldet sich von jedem Host an: siehe [Von 7.13 auf 7.14](../upgrading/kubernetes.html#from-713-to-714).

### Argo CD und Flux

Beide rendern das Chart mit `helm template`, wo es nicht zurücklesen kann, was es erzeugt hat. Es verweigert dann das Rendern, bis Sie neben den Anmeldedaten oben auch diese Werte setzen:

| Wert | Was zu setzen ist |
|---|---|
| `applications.mysql.user` | Der Datenbankbenutzer: `ansibleforms` bei einer Neuinstallation, `root` bei einem Release, das Chart 6.x installiert hat |
| `applications.server.env.ACCESS_TOKEN_SECRET` | Der Schlüssel, der die Sitzungen signiert, eine lange Zufallszeichenfolge |
| `applications.rte.token` | Das Token zwischen App und Runner, mindestens 16 Zeichen, oder `containers.rte.existingTokenSecret`, ein Secret, das es enthält |

Bei einer Neuinstallation ab Chart 7.14.0 setzen Sie auch `applications.mysql.rootPassword` oder `containers.mysql.existingRootSecret`. Das Chart verweigert ohne sie nicht das Rendern, kann dort aber kein root-Passwort erzeugen: Der root-Benutzer von MySQL bekommt dann das Datenbankpasswort, weiterhin nur aus dem Pod heraus.

---

## 4. Das EE-Image wählen

AnsibleForms 7 führt selbst kein Playbook aus: Das tut ein Runner (siehe [Wie ein Job läuft](../run/)). Das Chart betreibt einen als zweiten Container im Server-Pod (`containers.rte`) und registriert ihn als Standard-Runner `rte`, sodass Playbook-Formulare ohne jede Einrichtung funktionieren. Seit 7.3.0 verbindet sich die App mit ihm auf `127.0.0.1` und hält einen WebSocket offen (`RTE_MODE=inbound`, siehe [Modi](../rte/modes.html)): Der Runner bekommt keine Datenbankeinstellungen und keinen Verschlüsselungsschlüssel. Der Config-Seed des Charts deklariert Anmeldedaten vom Typ AnsibleForms mit dem Token und dieser Adresse sowie den Runner, Modus inbound, der sich damit anmeldet. Dieser Runner ist der [AnsibleForms-Runner](../rte/runner/), der jeden Job in einem eigenen Pod ausführt, im Namespace des Release und aus dem Image einer Ausführungsumgebung, `containers.rte.image`; der Pod wird entfernt, sobald der Job endet. Die App sendet die Dateien des Jobs über den Socket, sodass jeder Job in einem sauberen Container startet und kein gemeinsames Volume braucht. Das Chart fügt den ServiceAccount, die Role und das RoleBinding hinzu, die der Runner braucht (siehe [Der Runner auf Kubernetes](../rte/runner/kubernetes.html#with-helm)), und nur der Container des Runners bekommt ihr Token, nie die App.

Das Standard-Image, `ghcr.io/ansibleforms/ansibleforms-rte-full`, enthält ansible mit seinen Collections und die Python-Bibliotheken, die das 6.5-Image hatte. Für mehr oder weniger bauen Sie ein eigenes auf einer der drei Image-Schichten (`ansibleforms-rte-base`, `-rte-core` oder `-rte-full`, siehe [Die EE-Images](../rte/images.html)) und lassen das Chart darauf zeigen:

```yaml
containers:
  rte:
    image: registry.example.com/my-rte:7       # das Image, das die Pods der Jobs ausführen
    podPerJob:
      enabled: true                             # false: der Node-Runner, jeder Job in seinem Container
      image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
      mounts: []
applications:
  rte:
    env:
      ANSIBLE_PATH: /app/dist/persistent/playbooks
```

**Die Volumes in den Jobs.** Der Pod eines Jobs bindet kein Volume ein, es sei denn, `containers.rte.podPerJob.mounts` führt eines auf: Sein Playbook sieht die Dateien, die der Job mitbringt (das Playbook, sein Repository, sein Inventar), und was sein Image enthält. Jeder Eintrag gibt dem Pod jedes Jobs einen Pfad des Containers des Runners, schreibgeschützt, außer mit `readWrite`:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # im Container des Runners
          mountPath: /home/node/.ssh         # in jedem Pod eines Jobs
        - path: /app/dist/persistent/vars
          mountPath: /vars
          readWrite: true
```

Der Pfad liegt auf einem der Volumes des Containers des Runners: dem der App, unter `/app/dist/persistent` und `/home/node/.ssh`, oder einem Secret oder einer ConfigMap aus `extraVolumes`, eingebunden mit `containers.rte.extraVolumeMounts`. Ein Claim, der nur `ReadWriteOnce` ist, bindet den Pod jedes Jobs an den Node des Pods des Runners; mit `ReadWriteMany` können sie auf jedem Node laufen.

**Die Jobs platzieren.** Ab Runner 7.10.0 nimmt `containers.rte.podPerJob` `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` und `resources` für die Pods der Jobs an, wie `containers.server` sie für den Server-Pod annimmt, wo `resources` den Container der App bemisst (den des Runners bemisst `containers.rte.resources`). Die `resources` der Jobs gelten für beide Container eines Jobs, den des Jobs und seinen Init-Container `agent`; ohne sie fordern sie nichts an, und ein LimitRange des Namespaces gibt ihnen seine Standardwerte. Ein Wert von `nodeSelector` ist ein String: Setzen Sie eine Zahl oder einen booleschen Wert in Anführungszeichen, etwa `zone: '01'`:

```yaml
containers:
  rte:
    podPerJob:
      nodeSelector:
        workload: jobs
      tolerations:
        - key: workload
          operator: Equal
          value: jobs
          effect: NoSchedule
      resources:
        requests: { cpu: 250m, memory: 512Mi }
        limits: { cpu: '2', memory: 2Gi }
```

Ein Claim `ReadWriteOnce` in `mounts` bindet die Jobs weiterhin an den Node des Runners, der dann auch diese Werte erfüllen muss (siehe [Die Pods der Jobs platzieren](../rte/runner/kubernetes.html#placing-the-jobs-pods)).

**Jobs auf einem neuen Node.** Ein Node, den ein Autoscaler gerade hinzugefügt hat, kann die Verbindung des Runners zum Pod eines Jobs einen Moment lang ablehnen. Ab 7.11.0 versucht der Runner es erneut, wie es diese Werte von `containers.rte.podPerJob` festlegen:

| Value | Was er bewirkt |
|---|---|
| `attachRetrySeconds` | Wie lange er es erneut versucht, in Sekunden: standardmäßig 120, von 0 bis 3600, `0` für keinen neuen Versuch |
| `attachBackoffSeconds` | Die längste Wartezeit zwischen zwei Versuchen, in Sekunden: standardmäßig 2, von 1 bis 60 |

**Der Node-Runner.** `containers.rte.podPerJob.enabled: false` führt den [Node-Runner](../rte/run.html) selbst aus `containers.rte.image` aus, genau wie bisher: Jeder Job läuft in dessen eigenem Container, auf dem Volume der App, und das Chart rendert keinen ServiceAccount, keine Role und kein RoleBinding.

**Upgrade vom Node-Runner.** Ein Chart bis 7.8.0 führte den Node-Runner aus. Die Jobs laufen jetzt in eigenen Pods statt im Container des Runners auf dem Volume der App. Ein Playbook, das Dateien von diesem Volume außerhalb seines Repositorys las, etwa den SSH-Schlüssel unter `/home/node/.ssh` oder Variablendateien unter `/app/dist/persistent`, braucht sie in seinem Repository oder seinem Image, als Anmeldedaten des Formulars oder in `mounts` aufgeführt. Um den Node-Runner zu behalten, setzen Sie `containers.rte.podPerJob.enabled: false` vor der Aktualisierung.

Das Token zwischen App und Runner und der Schlüssel, der die Sitzungen signiert, werden bei der ersten Installation im Secret `<release>-keys` erzeugt und bei jeder Aktualisierung beibehalten. Mit einem eigenen Config-Seed fügen Sie diese Anmeldedaten und diesen Runner dort hinzu: die Hinweise, die Helm nach der Installation ausgibt, zeigen wie (siehe das [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) des Charts).

---

## 5. Das Chart installieren

Installieren Sie das Chart mit Ihren Values in einen eigenen Namespace:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

Mit der OCI-Registry verwenden Sie `oci://ghcr.io/ansibleforms/charts/ansibleforms` als Chart. In allem, was unbeaufsichtigt läuft, fixieren Sie die Chart-Version mit `--version`, damit nie von selbst ein neues Release installiert wird.

---

## 6. Die Installation prüfen

Das Chart enthält einen Test, der prüft, ob die Webseite und der Port von MySQL antworten:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

Der Test endet mit `OK`, wenn beide antworten. Er versucht weder eine Anmeldung noch einen Job und prüft nur das eigene MySQL des Charts. Bis Chart 7.13.0 schlägt er fehl, wenn `BASE_URL` gesetzt ist, obwohl AnsibleForms funktioniert.

---

## 7. AnsibleForms öffnen

Wie Sie AnsibleForms erreichen, hängt davon ab, wie der Server veröffentlicht ist:

<div class="af-tabs" data-tab-group="helmaccess">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="portforward" aria-selected="true">Port-Forward</button>
<button type="button" role="tab" class="af-tab" data-tab="loadbalancer" aria-selected="false">LoadBalancer</button>
<button type="button" role="tab" class="af-tab" data-tab="ingress" aria-selected="false">Ingress</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="portforward" markdown="1">

Mit dem Standarddienst `ClusterIP` und ohne den Ingress (`ingress.enabled: false`) ist nichts außerhalb des Clusters erreichbar. Leiten Sie einen lokalen Port weiter, um einen Blick darauf zu werfen:

```bash
kubectl -n ansibleforms port-forward svc/ansibleforms-server 8080:80
```

Öffnen Sie dann `http://127.0.0.1:8080/`.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="loadbalancer" markdown="1" hidden>

Setzen Sie `services.server.type: LoadBalancer` (optional mit einer festen Adresse in `services.server.loadbalancer.ip`) und warten Sie, bis der Dienst seine Adresse erhält:

```bash
kubectl -n ansibleforms get svc ansibleforms-server -w
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ingress" markdown="1" hidden>

Das Chart legt standardmäßig einen Ingress an, mit einem Platzhalter als Hostnamen. Setzen Sie den Namen, der zu Ihrem Ingress-Controller führt:

```yaml
ingress:
  enabled: true
  className: nginx
  hostname: ansibleforms.example.com
  tls:
    enabled: true
```

Für einen Unterpfad, etwa `/ansibleforms`, setzen Sie `ingress.path` und [`BASE_URL`](../customization/server.html#env_BASE_URL) beide darauf. Ab Chart 7.14.0 braucht ingress-nginx keine weitere Annotation: Das Chart setzt `proxy-body-size: 10g`, das eigene Limit der App für eine hochgeladene Datei, und kein `rewrite-target`. Um größere Dateien anzunehmen, erhöhen Sie es zusammen mit [`UPLOAD_MAX_GB`](../customization/server.html#env_UPLOAD_MAX_GB):

```yaml
applications:
  server:
    env:
      UPLOAD_MAX_GB: 20
ingress:
  extraAnnotations:
    nginx.ingress.kubernetes.io/proxy-body-size: 20g
```

Bis Chart 7.13.0 lehnt ingress-nginx eine Anfrage über 1 MB ab, und damit einen größeren Upload, bis Sie dort selbst `proxy-body-size` setzen, und ein Unterpfad braucht `nginx.ingress.kubernetes.io/rewrite-target: null` unter `ingress.annotations`. Ein anderer Ingress-Controller hat eine eigene Einstellung für die Größe einer Anfrage.

Mit dem Ingress und einem Dienst vom Typ `ClusterIP` setzt das Chart [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY)`=1`, für den einen Ingress-Controller davor. Mit einem weiteren Proxy davor setzen Sie Ihren eigenen Wert unter `applications.server.env`.

Das [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) des Charts behandelt TLS hinter einem Ingress, einschließlich der Backend-Einstellung, die HTTPS auf dem Server braucht.

</div>
</div>

---

## 8. Anmelden

Melden Sie sich als Admin-Benutzer an, standardmäßig `admin`. So lesen Sie das Passwort aus dem Secret:

```bash
kubectl -n ansibleforms get secret ansibleforms-secrets \
  -o jsonpath='{.data.ADMIN_PASSWORD}' | base64 -d
```

Mit `secrets.existingSecret` lesen Sie es stattdessen aus Ihrem eigenen Secret.

---

## Ein Runner auf Kubernetes

Mit `runner.enabled` installiert das Chart nur einen Runner, für ein anderswo installiertes AnsibleForms: in einem anderen Namespace, einem anderen Cluster oder auf einer VM. Er verbindet sich mit der App und hält einen WebSocket offen (`RTE_MODE=outbound`, siehe [Modi](../rte/modes.html)), daher braucht er keine Datenbank, keinen Verschlüsselungsschlüssel und keinen eingehenden Port. Das Chart rendert dabei keine App, kein MySQL, keinen Service und keinen Ingress:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.name=zone-a \
  --set runner.joinToken=afj_...
```

| Value | Was er bewirkt |
|---|---|
| `runner.enabled` | Installiert nur den Runner: keine App, kein MySQL, kein Service, kein Ingress |
| `runner.appUrl` | Die Adresse der App, wie man sie öffnet, gegebenenfalls mit ihrer `BASE_URL`. Pflichtangabe |
| `runner.name` | Der Runner-Name, unter dem er beitritt (`RTE_NAME`). Leer: der Name des Release |
| `runner.joinToken` | Ein mit der API der App erstelltes [Beitritts-Token](../runners/list.html#join-tokens), das beim ersten Start gelesen wird, um den Runner sofort freizugeben |
| `runner.appTlsVerify` | `false` akzeptiert das selbstsignierte Zertifikat der App (`APP_TLS_VERIFY=0`), nur innerhalb eines vertrauenswürdigen Netzwerks |
| `containers.rte.podPerJob.enabled` | `true` (der Standard) führt den [AnsibleForms-Runner](../rte/runner/) aus, ein Pod pro Job; `false` den Node-Runner |

Ohne Beitritts-Token bittet der Runner um Beitritt und wartet, bis ein Admin ihn unter **Verbindungen > Runner** freigibt. Nach der Freigabe meldet er sich mit seinem eigenen `RTE_TOKEN` an, das im Secret `<release>-keys` aufbewahrt wird: Behalten Sie dieses Secret zusammen mit dem Release. Der [Installer](installer.html#kubernetes) installiert diesen Runner-Modus ebenfalls, wenn Sie die Rolle Runner und Kubernetes wählen.

**Ein Pod pro Job.** Standardmäßig führt der Pod den AnsibleForms-Runner aus (`containers.rte.podPerJob.image`), wie es der Server-Pod tut: Jeder Job läuft in einem eigenen Pod aus `containers.rte.image`, und der eigene Pod des Runners behält nur seinen Spool und seinen Cache der Dateien der Jobs. Die Jobs binden kein Volume ein, es sei denn, `containers.rte.podPerJob.mounts` führt eines auf, und werden von `containers.rte.podPerJob` platziert, nicht von `containers.server` (siehe [Die Pods der Jobs platzieren](../rte/runner/kubernetes.html#placing-the-jobs-pods)). `containers.rte.podPerJob.enabled: false` führt stattdessen den Node-Runner aus, jeden Job in seinem Pod. Wer vom Node-Runner kommt, behandelt die Dateien seiner Playbooks wie beim [Runner des Server-Pods](#4-choose-the-ee-image). Siehe [Der Runner auf Kubernetes](../rte/runner/kubernetes.html#with-helm) für die Role und den Rest.

---

## Ein Builder auf Kubernetes

Mit `builder.enabled` installiert das Chart nur den [Builder](../rte/builder.html), der die EE-Images baut, die ein anderswo installiertes AnsibleForms ab 7.9.0 definiert, und sie in ihre Registry pusht. Er verbindet sich mit der App wie ein Runner und hält einen WebSocket offen, daher braucht er keine Datenbank, keinen Verschlüsselungsschlüssel und keinen eingehenden Port, nur seinen Weg hinaus zur App und zu den Registries. Sein Pod braucht einen Namespace auf der Pod-Security-Stufe **privileged** (siehe [Pod Security](#pod-security) unten):

```bash
kubectl create namespace builders
kubectl label namespace builders pod-security.kubernetes.io/enforce=privileged
helm install builder1 ansibleforms/ansibleforms \
  --namespace builders \
  --set builder.enabled=true \
  --set builder.appUrl=https://forms.example.com \
  --set builder.joinToken=afj_...
```

| Value | Was er bewirkt |
|---|---|
| `builder.enabled` | Installiert nur den Builder: keine App, kein MySQL, keinen Runner, kein Service, kein Ingress |
| `builder.appUrl` | Die Adresse der App, wie man sie öffnet, gegebenenfalls mit ihrer `BASE_URL` (`CONTROLLER_URL`). Pflichtangabe |
| `builder.name` | Der Builder-Name, unter dem er beitritt (`RTE_NAME`). Leer: der Name des Release |
| `builder.joinToken` | Ein mit der API der App erstelltes [Beitritts-Token](../runners/list.html#join-tokens), das beim ersten Start gelesen wird, um den Builder sofort freizugeben |
| `builder.appTlsVerify` | `false` akzeptiert das selbstsignierte Zertifikat der App (`CONTROLLER_TLS_VERIFY=0`), nur innerhalb eines vertrauenswürdigen Netzwerks |
| `builder.token`, `builder.existingTokenSecret` | Sein eigenes Token, 16 Zeichen oder mehr, oder ein Secret, das es enthält. Leer: einmal erzeugt und in `<release>-keys` aufbewahrt |
| `builder.buildkitHost` | Ein anderes BuildKit, mit dem gebaut wird (`BUILDKIT_HOST`). Leer: sein eigenes rootless buildkitd |
| `builder.image` | Das Image des Builders, `ghcr.io/ansibleforms/ansibleforms-rte-builder`: Halten Sie es auf der Version der App |
| `builder.resources` | Seine CPU und sein Speicher: 500m und 1Gi angefordert, höchstens 4 CPUs und 8Gi, da die Builds in ihm laufen |
| `builder.storage` | Sein Volume für seinen Spool, die Dateien seiner Builds und den Cache von buildkitd: 50Gi, die Standardklasse, `ReadWriteOnce` |
| `builder.env` | Seine Umgebung, etwa `HTTPS_PROXY`, `NO_PROXY`, `NODE_EXTRA_CA_CERTS` oder `LOG_LEVEL` |

Es rendert ein Deployment, `<release>-builder`, mit einem Replica, seinem Volume und dem Secret `<release>-keys`. Unter `helm template`, Argo CD oder Flux setzen Sie `builder.token` oder `builder.existingTokenSecret`: Dort kann das Chart ein erzeugtes Token nicht zurücklesen. `runner.enabled` und `builder.enabled` zusammen werden abgelehnt: Installieren Sie einen Runner und einen Builder als zwei Releases. Die [Values-Referenz](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md) listet den Rest auf.

Ohne Beitritts-Token bittet der Builder um Beitritt und wartet, bis ein Admin ihn unter **Verbindungen > Builder** freigibt. Nach der Freigabe meldet er sich mit seinem eigenen `RTE_TOKEN` an: Behalten Sie das Secret `<release>-keys` zusammen mit dem Release. Der [Installer](installer.html#kubernetes) installiert diesen Builder-Modus ebenfalls, wenn Sie die Rolle Builder und Kubernetes wählen.

Zur Prüfung meldet `kubectl logs deploy/<release>-builder` `dialing the controller at ...`, und der Pod wird Ready, sobald die App ihn begrüßt hat. `helm test` prüft, dass die App unter `builder.appUrl` aus dem Namespace des Builders antwortet.

### Pod Security

Der Builder baut mit einem eigenen rootless buildkitd, das User-Namespaces erstellt. Sein Pod läuft als uid 1000, nie als root und nie privilegiert, aber mit diesen Einstellungen:

| Einstellung | Warum |
|---|---|
| `seccompProfile: Unconfined` | Das Standardprofil verweigert den User-Namespace, den buildkitd erstellt |
| `appArmorProfile: Unconfined` | Das AppArmor-Profil der Runtime verweigert seine Mounts, auf Nodes mit AppArmor. Erfordert Kubernetes 1.30 oder neuer |
| `allowPrivilegeEscalation: true` | newuidmap und newgidmap erhalten ihre File Capabilities nur damit |
| `capabilities: drop ALL, add SETUID SETGID` | Die zwei Capabilities dieser File Capabilities, keine weitere |

Sie verletzen die Pod Security Standards **baseline** und **restricted**, daher lässt nur ein Namespace auf **privileged** den Pod zu; anderswo meldet sein ReplicaSet `violates PodSecurity`, und kein Pod startet. Nodes mit Ubuntu 23.10 oder neuer beschränken unprivilegierte User-Namespaces zudem über AppArmor: Setzen Sie `kernel.apparmor_restrict_unprivileged_userns=0` auf den Nodes, die den Builder ausführen. Nennt `builder.buildkitHost` stattdessen ein erreichbares BuildKit, startet der Builder kein buildkitd, und sein Pod läuft so, wie **restricted** es verlangt.

---

## Deinstallieren

`helm uninstall` entfernt das Release, behält aber seine Daten, damit dasselbe Release sie wiederfindet, wenn es erneut installiert wird:

```bash
helm uninstall ansibleforms --namespace ansibleforms
```

Es lässt jeden PersistentVolumeClaim, den das Chart angelegt hat, das Secret `<release>-keys` und das Secret `<release>-secrets` bestehen, wenn das Chart es erzeugt hat (`secrets.generate`). Wird dasselbe Release erneut in denselben Namespace installiert, übernimmt es sie so, wie sie sind: dieselbe Datenbank, derselbe Verschlüsselungsschlüssel und für einen Runner oder Builder dasselbe `RTE_TOKEN`, mit dem die App ihn freigegeben hat. Das ist `keepOnUninstall`, standardmäßig aktiv; setzen Sie es vor der Installation auf `false`, und `helm uninstall` löscht sie mit dem Rest.

Um das Aufbewahrte zu löschen, sobald Sie sicher sind, dass die Daten weg können:

```bash
kubectl delete pvc,secret -l app.kubernetes.io/instance=<release> -n <namespace>
```

Das Löschen des Namespace nimmt auch alles darin mit. Ein Volume, dessen StorageClass die Reclaim-Policy `Retain` hat, bleibt als PersistentVolume bestehen, nachdem sein Claim gelöscht ist: Löschen Sie es mit `kubectl delete pv`, wenn Sie das wollen.

---

## Nächste Schritte

Das [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) des Charts behandelt den Rest der Konfiguration:

* **Ihre eigene Datenbank** : setzen Sie `mysql.enabled: false` und lassen Sie AnsibleForms auf einen bestehenden MySQL-Server zeigen
* **Formulare aus ConfigMaps** : Stellen Sie die Formulardateien und `custom.js` über ConfigMaps bereit. `forms.configMap`, für `config.yaml`, ist ab 7.11.0 veraltet und wird in 8.0 entfernt: Bewahren Sie die Rollen, Kategorien und Konstanten in einem Repository auf
* **Schreibgeschützte Einstellungsseiten** : Das Chart setzt [`ALLOW_ENV_EDIT`](../customization/configuration.html#env_ALLOW_ENV_EDIT)`=0`, daher werden die Umgebungsvariablen in den Values geändert, unter `applications.server.env`
* **Network Policies** : `networkPolicy.enabled` lässt nur den Server das MySQL des Charts erreichen, und `networkPolicy.server` begrenzt, wer den Server erreicht. Beide sind standardmäßig aus und brauchen ein Netzwerk-Plugin, das sie durchsetzt
* **Neustarts bei einer Änderung** : `rollOnChange.enabled`, standardmäßig an, startet die Pods neu, wenn ein Upgrade das Secret des Charts oder die `my.cnf` von MySQL ändert; `rollOnChange.external` tut das für ein eigenes Secret oder eigene ConfigMaps mit Formularen
* **HTTPS hinter einem Ingress**, Ressourcen, Node-Platzierung und private Registries
* **Der Runner neben der App** : sein Token, eine eigene Ausführungsumgebung oder gar keine

Um auf ein neueres Release zu wechseln, siehe [Aktualisieren auf Kubernetes](../upgrading/kubernetes.html).
