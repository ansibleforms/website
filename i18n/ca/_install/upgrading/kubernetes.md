---
layout: default
title: "Kubernetes"
parent: "Actualització"
nav_order: 4
translated_from: 4fb1f962b09645a1999473388ee9fa0d045c6813
---

# Kubernetes
{: .no_toc }

Actualitza una instal·lació feta amb el chart de Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Cada versió del chart desplega una versió d'AnsibleForms. Una actualització instal·la una versió més nova del chart amb els teus valors existents; les dades dels volums persistents es conserven. Una actualització que no canvia res deixa els pods intactes.

---

## Abans d'actualitzar

Prepara l'actualització de manera que puguis tornar enrere si alguna cosa va malament:

* **Fes una còpia de seguretat** a **Configuració → Còpies de seguretat**. La versió nova actualitza l'esquema de la base de dades en el primer inici.
* **Desa la base de dades** també fora del clúster, com s'explica [més avall](#save-the-database): una [tornada enrere](#roll-back) la carrega.
* **El teu fitxer de valors és una còpia completa** dels valors del chart? Manté les imatges antigues: consulta primer [El teu fitxer de valors](#your-values-file).
* **Llegeix el [registre de canvis](../changelog)** de les versions entre la teva i la nova.
* **Passes a una versió major nova?** Segueix primer [Actualitzar a la v7](../upgrade-7.html).
* **Llegeix el [registre de canvis](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) del chart** per veure els canvis en els valors.
* **Amb credencials generades** (`secrets.generate`), fes una còpia de seguretat del Secret `<release>-secrets`: `ENCRYPTION_SECRET` no es pot recuperar.
* **Vens de la 6.5?** El chart rep un runner i altres paràmetres: consulta primer [De la 6.5 a la 7](#from-65-to-7).
* **Vens de la 7.2?** El runner del pod del servidor canvia de mode: consulta [De la 7.2 a la 7.3](#from-72-to-73).
* **Vens de la 7.6 o d'una anterior?** El MySQL del chart passa de la 8.4 a la 9.7: consulta primer [De la 7.6 a la 7.7](#from-76-to-77).
* **Vens de la 7.8 o d'una anterior?** El runner executa cada tasca en un pod propi: consulta [De la 7.8 a la 7.9](#from-78-to-79).
* **Vens de la 7.13 o d'una anterior?** El root de MySQL queda obert a qualsevol host fins que el tanques: consulta [De la 7.13 a la 7.14](#from-713-to-714).
* **Tens `config.yaml` en un ConfigMap** (`forms.configMap`)? És obsolet des de la 7.11.0 i ja no es llegeix a la 8.0: desa els rols, les categories i les constants en un repositori que es faci servir per a ells.

### Desa la base de dades

Això escriu en un fitxer la base de dades MySQL pròpia del chart. La seva última línia diu `-- Dump completed` quan és sencer:

```bash
kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
  sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --databases AnsibleForms' > ansibleforms-before.sql
```

### El teu fitxer de valors

Les versions de les imatges són entre els valors del chart. Un fitxer de valors que els conté tots, com l'escriu `helm show values`, fixa les imatges del dia que el vas fer: l'actualització anuncia la versió nova, però la versió antiga continua en marxa. Conserva només els valors que vas canviar. Això els llista, a les línies que comencen per `>`:

```bash
diff <(helm show values ansibleforms/ansibleforms --version <the version the file was made from>) my_values.yaml
```

Copia aquestes línies, sota les seves claus superiors, en un fitxer nou, i fes servir aquest a partir d'ara. Una imatge que has triat tu també hi ha de ser.

---

## De la 6.5 a la 7

El chart 7 afegeix un runner al costat de l'aplicació, i els executa tots dos amb l'uid 1000. El seu registre de canvis té la llista completa a [Upgrading from 6.x](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md); des de la 7.9.0 s'hi afegeixen aquests punts:

* Parteix d'un fitxer de valors amb [només els teus canvis](#your-values-file): un de complet de la 6.5 manté la imatge de la 6.5, i unes sondes que no comproven la base de dades
* Fes els passos de [De la 7.6 a la 7.7](#from-76-to-77) per a MySQL 9.7
* Deixa `ANSIBLE_PATH` a `applications.server.env`: el runner rep els playbooks de l'aplicació
* El que els playbooks llegeixen fora de la seva carpeta, com ara rols, col·leccions o un `ansible.cfg`, va a `containers.rte.podPerJob.mounts`: cada tasca s'executa en un pod propi
* Només s'executa una instància del servidor: treu un `replicas` superior a 1
* Amb Argo CD, Flux o `helm template`, defineix `applications.server.env.ACCESS_TOKEN_SECRET` i `applications.rte.token`, que el chart no hi pot generar

---

## De la 7.2 a la 7.3

El chart 7.3.0 treu el runner que hi ha al costat de l'aplicació, el runner de Node fins al chart 7.9.0, del mode database, obsolet a la 7.3.0 i eliminat a la 8.0.0. L'aplicació el truca a `127.0.0.1` i hi manté un WebSocket obert (`RTE_MODE=inbound`, consulta [Modes](../rte/modes.html)):

* El contenidor `rte` ja no rep `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET` ni `RTE_URL`, i agafa els fitxers de la tasca del volum compartit (`RTE_FILES=local`)
* El config seed del chart declara una credencial AnsibleForms amb el token i l'adreça, i el runner, `rte_mode: inbound`, que s'hi autentica. Amb el seed del chart, no cal fer res
* Amb `containers.rte.seedRunner: false`, o un config seed propi (`CONFIG_SEED_PATH`), el runner ja no s'afegeix ell mateix. Declara'l tu mateix, al teu seed o a **Connexions → Runners**: una credencial AnsibleForms amb `http://127.0.0.1:<port>` i el token, i un runner de tipus AnsibleForms amb `rte_mode: inbound` que l'anomeni. Les notes que mostra Helm després de l'actualització expliquen com fer-ho

Des de la 7.3.0 el chart també instal·la un runner independent, amb `runner.enabled` (consulta [Un runner a Kubernetes](../installation/kubernetes.html#a-runner-on-kubernetes)).

---

## De la 7.6 a la 7.7

El chart 7.7.0 executa MySQL 9.7, la versió LTS posterior a la 8.4. La base de dades s'actualitza al mateix lloc quan el seu pod es reinicia, un cop has fet aquests passos mentre encara executa la 8.4. Amb una base de dades pròpia (`mysql.enabled: false`), no cal fer res:

1. Fes una còpia de seguretat de la base de dades, com abans de qualsevol actualització
2. Llista els usuaris que encara inicien sessió amb `mysql_native_password`, que MySQL 9 ja no té, i passa'ls a `caching_sha2_password`, cadascun amb la seva pròpia contrasenya (`kubectl -n ansibleforms get deploy` mostra el nom del de MySQL):

   ```bash
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Treu `mysql_native_password=ON` de `mysql.config` als teus values si l'hi havies afegit: MySQL 9 es nega a arrencar amb ella
4. Actualitza la release. Per continuar de moment amb la 8.4, posa `containers.mysql.image: mysql:8.4` als teus values

---

## De la 7.8 a la 7.9

El chart 7.9.0 executa el [runner d'AnsibleForms](../rte/runner/) en lloc del runner de Node, cada tasca en un pod propi (consulta [Tria la imatge EE](../installation/kubernetes.html#4-choose-the-ee-image)):

* Fitxers del playbook al volum compartit: al seu repositori o a `containers.rte.podPerJob.mounts`
* `containers.rte.podPerJob.enabled: false` manté el runner de Node, cada tasca al seu contenidor com abans
* `keepOnUninstall` conserva els volums i les claus amb `helm uninstall`, consulta [Desinstal·lació](../installation/kubernetes.html#uninstalling)

### Playbooks que fan servir rols o col·leccions del volum

A Docker cada tasca rep els rols i les col·leccions del volum, a `/etc/ansible/roles` i `/etc/ansible/collections`. A Kubernetes el pod d'una tasca només munta el que indica [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-ee-image), i un playbook que els usa falla.

Munta'ls al pod de cada tasca, només de lectura, al teu fitxer de valors:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # al contenidor rte
          mountPath: /etc/ansible/roles                     # al pod de cada tasca
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

Un camí ha d'existir abans al volum, o Kubernetes hi crea una carpeta buida de root: com a `ansible.cfg`, trenca totes les tasques.

---

## De la 7.13 a la 7.14

El chart 7.14.0 només tanca el root de MySQL en una instal·lació nova, i ingress-nginx ja no necessita anotacions teves:

* **El root de MySQL**: en una instal·lació feta amb un chart fins al 7.13.0, root inicia la sessió des de qualsevol host amb la contrasenya de la base de dades de l'aplicació. MySQL només llegeix aquests paràmetres amb un directori de dades buit, així que l'actualització no hi canvia res i l'aplicació continua funcionant. Tanca'l a mà, després d'una còpia de seguretat, amb els passos de [Closing root on an existing install](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/README.md#closing-root-on-an-existing-install) al README del chart
* **La contrasenya de root**: defineix `applications.mysql.rootPassword` o `containers.mysql.existingRootSecret` només com l'últim d'aquests passos. No canvien la contrasenya a MySQL, i les ordres d'aquesta pàgina inicien la sessió amb la que indiquen
* **ingress-nginx**: el chart defineix ara `proxy-body-size: 10g` i ja no defineix `rewrite-target`. Un `proxy-body-size` teu a `ingress.extraAnnotations` continua prevalent, així que elimina'n un que sigui més baix (vegeu [Obre AnsibleForms](../installation/kubernetes.html#7-open-ansibleforms))

Amb una base de dades pròpia (`mysql.enabled: false`), només s'aplica l'últim punt.

---

## 1. Troba la versió nova del chart

Actualitza el repositori del chart i llista les versions disponibles del chart:

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. Actualitza la release

Executa la mateixa ordre `helm upgrade` que en la instal·lació, amb el teu fitxer de valors i la versió nova del chart:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <chart version>
```

Amb el registre OCI, fes servir `oci://ghcr.io/ansibleforms/charts/ansibleforms` com a chart.

---

## 3. Comprova l'actualització

Espera els pods nous i després llista les imatges que executen. Cada imatge d'AnsibleForms ha de tenir la versió nova; una d'antiga encara està fixada al [teu fitxer de valors](#your-values-file):

```bash
kubectl -n ansibleforms get pods -w
kubectl -n ansibleforms get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```

La prova del chart comprova que responen la pàgina web i el port de MySQL. No comprova la versió, l'inici de sessió ni el runner. Fins al chart 7.13.0 falla quan `BASE_URL` està definit:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

MySQL actualitza els seus fitxers quan canvia la seva versió. En un disc lent o amb una base de dades gran, augmenta abans `containers.mysql.startup.failureThreshold`, perquè Kubernetes no el reiniciï a mig fer.

A AnsibleForms, **Ajuda → Quant a** mostra la versió que s'està executant, i **Observabilitat → Visió general → Estat** mostra la salut de la base de dades, de l'esquema i dels altres sistemes dels quals depèn AnsibleForms.

---

## Tornar enrere

Tornar a la **7.11.0 o a una de més nova** només demana el chart antic. Executa'l com una actualització, en lloc de fer-ho amb `helm rollback`:

```bash
helm upgrade ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <old chart version>
```

`helm rollback` també fa tornar la imatge de MySQL antiga. De la 7.7.0 o més nova a la 7.6.x o anterior, aquesta és MySQL 8.4, que rebutja els fitxers de la 9.7: Helm informa que tot ha anat bé, però MySQL no s'inicia. Si ja l'has executat, el pas 5 de sota recupera MySQL.

Una **versió anterior** també necessita que tornin la seva base de dades i la seva configuració (consulta [Tornar a una versió anterior](index.html#going-back-to-an-older-release)):

1. Busca la còpia de seguretat que va fer AnsibleForms abans de l'actualització, amb la descripció *Before the upgrade to* i la versió nova:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent/backups && grep -H description */meta.yaml'
   ```

2. Torna a posar el seu `config.yaml` i els seus formularis, i suprimeix la carpeta `roles` que va afegir la 7.11.0 (per sota de la 7.9.0, també `categories` i `constants`), amb els canvis que s'hi han fet des de llavors:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent && cp backups/<folder>/config.yaml config.yaml && rm -rf roles && cp -r backups/<folder>/forms/. forms/'
   ```

3. Atura l'aplicació:

   ```bash
   kubectl -n ansibleforms scale deploy/ansibleforms-server --replicas=0
   kubectl -n ansibleforms wait --for=delete pod -l app.kubernetes.io/component=server --timeout=90s
   ```

4. Buida la base de dades i carrega el fitxer que [vas desar](#save-the-database):

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms"'
   kubectl -n ansibleforms exec -i deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < ansibleforms-before.sql
   ```

5. Instal·la el chart antic, amb MySQL mantingut a la 9.7, cosa que també torna a iniciar l'aplicació:

   ```bash
   helm upgrade ansibleforms ansibleforms/ansibleforms \
     --namespace ansibleforms \
     --values my_values.yaml \
     --version <old chart version> \
     --set containers.mysql.image=mysql:9.7
   ```

Mantén `containers.mysql.image: mysql:9.7` als teus valors mentre executis un chart anterior al 7.7.0.
