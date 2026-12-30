---
layout: default
title: "Kubernetes"
parent: "Instal·lació"
nav_order: 4
translated_from: a14e1ee987a74b0dfa7057a8b6ca8c6e31afd8d8
---

# Kubernetes
{: .no_toc }

Instal·la AnsibleForms i la seva base de dades MySQL amb el chart de Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

El chart de Helm desplega AnsibleForms amb MySQL i el runner que executa els seus playbooks (consulta la [referència de values](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md)). L'[instal·lador](installer.html) també instal·la el chart, a partir d'unes quantes preguntes, i actualitza una release que no ha instal·lat ell. El mateix chart també instal·la un runner o un builder independent, per a un AnsibleForms que s'executa en un altre lloc (consulta [Un runner a Kubernetes](#a-runner-on-kubernetes) i [Un builder a Kubernetes](#a-builder-on-kubernetes)).

---

## Requisits previs

Abans de començar, necessites:

* **Un clúster de Kubernetes** : amb `kubectl` configurat per arribar-hi
* **Helm 3** : per instal·lar i actualitzar el chart
* **Emmagatzematge** : una StorageClass per a l'aprovisionament dinàmic, o PersistentVolumes creats prèviament
* **Controlador d'ingress** : per exposar AnsibleForms a través d'un ingress, el valor per defecte del chart; si no en tens cap, posa `ingress.enabled: false`

---

## 1. Obtén els values del chart

Obtén els values predeterminats del chart en un fitxer on consultar-los, des del repositori del chart o des del registre OCI:

<div class="af-tabs" data-tab-group="helmsource">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="repo" aria-selected="true">Repositori de charts</button>
<button type="button" role="tab" class="af-tab" data-tab="oci" aria-selected="false">Registre OCI</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="repo" markdown="1">

```bash
helm repo add ansibleforms https://ansibleforms.com/helm-charts/
helm repo update
helm show values ansibleforms/ansibleforms > default_values.yaml
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="oci" markdown="1" hidden>

No cal afegir cap repositori: el chart es baixa del GitHub Container Registry.

```bash
helm show values oci://ghcr.io/ansibleforms/charts/ansibleforms > default_values.yaml
```

</div>
</div>

Després crea un fitxer propi, `my_values.yaml`, amb **només els values que canvies**, com mostren els passos següents. Els values predeterminats inclouen la versió de cada imatge, així que una còpia completa mantindria en marxa la versió antiga després d'una [actualització](../upgrading/kubernetes.html#your-values-file).

---

## 2. Configura l'emmagatzematge

Tant AnsibleForms com MySQL desen les seves dades en un volum persistent. Defineix la StorageClass i la mida de cadascun:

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

Un `className` buit fa servir la StorageClass predeterminada del clúster. El mode d'accés per defecte és `ReadWriteMany`, que moltes classes d'emmagatzematge no ofereixen; `ReadWriteOnce` va bé amb una sola rèplica. Per a PersistentVolumes creats prèviament, consulta el [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart.

---

## 3. Defineix les credencials

AnsibleForms necessita un compte d'administrador, una contrasenya de la base de dades i un `ENCRYPTION_SECRET`, la clau que xifra les credencials desades a AnsibleForms. Per canviar aquesta clau més endavant, posa a [`ENCRYPTION_SECRET_PREVIOUS`](../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) l'antiga durant un inici: aleshores cada secret desat es torna a xifrar amb la clau nova. Proporciona-les d'una d'aquestes tres maneres:

<div class="af-tabs" data-tab-group="helmcreds">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="values" aria-selected="true">Al fitxer de values</button>
<button type="button" role="tab" class="af-tab" data-tab="generate" aria-selected="false">Generades pel chart</button>
<button type="button" role="tab" class="af-tab" data-tab="existing" aria-selected="false">Secret existent</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="values" markdown="1">

Defineix-les a `my_values.yaml`. El chart les desa en un Secret anomenat `<release>-secrets`:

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

Deixa que el chart generi el que no proporcionis, en la primera instal·lació. Després conserva els mateixos valors a cada actualització:

```bash
--set secrets.generate=true
```

Això no funciona amb Argo CD ni amb Flux, que renderitzen el chart sense accés al clúster (consulta [Argo CD i Flux](#argo-cd-and-flux)). El Secret generat sobreviu a `helm uninstall`; fes-ne una còpia de seguretat, perquè `ENCRYPTION_SECRET` no es pot recuperar.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="existing" markdown="1" hidden>

Fes que el chart apunti a un Secret que gestiones tu, per exemple amb External Secrets, Sealed Secrets o SOPS. Aleshores el chart no en crea cap:

```yaml
secrets:
  existingSecret: ansibleforms-credentials
```

El Secret ha de contenir `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET`, `ADMIN_USERNAME` i `ADMIN_PASSWORD`.

</div>
</div>

**El root de MySQL.** En una instal·lació nova des del chart 7.14.0, el root del MySQL del chart només inicia la sessió des de dins del seu pod, amb una contrasenya pròpia. El chart la genera una sola vegada al Secret `<release>-keys`, també amb `secrets.existingSecret`. Per triar-la, defineix `applications.mysql.rootPassword`, o indica un Secret teu amb la clau `MYSQL_ROOT_PASSWORD` a `containers.mysql.existingRootSecret`; MySQL només l'agafa en la seva primera arrencada. Mentre `applications.mysql.user` és `root`, i en una instal·lació feta amb un chart més antic, root té la contrasenya de la base de dades i inicia la sessió des de qualsevol host: vegeu [De la 7.13 a la 7.14](../upgrading/kubernetes.html#from-713-to-714).

### Argo CD i Flux

Tots dos renderitzen el chart amb `helm template`, on no pot tornar a llegir el que ha generat. Llavors es nega a renderitzar fins que defineixis això, a més de les credencials de dalt:

| Valor | Què cal definir |
|---|---|
| `applications.mysql.user` | L'usuari de la base de dades: `ansibleforms` en una instal·lació nova, `root` per a una release que va instal·lar el chart 6.x |
| `applications.server.env.ACCESS_TOKEN_SECRET` | La clau que signa les sessions, una cadena aleatòria llarga |
| `applications.rte.token` | El token entre l'aplicació i el runner, de 16 caràcters o més, o `containers.rte.existingTokenSecret`, un Secret que el conté |

En una instal·lació nova des del chart 7.14.0, defineix també `applications.mysql.rootPassword` o `containers.mysql.existingRootSecret`. El chart no es nega a renderitzar sense això, però aquí no pot generar una contrasenya de root: el root de MySQL rep llavors la contrasenya de la base de dades, també només des de dins del pod.

---

## 4. Tria la imatge EE

AnsibleForms 7 no executa cap playbook per si mateix: ho fa un runner (consulta [Com s'executa una tasca](../run/)). El chart n'executa un com un segon contenidor al pod del servidor (`containers.rte`) i el registra com a runner predeterminat `rte`, així que els formularis de playbook funcionen sense cap configuració. Des de la 7.3.0 l'aplicació el truca a `127.0.0.1` i hi manté un WebSocket obert (`RTE_MODE=inbound`, consulta [Modes](../rte/modes.html)): el runner no rep cap configuració de la base de dades ni cap clau de xifratge. El config seed del chart declara una credencial de tipus AnsibleForms amb el token i aquesta adreça, i el runner, en mode inbound, que hi inicia sessió. Aquest runner és el [runner d'AnsibleForms](../rte/runner/), que executa cada tasca en un pod propi, a l'espai de noms de la release i a partir de la imatge d'un entorn d'execució, `containers.rte.image`; el pod s'elimina quan la tasca acaba. L'aplicació envia els fitxers de la tasca pel socket, així que cada tasca comença en un contenidor net i no necessita cap volum compartit. El chart afegeix el ServiceAccount, el Role i el RoleBinding que necessita el runner (consulta [El runner a Kubernetes](../rte/runner/kubernetes.html#with-helm)), i només el contenidor del runner rep el seu token, mai l'aplicació.

La imatge predeterminada, `ghcr.io/ansibleforms/ansibleforms-rte-full`, conté ansible amb les seves col·leccions i les biblioteques de Python que tenia la imatge de la 6.5. Per tenir-ne més, o menys, construeix-ne una de pròpia sobre una de les tres capes d'imatge (`ansibleforms-rte-base`, `-rte-core` o `-rte-full`, consulta [Les imatges EE](../rte/images.html)) i fes que el chart hi apunti:

```yaml
containers:
  rte:
    image: registry.example.com/my-rte:7       # la imatge que executen els pods de les tasques
    podPerJob:
      enabled: true                             # false: el runner de Node, cada tasca al seu contenidor
      image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
      mounts: []
applications:
  rte:
    env:
      ANSIBLE_PATH: /app/dist/persistent/playbooks
```

**Els volums a les tasques.** El pod d'una tasca no munta cap volum tret que `containers.rte.podPerJob.mounts` n'indiqui un: el seu playbook veu els fitxers que porta la tasca (el playbook, el seu repositori, el seu inventari) i el que conté la seva imatge. Cada entrada dona al pod de cada tasca un camí del contenidor del runner, només de lectura tret que porti `readWrite`:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # al contenidor del runner
          mountPath: /home/node/.ssh         # al pod de cada tasca
        - path: /app/dist/persistent/vars
          mountPath: /vars
          readWrite: true
```

El camí és en un dels volums del contenidor del runner: el de l'aplicació, a `/app/dist/persistent` i `/home/node/.ssh`, o un Secret o un ConfigMap d'`extraVolumes` muntat amb `containers.rte.extraVolumeMounts`. Un claim que només és `ReadWriteOnce` fixa el pod de cada tasca al node del pod del runner; amb `ReadWriteMany` es poden executar a qualsevol node.

**Ubicar les tasques.** A partir del runner 7.10.0, `containers.rte.podPerJob` accepta `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` i `resources` per als pods de les tasques, com `containers.server` els accepta per al pod del servidor, on `resources` dimensiona el contenidor de l'aplicació (el del runner és `containers.rte.resources`). Els `resources` de les tasques van als dos contenidors d'una tasca, el de la tasca i el seu init container `agent`; sense ells no demanen res, i un LimitRange de l'espai de noms els dona els seus valors per defecte. Un valor de `nodeSelector` és una cadena: posa un nombre o un booleà entre cometes, com `zone: '01'`:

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

Un claim `ReadWriteOnce` a `mounts` encara fixa les tasques al node del runner, que llavors també ha de complir aquests valors (consulta [Ubicar els pods de les tasques](../rte/runner/kubernetes.html#placing-the-jobs-pods)).

**Tasques en un node nou.** Un node que un autoscaler acaba d'afegir pot rebutjar per un moment la connexió del runner al pod d'una tasca. Des de la 7.11.0 el runner ho torna a provar, segons aquests valors de `containers.rte.podPerJob`:

| Valor | Què fa |
|---|---|
| `attachRetrySeconds` | Durant quant de temps ho torna a provar, en segons: 120 per defecte, de 0 a 3600, `0` per no reintentar-ho |
| `attachBackoffSeconds` | L'espera més llarga entre dos intents, en segons: 2 per defecte, d'1 a 60 |

**El runner de Node.** `containers.rte.podPerJob.enabled: false` executa el [runner de Node](../rte/run.html) des de la mateixa imatge `containers.rte.image`, exactament com abans: cada tasca s'executa al seu propi contenidor, sobre el volum de l'aplicació, i el chart no renderitza cap ServiceAccount, Role ni RoleBinding.

**Actualitzar des del runner de Node.** Un chart fins a la 7.8.0 executava el runner de Node. Ara les tasques s'executen en pods propis en lloc de fer-ho al contenidor del runner sobre el volum de l'aplicació. Un playbook que llegia fitxers d'aquest volum fora del seu repositori, com la clau SSH a `/home/node/.ssh` o fitxers de vars sota `/app/dist/persistent`, necessita aquests fitxers al seu repositori o a la seva imatge, com a credencials del formulari, o llistats a `mounts`. Per conservar el runner de Node, defineix `containers.rte.podPerJob.enabled: false` abans d'actualitzar a aquesta versió.

El token entre l'aplicació i el runner, i la clau que signa les sessions, es generen en la primera instal·lació al Secret `<release>-keys` i es conserven a cada actualització. Amb un config seed propi, afegeix-hi aquesta credencial i aquest runner: les notes que mostra Helm després de la instal·lació expliquen com fer-ho (consulta el [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart).

---

## 5. Instal·la el chart

Instal·la el chart al seu propi espai de noms amb els teus values:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

Amb el registre OCI, fes servir `oci://ghcr.io/ansibleforms/charts/ansibleforms` com a chart. En qualsevol cosa que s'executi de manera desatesa, fixa la versió del chart amb `--version`, perquè mai no s'instal·li una versió nova tota sola.

---

## 6. Comprova la instal·lació

El chart inclou una prova que comprova que responen la pàgina web i el port de MySQL:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

La prova acaba amb `OK` quan tots dos responen. No prova cap inici de sessió ni cap tasca, i només comprova el MySQL propi del chart. Fins al chart 7.13.0 falla quan `BASE_URL` està definit, encara que AnsibleForms funcioni.

---

## 7. Obre AnsibleForms

Com arribes a AnsibleForms depèn de com s'exposa el servidor:

<div class="af-tabs" data-tab-group="helmaccess">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="portforward" aria-selected="true">Port forward</button>
<button type="button" role="tab" class="af-tab" data-tab="loadbalancer" aria-selected="false">LoadBalancer</button>
<button type="button" role="tab" class="af-tab" data-tab="ingress" aria-selected="false">Ingress</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="portforward" markdown="1">

Amb el servei `ClusterIP` predeterminat i sense l'ingress (`ingress.enabled: false`), no s'exposa res fora del clúster. Redirigeix un port local per fer-hi un cop d'ull:

```bash
kubectl -n ansibleforms port-forward svc/ansibleforms-server 8080:80
```

Després obre `http://127.0.0.1:8080/`.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="loadbalancer" markdown="1" hidden>

Defineix `services.server.type: LoadBalancer` (opcionalment amb una adreça fixa a `services.server.loadbalancer.ip`), i després espera que el servei obtingui la seva adreça:

```bash
kubectl -n ansibleforms get svc ansibleforms-server -w
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ingress" markdown="1" hidden>

El chart crea un ingress per defecte, amb un nom d'amfitrió provisional. Defineix el nom que porta al teu controlador d'ingress:

```yaml
ingress:
  enabled: true
  className: nginx
  hostname: ansibleforms.example.com
  tls:
    enabled: true
```

Per a un subcamí, com ara `/ansibleforms`, defineix amb ell tant `ingress.path` com [`BASE_URL`](../customization/server.html#env_BASE_URL). Des del chart 7.14.0 ingress-nginx no necessita cap anotació més: el chart defineix `proxy-body-size: 10g`, el límit de la mateixa aplicació per a un fitxer pujat, i cap `rewrite-target`. Per acceptar fitxers més grans, apuja'l juntament amb [`UPLOAD_MAX_GB`](../customization/server.html#env_UPLOAD_MAX_GB):

```yaml
applications:
  server:
    env:
      UPLOAD_MAX_GB: 20
ingress:
  extraAnnotations:
    nginx.ingress.kubernetes.io/proxy-body-size: 20g
```

Fins al chart 7.13.0 ingress-nginx rebutja una petició de més d'1 MB, i per tant una pujada més gran, fins que hi defineixes tu mateix `proxy-body-size`, i un subcamí necessita `nginx.ingress.kubernetes.io/rewrite-target: null` a `ingress.annotations`. Un altre controlador d'ingress té un paràmetre propi per a la mida d'una petició.

Amb l'ingress i un servei `ClusterIP`, el chart defineix [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY)`=1`, per a l'únic controlador d'ingress que hi ha al davant. Amb un altre proxy abans, defineix-hi el teu valor a `applications.server.env`.

El [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart explica el TLS darrere d'un ingress, inclòs el paràmetre del backend que necessita HTTPS al servidor.

</div>
</div>

---

## 8. Inicia sessió

Inicia sessió amb l'usuari administrador, `admin` per defecte. Per llegir la contrasenya del Secret:

```bash
kubectl -n ansibleforms get secret ansibleforms-secrets \
  -o jsonpath='{.data.ADMIN_PASSWORD}' | base64 -d
```

Amb `secrets.existingSecret`, llegeix-la del teu propi Secret.

---

## Un runner a Kubernetes

Amb `runner.enabled`, el chart només instal·la un runner, per a un AnsibleForms instal·lat en un altre lloc: en un altre espai de noms, un altre clúster o en una VM. Truca a l'aplicació i hi manté un WebSocket obert (`RTE_MODE=outbound`, consulta [Modes](../rte/modes.html)), així que no necessita cap base de dades, cap clau de xifratge ni cap port entrant. No renderitza ni aplicació, ni MySQL, ni Service, ni Ingress:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.name=zone-a \
  --set runner.joinToken=afj_...
```

| Valor | Què fa |
|---|---|
| `runner.enabled` | Instal·la només el runner: sense aplicació, sense MySQL, sense Service, sense Ingress |
| `runner.appUrl` | L'adreça de l'aplicació tal com l'obre la gent, amb el seu `BASE_URL` si n'hi ha. Obligatori |
| `runner.name` | El nom de runner amb què s'uneix (`RTE_NAME`). Buit: el nom de la release |
| `runner.joinToken` | Un [token d'unió](../runners/list.html#join-tokens) creat amb l'API de l'aplicació, que es llegeix a la primera arrencada per aprovar el runner a l'instant |
| `runner.appTlsVerify` | `false` accepta el certificat autosignat de l'aplicació (`APP_TLS_VERIFY=0`), només dins d'una xarxa de confiança |
| `containers.rte.podPerJob.enabled` | `true` (el predeterminat) executa el [runner d'AnsibleForms](../rte/runner/), un pod per tasca; `false`, el runner de Node |

Sense token d'unió, el runner demana unir-se i espera fins que un administrador l'aprova a **Connexions > Runners**. Un cop aprovat, inicia sessió amb el seu propi `RTE_TOKEN`, desat al Secret `<release>-keys`: conserva aquest Secret amb la release. L'[instal·lador](installer.html#kubernetes) també instal·la aquest mode runner, quan tries el rol runner i Kubernetes.

**Un pod per tasca.** Per defecte el pod executa el runner d'AnsibleForms (`containers.rte.podPerJob.image`), com fa el pod del servidor: cada tasca s'executa en un pod propi a partir de `containers.rte.image`, i el pod del runner només conserva la seva cua i la seva memòria cau dels fitxers de les tasques. Les tasques no munten cap volum tret que `containers.rte.podPerJob.mounts` n'indiqui un, i les ubica `containers.rte.podPerJob`, no `containers.server` (consulta [Ubicar els pods de les tasques](../rte/runner/kubernetes.html#placing-the-jobs-pods)). `containers.rte.podPerJob.enabled: false` executa en canvi el runner de Node, amb totes les tasques al seu pod. Si vens del runner de Node, els fitxers dels seus playbooks necessiten la mateixa cura que per al [runner del pod del servidor](#4-choose-the-ee-image). Consulta [El runner a Kubernetes](../rte/runner/kubernetes.html#with-helm) per al Role i la resta.

---

## Un builder a Kubernetes

Amb `builder.enabled`, el chart només instal·la el [builder](../rte/builder.html), que compila les imatges EE que defineix un AnsibleForms instal·lat en un altre lloc, des de la 7.9.0, i les puja al seu registre. Truca a l'aplicació com ho fa un runner i hi manté un WebSocket obert, així que no necessita cap base de dades, cap clau de xifratge ni cap port entrant, només la seva sortida cap a l'aplicació i cap als registres. El seu pod necessita un espai de noms al nivell **privileged** de Pod Security (consulta [Pod Security](#pod-security) més avall):

```bash
kubectl create namespace builders
kubectl label namespace builders pod-security.kubernetes.io/enforce=privileged
helm install builder1 ansibleforms/ansibleforms \
  --namespace builders \
  --set builder.enabled=true \
  --set builder.appUrl=https://forms.example.com \
  --set builder.joinToken=afj_...
```

| Valor | Què fa |
|---|---|
| `builder.enabled` | Instal·la només el builder: sense aplicació, sense MySQL, sense runner, sense Service, sense Ingress |
| `builder.appUrl` | L'adreça de l'aplicació tal com l'obre la gent, amb el seu `BASE_URL` si n'hi ha (`CONTROLLER_URL`). Obligatori |
| `builder.name` | El nom de builder amb què s'uneix (`RTE_NAME`). Buit: el nom de la release |
| `builder.joinToken` | Un [token d'unió](../runners/list.html#join-tokens) creat amb l'API de l'aplicació, que es llegeix en el primer inici per aprovar el builder a l'instant |
| `builder.appTlsVerify` | `false` accepta el certificat autosignat de l'aplicació (`CONTROLLER_TLS_VERIFY=0`), només dins d'una xarxa de confiança |
| `builder.token`, `builder.existingTokenSecret` | El seu propi token, de 16 caràcters o més, o un Secret que el conté. Buit: generat una vegada i desat a `<release>-keys` |
| `builder.buildkitHost` | Un altre BuildKit amb què construir (`BUILDKIT_HOST`). Buit: el seu propi buildkitd rootless |
| `builder.image` | La imatge del builder, `ghcr.io/ansibleforms/ansibleforms-rte-builder`: mantén-la a la versió de l'aplicació |
| `builder.resources` | La seva CPU i memòria: 500m i 1Gi sol·licitats, 4 CPU i 8Gi com a màxim, ja que les construccions s'executen a dins |
| `builder.storage` | El seu volum per a la seva cua, els fitxers de les seves construccions i la memòria cau de buildkitd: 50Gi, la classe predeterminada, `ReadWriteOnce` |
| `builder.env` | El seu entorn, com ara `HTTPS_PROXY`, `NO_PROXY`, `NODE_EXTRA_CA_CERTS` o `LOG_LEVEL` |

Renderitza un Deployment, `<release>-builder`, amb una rèplica, el seu volum i el Secret `<release>-keys`. Amb `helm template`, Argo CD o Flux, defineix `builder.token` o `builder.existingTokenSecret`: allà el chart no pot tornar a llegir un token generat. `runner.enabled` i `builder.enabled` junts es rebutgen: instal·la un runner i un builder com a dues releases. La [referència de values](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md) llista la resta.

Sense token d'unió, el builder demana unir-se i espera fins que un administrador l'aprova a **Connexions > Builders**. Un cop aprovat, inicia sessió amb el seu propi `RTE_TOKEN`: conserva el Secret `<release>-keys` amb la release. L'[instal·lador](installer.html#kubernetes) també instal·la aquest mode builder, quan tries el rol builder i Kubernetes.

Per comprovar-lo, `kubectl logs deploy/<release>-builder` diu `dialing the controller at ...`, i el pod passa a Ready un cop l'aplicació l'ha acollit. `helm test` comprova que l'aplicació a `builder.appUrl` respon des de l'espai de noms del builder.

### Pod Security

El builder construeix amb un buildkitd rootless propi, que crea espais de noms d'usuari. El seu pod s'executa com a uid 1000, mai com a root i mai privilegiat, però amb aquests paràmetres:

| Paràmetre | Per què |
|---|---|
| `seccompProfile: Unconfined` | El perfil predeterminat rebutja l'espai de noms d'usuari que crea buildkitd |
| `appArmorProfile: Unconfined` | El perfil d'AppArmor del runtime rebutja els seus muntatges, als nodes amb AppArmor. Necessita Kubernetes 1.30 o posterior |
| `allowPrivilegeEscalation: true` | newuidmap i newgidmap només obtenen les seves capacitats de fitxer amb això |
| `capabilities: drop ALL, add SETUID SETGID` | Les dues capacitats d'aquestes capacitats de fitxer, cap altra |

Incompleixen els Pod Security Standards **baseline** i **restricted**, així que només un espai de noms a **privileged** admet el pod; en qualsevol altre, el seu ReplicaSet informa de `violates PodSecurity` i no s'inicia cap pod. Els nodes amb Ubuntu 23.10 o posterior també restringeixen els espais de noms d'usuari sense privilegis a través d'AppArmor: defineix `kernel.apparmor_restrict_unprivileged_userns=0` als nodes que executen el builder. Amb un `builder.buildkitHost` que indiqui un BuildKit on arriba, el builder no inicia cap buildkitd, i el seu pod s'executa tal com demana **restricted**.

---

## Desinstal·lació

`helm uninstall` elimina la release però en conserva les dades, perquè la mateixa release, instal·lada de nou, les torni a trobar:

```bash
helm uninstall ansibleforms --namespace ansibleforms
```

Deixa tots els PersistentVolumeClaim que ha creat el chart, el Secret `<release>-keys` i el Secret `<release>-secrets` quan l'ha generat el chart (`secrets.generate`). Tornar a instal·lar la mateixa release al mateix espai de noms els recupera tal com són: la mateixa base de dades, la mateixa clau de xifratge i, per a un runner o un builder, el mateix `RTE_TOKEN` amb què l'aplicació l'ha aprovat. Això és `keepOnUninstall`, activat per defecte; posa'l a `false` abans d'instal·lar i `helm uninstall` els suprimeix amb la resta.

Per eliminar el que s'ha conservat, quan estiguis segur que les dades poden desaparèixer:

```bash
kubectl delete pvc,secret -l app.kubernetes.io/instance=<release> -n <namespace>
```

Eliminar l'espai de noms també elimina tot el que conté. Un volum amb una StorageClass de política de reclamació `Retain` es manté com a PersistentVolume després que el seu claim desaparegui: elimina'l amb `kubectl delete pv` si és el que vols.

---

## Passos següents

El [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart explica la resta de la configuració:

* **La teva pròpia base de dades** : defineix `mysql.enabled: false` i fes que AnsibleForms apunti a un servidor MySQL existent
* **Formularis des de ConfigMaps** : proporciona els fitxers de formulari i `custom.js` a través de ConfigMaps. `forms.configMap`, per a `config.yaml`, és obsolet des de la 7.11.0 i s'elimina a la 8.0: desa els rols, les categories i les constants en un repositori
* **Pàgines de configuració de només lectura** : el chart defineix [`ALLOW_ENV_EDIT`](../customization/configuration.html#env_ALLOW_ENV_EDIT)`=0`, així que les variables d'entorn es canvien als values, a `applications.server.env`
* **Polítiques de xarxa** : `networkPolicy.enabled` només deixa que el servidor arribi al MySQL del chart, i `networkPolicy.server` limita qui arriba al servidor. Totes dues estan desactivades per defecte, i necessiten un connector de xarxa que les apliqui
* **Reinicis en cas de canvi** : `rollOnChange.enabled`, activat per defecte, reinicia els pods quan una actualització canvia el Secret del chart o el `my.cnf` de MySQL; `rollOnChange.external` ho fa per a un Secret o uns ConfigMaps de formularis propis
* **HTTPS darrere d'un ingress**, recursos, ubicació als nodes i registres privats
* **El runner al costat de l'aplicació** : el seu token, un entorn d'execució propi, o cap

Per passar a una versió més nova, consulta [Actualitzar a Kubernetes](../upgrading/kubernetes.html).
