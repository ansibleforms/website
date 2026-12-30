---
layout: default
title: "Kubernetes"
parent: "Upgraden"
nav_order: 4
translated_from: 4fb1f962b09645a1999473388ee9fa0d045c6813
---

# Kubernetes
{: .no_toc }

Upgrade een installatie die met de Helm-chart is gemaakt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Elke chartversie deployt één release van AnsibleForms. Een upgrade installeert een nieuwere chartversie met je bestaande waarden; de gegevens op de persistente volumes blijven behouden. Een upgrade die niets verandert, laat de pods ongemoeid.

---

## Voordat je upgradet

Bereid de upgrade zo voor dat je terug kunt als er iets misgaat:

* **Maak een back-up** onder **Instellingen → Back-ups**. De nieuwe release upgradet het databaseschema bij de eerste start.
* **Sla de database op**, ook buiten het cluster, zoals [hieronder](#save-the-database): bij het [terugdraaien](#roll-back) laad je die.
* **Is je valuesbestand een volledige kopie** van dat van de chart? Het houdt de oude images: zie eerst [Je valuesbestand](#your-values-file).
* **Lees de [changelog](../changelog)** voor de releases tussen je versie en de nieuwe.
* **Ga je naar een nieuwe hoofdversie?** Volg eerst [Upgraden naar v7](../upgrade-7.html).
* **Lees de [changelog](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) van de chart** voor wijzigingen in de values.
* **Met gegenereerde inloggegevens** (`secrets.generate`) maak je een back-up van de Secret `<release>-secrets`: `ENCRYPTION_SECRET` is niet te herstellen.
* **Kom je van 6.5?** De chart krijgt een runner en andere instellingen: zie eerst [Van 6.5 naar 7](#from-65-to-7).
* **Kom je van 7.2?** De runner in de serverpod verandert van modus: zie [Van 7.2 naar 7.3](#from-72-to-73).
* **Kom je van 7.6 of ouder?** De MySQL van de chart gaat van 8.4 naar 9.7: zie eerst [Van 7.6 naar 7.7](#from-76-to-77).
* **Kom je van 7.8 of ouder?** De runner draait elke job in een eigen pod: zie [Van 7.8 naar 7.9](#from-78-to-79).
* **Kom je van 7.13 of ouder?** De root van MySQL blijft voor elke host open tot je hem afsluit: zie [Van 7.13 naar 7.14](#from-713-to-714).
* **Staat `config.yaml` in een ConfigMap** (`forms.configMap`)? Dat is verouderd vanaf 7.11.0 en wordt in 8.0 niet meer gelezen: bewaar de rollen, categorieën en constanten in een repository die ervoor wordt gebruikt.

### Sla de database op

Dit schrijft de database van de eigen MySQL van de chart naar een bestand. De laatste regel luidt `-- Dump completed` als het compleet is:

```bash
kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
  sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --databases AnsibleForms' > ansibleforms-before.sql
```

### Je valuesbestand

De versies van de images horen bij de values van de chart. Een valuesbestand dat ze allemaal bevat, zoals `helm show values` het schrijft, pint de images van de dag waarop je het maakte: de upgrade meldt de nieuwe versie, maar de oude release blijft draaien. Houd alleen de values die je hebt gewijzigd. Dit toont ze, als de regels die met `>` beginnen:

```bash
diff <(helm show values ansibleforms/ansibleforms --version <the version the file was made from>) my_values.yaml
```

Kopieer die regels, onder hun bovenliggende sleutels, naar een nieuw bestand, en gebruik voortaan dat bestand. Een image dat je zelf hebt gekozen, hoort er ook in.

---

## Van 6.5 naar 7

Chart 7 voegt naast de app een runner toe, en draait beide als uid 1000. De changelog ervan heeft de hele lijst onder [Upgrading from 6.x](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md); vanaf 7.9.0 komen deze punten erbij:

* Begin met een valuesbestand met [alleen je wijzigingen](#your-values-file): een volledig bestand van 6.5 houdt het image van 6.5, en probes die de database niet controleren
* Doe de stappen van [Van 7.6 naar 7.7](#from-76-to-77) voor MySQL 9.7
* Laat `ANSIBLE_PATH` onder `applications.server.env` staan: de runner krijgt de playbooks van de app
* Wat de playbooks buiten hun map lezen, zoals rollen, collections of een `ansible.cfg`, hoort in `containers.rte.podPerJob.mounts`: elke job draait in een eigen pod
* De server draait één keer: verwijder een `replicas` boven 1
* Stel met Argo CD, Flux of `helm template` `applications.server.env.ACCESS_TOKEN_SECRET` en `applications.rte.token` in, die de chart daar niet kan maken

---

## Van 7.2 naar 7.3

Chart 7.3.0 haalt de runner naast de app, de Node-runner tot chart 7.9.0, uit databasemodus, verouderd in 7.3.0 en verwijderd in 8.0.0. De app maakt verbinding met hem op `127.0.0.1` en houdt één WebSocket open (`RTE_MODE=inbound`, zie [Modi](../rte/modes.html)):

* De container `rte` krijgt geen `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET` of `RTE_URL` meer, en haalt de bestanden van de job van het gedeelde volume (`RTE_FILES=local`)
* De config seed van de chart declareert een AnsibleForms-referentie met het token en het adres, en de runner, `rte_mode: inbound`, die zich daarmee aanmeldt. Met de seed van de chart hoef je niets te doen
* Met `containers.rte.seedRunner: false`, of een eigen config seed (`CONFIG_SEED_PATH`), voegt de runner zichzelf niet meer toe. Declareer hem zelf, in je seed of onder **Verbindingen → Runners**: een AnsibleForms-referentie met `http://127.0.0.1:<port>` en het token, en een runner van het type AnsibleForms met `rte_mode: inbound` die haar noemt. De notes die Helm na de upgrade toont laten zien hoe

Sinds 7.3.0 installeert de chart ook een losse runner, met `runner.enabled` (zie [Een runner op Kubernetes](../installation/kubernetes.html#a-runner-on-kubernetes)).

---

## Van 7.6 naar 7.7

Chart 7.7.0 draait MySQL 9.7, de LTS-release na 8.4. De database upgradet ter plaatse wanneer haar pod herstart, zodra je deze stappen hebt gedaan terwijl ze nog 8.4 draait. Met een eigen database (`mysql.enabled: false`) hoef je niets te doen:

1. Maak een back-up van de database, zoals vóór elke upgrade
2. Zoek de gebruikers op die zich nog aanmelden met `mysql_native_password`, dat MySQL 9 niet meer heeft, en zet elk van hen met zijn eigen wachtwoord over naar `caching_sha2_password` (`kubectl -n ansibleforms get deploy` noemt de deployment van MySQL):

   ```bash
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Haal `mysql_native_password=ON` uit `mysql.config` in je values als je het had toegevoegd: MySQL 9 weigert ermee te starten
4. Upgrade de release. Wil je voorlopig op 8.4 blijven, zet dan `containers.mysql.image: mysql:8.4` in je values

---

## Van 7.8 naar 7.9

Chart 7.9.0 draait de [AnsibleForms-runner](../rte/runner/) in plaats van de Node-runner, elke job in een eigen pod (zie [Kies het EE-image](../installation/kubernetes.html#4-choose-the-ee-image)):

* Playbookbestanden op het gedeelde volume horen in de repository of in `containers.rte.podPerJob.mounts`
* `containers.rte.podPerJob.enabled: false` houdt de Node-runner, elke job in zijn container zoals voorheen
* `keepOnUninstall` houdt de volumes en de sleutels bij `helm uninstall`, zie [Deïnstalleren](../installation/kubernetes.html#uninstalling)

### Playbooks die rollen of collections van het volume gebruiken

Op Docker krijgt elke job de rollen en collections van het volume, op `/etc/ansible/roles` en `/etc/ansible/collections`. Op Kubernetes koppelt de pod van een job alleen wat [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-ee-image) noemt: een playbook dat ze gebruikt faalt.

Koppel beide alleen-lezen in de pod van elke job, in je valuesbestand:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # in de container rte
          mountPath: /etc/ansible/roles                     # in de pod van elke job
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

Een pad moet eerst op het volume bestaan, anders maakt Kubernetes een lege map van root: als `ansible.cfg` breekt die elke job.

---

## Van 7.13 naar 7.14

Chart 7.14.0 sluit de root van MySQL alleen bij een nieuwe installatie af, en ingress-nginx heeft geen eigen annotaties van jou meer nodig:

* **De root van MySQL**: bij een installatie die met een chart tot en met 7.13.0 is gemaakt, meldt root zich vanaf elke host aan met het databasewachtwoord van de app. MySQL leest deze instellingen alleen bij een lege datamap, dus de upgrade verandert daar niets en de app blijft werken. Sluit hem met de hand af, na een back-up, met de stappen van [Closing root on an existing install](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/README.md#closing-root-on-an-existing-install) in de README van de chart
* **Het rootwachtwoord**: stel `applications.mysql.rootPassword` of `containers.mysql.existingRootSecret` pas in als laatste van die stappen. Ze wijzigen het wachtwoord in MySQL niet, en de commando's van deze pagina melden zich aan met het wachtwoord dat ze opgeven
* **ingress-nginx**: de chart stelt nu `proxy-body-size: 10g` in en stelt `rewrite-target` niet meer in. Een eigen `proxy-body-size` in `ingress.extraAnnotations` gaat nog steeds voor, dus verwijder een lagere (zie [AnsibleForms openen](../installation/kubernetes.html#7-open-ansibleforms))

Met een eigen database (`mysql.enabled: false`) geldt alleen het laatste punt.

---

## 1. Zoek de nieuwe chartversie

Ververs de chartrepository en toon de beschikbare chartversies:

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. Upgrade de release

Voer hetzelfde `helm upgrade`-commando uit als bij de installatie, met je valuesbestand en de nieuwe chartversie:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <chart version>
```

Met de OCI-registry gebruik je `oci://ghcr.io/ansibleforms/charts/ansibleforms` als chart.

---

## 3. Controleer de upgrade

Wacht op de nieuwe pods en toon daarna de images die ze draaien. Elk AnsibleForms-image moet de nieuwe versie hebben; een oud image is nog gepind in [je valuesbestand](#your-values-file):

```bash
kubectl -n ansibleforms get pods -w
kubectl -n ansibleforms get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```

De test van de chart controleert of de webpagina en de poort van MySQL antwoorden. Hij controleert niet de versie, de aanmelding of de runner. Tot en met chart 7.13.0 mislukt hij als `BASE_URL` is ingesteld:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

MySQL upgradet zijn bestanden wanneer zijn versie verandert. Verhoog bij een trage schijf of een grote database eerst `containers.mysql.startup.failureThreshold`, zodat Kubernetes het niet halverwege herstart.

In AnsibleForms toont **Help → Over** de versie die draait, en **Observability → Overzicht → Status** de gezondheid van de database, het schema en de andere systemen waarvan AnsibleForms afhankelijk is.

---

## Terugdraaien

Teruggaan naar **7.11.0 of nieuwer** vraagt alleen de oude chart. Voer het uit als een upgrade, niet met `helm rollback`:

```bash
helm upgrade ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <old chart version>
```

`helm rollback` brengt ook het oude MySQL-image terug. Van 7.7.0 of nieuwer naar 7.6.x of ouder is dat MySQL 8.4, dat de bestanden van 9.7 weigert: Helm meldt succes, maar MySQL start niet. Heb je het al uitgevoerd, dan brengt stap 5 hieronder MySQL terug.

Een **oudere release** heeft ook haar database en configuratie terug nodig (zie [Terug naar een oudere release](index.html#going-back-to-an-older-release)):

1. Zoek de back-up die AnsibleForms vóór de upgrade heeft gemaakt, met als beschrijving *Before the upgrade to* en de nieuwe versie:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent/backups && grep -H description */meta.yaml'
   ```

2. Zet de `config.yaml` en de formulieren ervan terug, en verwijder de map `roles` die 7.11.0 heeft toegevoegd (onder 7.9.0 ook `categories` en `constants`), met de wijzigingen die er sindsdien in zijn gemaakt:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent && cp backups/<folder>/config.yaml config.yaml && rm -rf roles && cp -r backups/<folder>/forms/. forms/'
   ```

3. Stop de app:

   ```bash
   kubectl -n ansibleforms scale deploy/ansibleforms-server --replicas=0
   kubectl -n ansibleforms wait --for=delete pod -l app.kubernetes.io/component=server --timeout=90s
   ```

4. Maak de database leeg en laad het bestand dat je hebt [opgeslagen](#save-the-database):

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms"'
   kubectl -n ansibleforms exec -i deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < ansibleforms-before.sql
   ```

5. Installeer de oude chart, met MySQL nog steeds op 9.7, wat ook de app weer start:

   ```bash
   helm upgrade ansibleforms ansibleforms/ansibleforms \
     --namespace ansibleforms \
     --values my_values.yaml \
     --version <old chart version> \
     --set containers.mysql.image=mysql:9.7
   ```

Houd `containers.mysql.image: mysql:9.7` in je values zolang je een chart draait die ouder is dan 7.7.0.
