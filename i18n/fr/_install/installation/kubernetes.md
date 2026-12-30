---
layout: default
title: "Kubernetes"
parent: "Installation"
nav_order: 4
translated_from: a14e1ee987a74b0dfa7057a8b6ca8c6e31afd8d8
---

# Kubernetes
{: .no_toc }

Installer AnsibleForms et sa base de données MySQL avec le chart Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Le chart Helm déploie AnsibleForms avec MySQL et le runner qui exécute ses playbooks (voir la [référence des valeurs](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md)). L'[installateur](installer.html) installe aussi le chart, à partir de quelques questions, et met à niveau une release qu'il n'a pas installée. Le même chart installe aussi un runner ou un builder seul, pour un AnsibleForms qui tourne ailleurs (voir [Un runner sur Kubernetes](#a-runner-on-kubernetes) et [Un builder sur Kubernetes](#a-builder-on-kubernetes)).

---

## Prérequis

Avant de commencer, il vous faut :

* **Un cluster Kubernetes** : avec `kubectl` configuré pour le joindre
* **Helm 3** : pour installer et mettre à niveau le chart
* **Du stockage** : une StorageClass pour le provisionnement dynamique, ou des PersistentVolumes créés à l'avance
* **Contrôleur d'ingress** : pour exposer AnsibleForms via un ingress, le choix par défaut du chart ; sans contrôleur, mettez `ingress.enabled: false`

---

## 1. Récupérer les valeurs du chart

Récupérez les valeurs par défaut du chart dans un fichier où les consulter, depuis le dépôt du chart ou depuis le registre OCI :

<div class="af-tabs" data-tab-group="helmsource">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="repo" aria-selected="true">Dépôt du chart</button>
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

Aucun dépôt à ajouter : le chart est récupéré depuis le GitHub Container Registry.

```bash
helm show values oci://ghcr.io/ansibleforms/charts/ansibleforms > default_values.yaml
```

</div>
</div>

Créez ensuite un fichier à vous, `my_values.yaml`, avec **uniquement les valeurs que vous changez**, comme le montrent les étapes suivantes. Les valeurs par défaut comprennent la version de chaque image, une copie complète ferait donc encore tourner l'ancienne version après une [mise à niveau](../upgrading/kubernetes.html#your-values-file).

---

## 2. Configurer le stockage

AnsibleForms et MySQL stockent tous deux leurs données sur un volume persistant. Définissez la StorageClass et la taille de chacun :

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

Un `className` vide utilise la StorageClass par défaut du cluster. Le mode d'accès vaut `ReadWriteMany` par défaut, ce que beaucoup de classes de stockage ne proposent pas ; `ReadWriteOnce` convient avec un seul réplica. Pour des PersistentVolumes créés à l'avance, voir le [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) du chart.

---

## 3. Définir les identifiants

AnsibleForms a besoin d'un compte admin, d'un mot de passe de base de données et d'un `ENCRYPTION_SECRET`, la clé qui chiffre les identifiants stockés dans AnsibleForms. Pour changer cette clé plus tard, mettez l'ancienne dans [`ENCRYPTION_SECRET_PREVIOUS`](../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) le temps d'un démarrage : chaque secret stocké est alors rechiffré avec la nouvelle clé. Fournissez-les de l'une de ces trois façons :

<div class="af-tabs" data-tab-group="helmcreds">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="values" aria-selected="true">Dans le fichier de valeurs</button>
<button type="button" role="tab" class="af-tab" data-tab="generate" aria-selected="false">Générés par le chart</button>
<button type="button" role="tab" class="af-tab" data-tab="existing" aria-selected="false">Secret existant</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="values" markdown="1">

Définissez-les dans `my_values.yaml`. Le chart les stocke dans un Secret nommé `<release>-secrets` :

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

Laissez le chart générer ce que vous ne fournissez pas, à la première installation. Il garde ensuite les mêmes valeurs à chaque mise à niveau :

```bash
--set secrets.generate=true
```

Cela ne fonctionne pas avec Argo CD ou Flux, qui génèrent le rendu du chart sans accès au cluster (voir [Argo CD et Flux](#argo-cd-and-flux)). Le Secret généré survit à `helm uninstall` ; sauvegardez-le, car `ENCRYPTION_SECRET` ne peut pas être récupéré.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="existing" markdown="1" hidden>

Faites pointer le chart vers un Secret que vous gérez, par exemple avec External Secrets, Sealed Secrets ou SOPS. Le chart n'en crée alors aucun :

```yaml
secrets:
  existingSecret: ansibleforms-credentials
```

Le Secret doit contenir `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET`, `ADMIN_USERNAME` et `ADMIN_PASSWORD`.

</div>
</div>

**Le root de MySQL.** Sur une nouvelle installation à partir du chart 7.14.0, le root du MySQL du chart ne se connecte que depuis l'intérieur de son pod, avec un mot de passe à lui. Le chart le génère une seule fois dans le Secret `<release>-keys`, même avec `secrets.existingSecret`. Pour le choisir, définissez `applications.mysql.rootPassword`, ou nommez un de vos Secrets avec la clé `MYSQL_ROOT_PASSWORD` dans `containers.mysql.existingRootSecret` ; MySQL ne le prend qu'à son premier démarrage. Tant que `applications.mysql.user` vaut `root`, et sur une installation faite par un chart plus ancien, root a le mot de passe de la base de données et se connecte depuis n'importe quel hôte : voir [De la 7.13 à la 7.14](../upgrading/kubernetes.html#from-713-to-714).

### Argo CD et Flux

Tous deux génèrent le rendu du chart avec `helm template`, où il ne peut pas relire ce qu'il a généré. Il refuse alors le rendu tant que vous n'avez pas défini ces valeurs, en plus des identifiants ci-dessus :

| Valeur | Que définir |
|---|---|
| `applications.mysql.user` | L'utilisateur de la base de données : `ansibleforms` pour une nouvelle installation, `root` pour une release installée par le chart 6.x |
| `applications.server.env.ACCESS_TOKEN_SECRET` | La clé qui signe les sessions, une longue chaîne aléatoire |
| `applications.rte.token` | Le jeton entre l'application et le runner, de 16 caractères ou plus, ou `containers.rte.existingTokenSecret`, un Secret qui le contient |

Sur une nouvelle installation à partir du chart 7.14.0, définissez aussi `applications.mysql.rootPassword` ou `containers.mysql.existingRootSecret`. Le chart ne refuse pas sans cela, mais il ne peut pas y générer de mot de passe root : le root de MySQL reçoit alors le mot de passe de la base de données, toujours depuis l'intérieur du pod seulement.

---

## 4. Choisir l'image EE

AnsibleForms 7 n'exécute lui-même aucun playbook : c'est un runner qui le fait (voir [Comment s'exécute un job](../run/)). Le chart en fait tourner un comme second conteneur dans le pod du serveur (`containers.rte`) et l'enregistre comme runner par défaut `rte`, les formulaires de playbook fonctionnent donc sans aucune configuration. Depuis la 7.3.0, l'application l'appelle sur `127.0.0.1` et garde un WebSocket ouvert (`RTE_MODE=inbound`, voir [Modes](../rte/modes.html)) : le runner ne reçoit aucun paramètre de base de données ni aucune clé de chiffrement. Le seed de configuration du chart déclare un identifiant de type AnsibleForms avec le jeton et cette adresse, et le runner, en mode entrant, qui s'authentifie avec. Ce runner est le [runner AnsibleForms](../rte/runner/), qui exécute chaque job dans un pod à lui, dans le namespace de la release et à partir de l'image d'un environnement d'exécution, `containers.rte.image`, supprimé une fois le job terminé. L'application envoie les fichiers du job par le socket, si bien que chaque job démarre dans un conteneur propre et n'a besoin d'aucun volume partagé. Le chart ajoute le ServiceAccount, le Role et le RoleBinding dont le runner a besoin (voir [Le runner sur Kubernetes](../rte/runner/kubernetes.html#with-helm)), et seul le conteneur du runner reçoit leur jeton, jamais l'application.

L'image par défaut, `ghcr.io/ansibleforms/ansibleforms-rte-full`, contient ansible avec ses collections et les bibliothèques Python qu'avait l'image 6.5. Pour plus, ou moins, construisez la vôtre sur l'une des trois couches d'image (`ansibleforms-rte-base`, `-rte-core` ou `-rte-full`, voir [Les images EE](../rte/images.html)) et faites pointer le chart dessus :

```yaml
containers:
  rte:
    image: registry.example.com/my-rte:7       # l'image qu'exécutent les pods des jobs
    podPerJob:
      enabled: true                             # false : le runner Node, chaque job dans son conteneur
      image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
      mounts: []
applications:
  rte:
    env:
      ANSIBLE_PATH: /app/dist/persistent/playbooks
```

**Les volumes dans les jobs.** Le pod d'un job ne monte aucun volume sauf si `containers.rte.podPerJob.mounts` en liste un : son playbook voit les fichiers qu'apporte le job (le playbook, son dépôt, son inventaire) et ce que contient son image. Chaque entrée donne au pod de chaque job un chemin du conteneur du runner, en lecture seule sauf avec `readWrite` :

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # dans le conteneur du runner
          mountPath: /home/node/.ssh         # dans le pod de chaque job
        - path: /app/dist/persistent/vars
          mountPath: /vars
          readWrite: true
```

Le chemin se trouve sur l'un des volumes du conteneur du runner : celui de l'application, à `/app/dist/persistent` et `/home/node/.ssh`, ou un Secret ou une ConfigMap de `extraVolumes` monté avec `containers.rte.extraVolumeMounts`. Un claim qui n'est que `ReadWriteOnce` attache le pod de chaque job au nœud du pod du runner ; `ReadWriteMany` leur permet de tourner sur n'importe quel nœud.

**Placer les jobs.** Depuis le runner 7.10.0, `containers.rte.podPerJob` prend `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` et `resources` pour les pods des jobs, comme `containers.server` les prend pour le pod serveur, où `resources` dimensionne le conteneur de l'application (celui du runner est `containers.rte.resources`). Les `resources` des jobs vont sur les deux conteneurs d'un job, celui du job et son init container `agent` ; sans elles, ils ne demandent rien, et un LimitRange du namespace leur donne ses valeurs par défaut. Une valeur de `nodeSelector` est une chaîne : mettez un nombre ou un booléen entre guillemets, comme `zone: '01'` :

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

Un claim `ReadWriteOnce` dans `mounts` continue d'attacher les jobs au nœud du runner, qui doit alors correspondre aussi à ces valeurs (voir [Placer les pods des jobs](../rte/runner/kubernetes.html#placing-the-jobs-pods)).

**Des jobs sur un nouveau nœud.** Un nœud qu'un autoscaler vient d'ajouter peut refuser un moment la connexion du runner au pod d'un job. Depuis la 7.11.0, le runner réessaie, comme l'indiquent ces valeurs de `containers.rte.podPerJob` :

| Valeur | Ce qu'elle fait |
|---|---|
| `attachRetrySeconds` | Pendant combien de temps il réessaie, en secondes : 120 par défaut, de 0 à 3600, `0` pour ne pas réessayer |
| `attachBackoffSeconds` | La plus longue attente entre deux essais, en secondes : 2 par défaut, de 1 à 60 |

**Le runner Node.** `containers.rte.podPerJob.enabled: false` exécute le [runner Node](../rte/run.html) depuis `containers.rte.image` lui-même, exactement comme avant : chaque job tourne dans son propre conteneur, sur le volume de l'application, et le chart ne génère ni ServiceAccount, ni Role, ni RoleBinding.

**Mise à niveau depuis le runner Node.** Un chart jusqu'à la 7.8.0 exécutait le runner Node. Les jobs tournent désormais dans des pods à eux au lieu du conteneur du runner sur le volume de l'application. Un playbook qui lisait des fichiers de ce volume hors de son dépôt, comme la clé SSH à `/home/node/.ssh` ou des fichiers de vars sous `/app/dist/persistent`, en a besoin dans son dépôt ou son image, comme identifiants du formulaire, ou listés dans `mounts`. Pour garder le runner Node, définissez `containers.rte.podPerJob.enabled: false` avant la mise à niveau.

Le jeton entre l'application et le runner, et la clé qui signe les sessions, sont générés à la première installation dans le Secret `<release>-keys` et conservés à chaque mise à niveau. Avec un seed de configuration à vous, ajoutez-y cet identifiant et ce runner : les notes que Helm affiche après l'installation montrent comment faire (voir le [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) du chart).

---

## 5. Installer le chart

Installez le chart dans son propre namespace avec vos valeurs :

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

Avec le registre OCI, utilisez `oci://ghcr.io/ansibleforms/charts/ansibleforms` comme chart. Dans tout ce qui tourne sans surveillance, fixez la version du chart avec `--version`, pour qu'une nouvelle version ne soit jamais installée d'elle-même.

---

## 6. Vérifier l'installation

Le chart inclut un test qui vérifie que la page web et le port de MySQL répondent :

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

Le test se termine par `OK` quand les deux répondent. Il n'essaie ni connexion d'utilisateur ni job, et ne vérifie que le MySQL propre au chart. Jusqu'au chart 7.13.0, il échoue quand `BASE_URL` est défini, bien qu'AnsibleForms fonctionne.

---

## 7. Ouvrir AnsibleForms

La façon d'atteindre AnsibleForms dépend de la manière dont le serveur est exposé :

<div class="af-tabs" data-tab-group="helmaccess">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="portforward" aria-selected="true">Port forward</button>
<button type="button" role="tab" class="af-tab" data-tab="loadbalancer" aria-selected="false">LoadBalancer</button>
<button type="button" role="tab" class="af-tab" data-tab="ingress" aria-selected="false">Ingress</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="portforward" markdown="1">

Avec le service `ClusterIP` par défaut et sans l'ingress (`ingress.enabled: false`), rien n'est exposé hors du cluster. Redirigez un port local pour y jeter un œil :

```bash
kubectl -n ansibleforms port-forward svc/ansibleforms-server 8080:80
```

Ouvrez ensuite `http://127.0.0.1:8080/`.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="loadbalancer" markdown="1" hidden>

Définissez `services.server.type: LoadBalancer` (éventuellement avec une adresse fixe dans `services.server.loadbalancer.ip`), puis attendez que le service obtienne son adresse :

```bash
kubectl -n ansibleforms get svc ansibleforms-server -w
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ingress" markdown="1" hidden>

Le chart crée un ingress par défaut, avec un nom d'hôte provisoire. Définissez le nom qui mène à votre contrôleur d'ingress :

```yaml
ingress:
  enabled: true
  className: nginx
  hostname: ansibleforms.example.com
  tls:
    enabled: true
```

Pour un sous-chemin, comme `/ansibleforms`, réglez `ingress.path` et [`BASE_URL`](../customization/server.html#env_BASE_URL) tous deux dessus. Depuis le chart 7.14.0, ingress-nginx n'a besoin d'aucune annotation de plus : le chart définit `proxy-body-size: 10g`, la limite propre de l'application pour un fichier téléversé, et aucun `rewrite-target`. Pour accepter des fichiers plus gros, augmentez-la en même temps que [`UPLOAD_MAX_GB`](../customization/server.html#env_UPLOAD_MAX_GB) :

```yaml
applications:
  server:
    env:
      UPLOAD_MAX_GB: 20
ingress:
  extraAnnotations:
    nginx.ingress.kubernetes.io/proxy-body-size: 20g
```

Jusqu'au chart 7.13.0, ingress-nginx refuse une requête de plus de 1 Mo, et donc un téléversement plus gros, tant que vous n'y définissez pas vous-même `proxy-body-size`, et un sous-chemin nécessite `nginx.ingress.kubernetes.io/rewrite-target: null` sous `ingress.annotations`. Un autre contrôleur ingress a son propre réglage pour la taille d'une requête.

Avec l'ingress et un service `ClusterIP`, le chart définit [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY)`=1`, pour le seul contrôleur d'ingress placé devant. Avec un autre proxy avant lui, définissez votre propre valeur sous `applications.server.env`.

Le [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) du chart couvre le TLS derrière un ingress, y compris le paramètre de backend dont le HTTPS sur le serveur a besoin.

</div>
</div>

---

## 8. Se connecter

Connectez-vous avec l'utilisateur admin, `admin` par défaut. Pour lire le mot de passe dans le Secret :

```bash
kubectl -n ansibleforms get secret ansibleforms-secrets \
  -o jsonpath='{.data.ADMIN_PASSWORD}' | base64 -d
```

Avec `secrets.existingSecret`, lisez-le plutôt dans votre propre Secret.

---

## Un runner sur Kubernetes

Avec `runner.enabled`, le chart n'installe qu'un runner, pour un AnsibleForms installé ailleurs : dans un autre namespace, un autre cluster ou sur une VM. Il appelle l'application et garde un WebSocket ouvert (`RTE_MODE=outbound`, voir [Modes](../rte/modes.html)), il n'a donc besoin d'aucune base de données, d'aucune clé de chiffrement ni d'aucun port entrant. Il ne génère ni application, ni MySQL, ni Service, ni Ingress :

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.name=zone-a \
  --set runner.joinToken=afj_...
```

| Valeur | Ce qu'elle fait |
|---|---|
| `runner.enabled` | N'installe que le runner : ni application, ni MySQL, ni Service, ni Ingress |
| `runner.appUrl` | L'adresse de l'application telle que les gens l'ouvrent, avec son `BASE_URL` s'il y en a un. Obligatoire |
| `runner.name` | Le nom de runner sous lequel il rejoint (`RTE_NAME`). Vide : le nom de la release |
| `runner.joinToken` | Un [jeton d'adhésion](../runners/list.html#join-tokens) créé avec l'API de l'application, lu au premier démarrage pour approuver le runner tout de suite |
| `runner.appTlsVerify` | `false` accepte le certificat auto-signé de l'application (`APP_TLS_VERIFY=0`), à l'intérieur d'un réseau de confiance uniquement |
| `containers.rte.podPerJob.enabled` | `true` (par défaut) exécute le [runner AnsibleForms](../rte/runner/), un pod par job ; `false` le runner Node |

Sans jeton d'adhésion, le runner demande à rejoindre l'instance et attend qu'un admin l'approuve sous **Connexions > Runners**. Une fois approuvé, il s'authentifie avec son propre `RTE_TOKEN`, conservé dans le Secret `<release>-keys` : gardez ce Secret avec la release. L'[installateur](installer.html#kubernetes) installe aussi ce mode runner, quand vous choisissez le rôle runner et Kubernetes.

**Un pod par job.** Par défaut, le pod exécute le runner AnsibleForms (`containers.rte.podPerJob.image`), comme le pod du serveur : chaque job tourne dans un pod à lui à partir de `containers.rte.image`, et le pod du runner ne garde que son spool et son cache des fichiers des jobs. Les jobs ne montent aucun volume sauf si `containers.rte.podPerJob.mounts` en liste un, et sont placés par `containers.rte.podPerJob`, pas `containers.server` (voir [Placer les pods des jobs](../rte/runner/kubernetes.html#placing-the-jobs-pods)). `containers.rte.podPerJob.enabled: false` exécute à la place le runner Node, avec tous les jobs dans son propre pod. En venant du runner Node, les fichiers de ses playbooks demandent le même soin que pour [le runner du pod du serveur](#4-choose-the-ee-image). Voir [Le runner sur Kubernetes](../rte/runner/kubernetes.html#with-helm) pour le Role et le reste.

---

## Un builder sur Kubernetes

Avec `builder.enabled`, le chart n'installe que le [builder](../rte/builder.html), qui construit les images EE que définit un AnsibleForms installé ailleurs, à partir de la 7.9.0, et les pousse vers leur registre. Il appelle l'application comme le fait un runner et garde un WebSocket ouvert, il n'a donc besoin d'aucune base de données, d'aucune clé de chiffrement ni d'aucun port entrant, seulement d'un accès sortant vers l'application et les registres. Son pod a besoin d'un namespace au niveau Pod Security **privileged** (voir [Pod Security](#pod-security) plus bas) :

```bash
kubectl create namespace builders
kubectl label namespace builders pod-security.kubernetes.io/enforce=privileged
helm install builder1 ansibleforms/ansibleforms \
  --namespace builders \
  --set builder.enabled=true \
  --set builder.appUrl=https://forms.example.com \
  --set builder.joinToken=afj_...
```

| Valeur | Ce qu'elle fait |
|---|---|
| `builder.enabled` | N'installe que le builder : ni application, ni MySQL, ni runner, ni Service, ni Ingress |
| `builder.appUrl` | L'adresse de l'application telle que les gens l'ouvrent, avec son `BASE_URL` s'il y en a un (`CONTROLLER_URL`). Obligatoire |
| `builder.name` | Le nom de builder sous lequel il rejoint (`RTE_NAME`). Vide : le nom de la release |
| `builder.joinToken` | Un [jeton d'adhésion](../runners/list.html#join-tokens) créé avec l'API de l'application, lu au premier démarrage pour approuver le builder tout de suite |
| `builder.appTlsVerify` | `false` accepte le certificat auto-signé de l'application (`CONTROLLER_TLS_VERIFY=0`), à l'intérieur d'un réseau de confiance uniquement |
| `builder.token`, `builder.existingTokenSecret` | Son propre jeton, de 16 caractères ou plus, ou un Secret qui le contient. Vide : généré une fois et gardé dans `<release>-keys` |
| `builder.buildkitHost` | Un autre BuildKit avec lequel construire (`BUILDKIT_HOST`). Vide : son propre buildkitd rootless |
| `builder.image` | L'image du builder, `ghcr.io/ansibleforms/ansibleforms-rte-builder` : gardez-la sur la version de l'application |
| `builder.resources` | Son CPU et sa mémoire : 500m et 1Gi demandés, 4 CPU et 8Gi au plus, car les builds tournent à l'intérieur |
| `builder.storage` | Son volume pour son spool, les fichiers de ses constructions et le cache de buildkitd : 50Gi, la classe par défaut, `ReadWriteOnce` |
| `builder.env` | Son environnement, comme `HTTPS_PROXY`, `NO_PROXY`, `NODE_EXTRA_CA_CERTS` ou `LOG_LEVEL` |

Il génère un Deployment, `<release>-builder`, avec un réplica, son volume et le Secret `<release>-keys`. Avec `helm template`, Argo CD ou Flux, définissez `builder.token` ou `builder.existingTokenSecret` : le chart ne peut pas y relire un jeton généré. `runner.enabled` et `builder.enabled` ensemble sont refusés : installez un runner et un builder comme deux releases. La [référence des valeurs](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md) liste le reste.

Sans jeton d'adhésion, le builder demande à rejoindre l'instance et attend qu'un admin l'approuve sous **Connexions > Builders**. Une fois approuvé, il s'authentifie avec son propre `RTE_TOKEN` : gardez le Secret `<release>-keys` avec la release. L'[installateur](installer.html#kubernetes) installe aussi ce mode builder, quand vous choisissez le rôle builder et Kubernetes.

Pour le vérifier, `kubectl logs deploy/<release>-builder` affiche `dialing the controller at ...`, et le pod passe à Ready une fois que l'application l'a accueilli. `helm test` vérifie que l'application à `builder.appUrl` répond depuis le namespace du builder.

### Pod Security

Le builder construit avec un buildkitd rootless à lui, qui crée des namespaces utilisateur. Son pod tourne avec l'uid 1000, jamais en root et jamais en privilégié, mais avec ces paramètres :

| Paramètre | Pourquoi |
|---|---|
| `seccompProfile: Unconfined` | Le profil par défaut refuse le namespace utilisateur que crée buildkitd |
| `appArmorProfile: Unconfined` | Le profil AppArmor du runtime refuse ses montages, sur les nœuds avec AppArmor. Nécessite Kubernetes 1.30 ou ultérieur |
| `allowPrivilegeEscalation: true` | newuidmap et newgidmap n'obtiennent leurs capacités de fichier qu'avec lui |
| `capabilities: drop ALL, add SETUID SETGID` | Les deux capacités de ces capacités de fichier, aucune autre |

Ils enfreignent les Pod Security Standards **baseline** et **restricted**, si bien que seul un namespace au niveau **privileged** admet le pod ; ailleurs, son ReplicaSet signale `violates PodSecurity` et aucun pod ne démarre. Les nœuds sous Ubuntu 23.10 ou ultérieur restreignent aussi les namespaces utilisateur non privilégiés via AppArmor : définissez `kernel.apparmor_restrict_unprivileged_userns=0` sur les nœuds qui exécutent le builder. Avec `builder.buildkitHost` désignant un BuildKit qu'il atteint à la place, le builder ne démarre aucun buildkitd, et son pod tourne comme **restricted** l'exige.

---

## Désinstallation

`helm uninstall` supprime la release mais garde ses données, pour que la même release installée à nouveau les retrouve :

```bash
helm uninstall ansibleforms --namespace ansibleforms
```

Il laisse chaque PersistentVolumeClaim créé par le chart, le Secret `<release>-keys`, et le Secret `<release>-secrets` quand le chart l'a généré (`secrets.generate`). Réinstaller la même release dans le même namespace les reprend tels quels : la même base de données, la même clé de chiffrement et, pour un runner ou un builder, le même `RTE_TOKEN` avec lequel l'application l'a approuvé. C'est `keepOnUninstall`, activé par défaut ; mettez-le à `false` avant l'installation et `helm uninstall` les supprime avec le reste.

Pour supprimer ce qui a été gardé, une fois sûr que les données peuvent disparaître :

```bash
kubectl delete pvc,secret -l app.kubernetes.io/instance=<release> -n <namespace>
```

Supprimer le namespace emporte aussi tout ce qu'il contient. Un volume dont la StorageClass a la politique de récupération `Retain` reste en PersistentVolume après la disparition de son claim : supprimez-le avec `kubectl delete pv` si c'est bien votre intention.

---

## Étapes suivantes

Le [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) du chart couvre le reste de la configuration :

* **Votre propre base de données** : définissez `mysql.enabled: false` et faites pointer AnsibleForms vers un serveur MySQL existant
* **Formulaires depuis des ConfigMaps** : fournissez les fichiers de formulaire et `custom.js` par des ConfigMaps. `forms.configMap`, pour `config.yaml`, est obsolète depuis la 7.11.0 et supprimé dans la 8.0 : conservez les rôles, les catégories et les constantes dans un dépôt
* **Pages de paramètres en lecture seule** : le chart définit [`ALLOW_ENV_EDIT`](../customization/configuration.html#env_ALLOW_ENV_EDIT)`=0`, si bien que les variables d'environnement se modifient dans les values, sous `applications.server.env`
* **Politiques réseau** : `networkPolicy.enabled` ne laisse que le serveur atteindre le MySQL du chart, et `networkPolicy.server` limite qui atteint le serveur. Les deux sont désactivées par défaut, et ont besoin d'un plugin réseau qui les applique
* **Redémarrages lors d'un changement** : `rollOnChange.enabled`, activé par défaut, redémarre les pods quand une mise à niveau change le Secret du chart ou le `my.cnf` de MySQL ; `rollOnChange.external` fait de même pour un Secret ou des ConfigMaps de formulaires à vous
* **Le HTTPS derrière un ingress**, les ressources, le placement sur les nœuds et les registres privés
* **Le runner à côté de l'application** : son jeton, votre propre environnement d'exécution, ou aucun

Pour passer à une version plus récente, voir [Mise à niveau sur Kubernetes](../upgrading/kubernetes.html).
