---
layout: default
title: "Modes"
parent: "Runner d'AnsibleForms"
nav_order: 1
translated_from: ccd7d5597dd80a1a87b5c558e0317acd324378e4
---

# Com parla un runner amb el controlador
{: .no_toc }

Sortint, entrant o base de dades: qui truca a qui, i què hi passa
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: des de la 7.3.0 un runner parla amb el controlador per un sol WebSocket i no té cap credencial de base de dades. Tria el mode que s'adapti a la xarxa que hi ha entre tots dos: qui pot obrir una connexió cap a qui, i per quins proxies i tallafocs passa.

---

## Els tres modes

[`RTE_MODE`](../customization/server.html#env_RTE_MODE) al runner indica com arriba al controlador; la seva entrada a **Connexions > Runners** mostra el mateix **Mode**:

| Mode | Qui obre la connexió | Què té el runner | Per a |
|---|---|---|---|
| `outbound` | El runner truca al controlador a [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) i manté un WebSocket obert | El seu `RTE_TOKEN`, cap credencial de base de dades | Una DMZ, NAT, o una zona que no permet connexions entrants: res no arriba al runner des de fora |
| `inbound` | El controlador truca al runner a l'adreça de la seva credencial i manté un WebSocket obert | El seu `RTE_TOKEN`, cap credencial de base de dades | Una xarxa on la banda central obre totes les connexions, un projecte compose, un pod |
| `database` (obsolet) | El controlador crida l'API del runner per HTTP, i el runner llegeix i escriu ell mateix la base de dades del controlador | Les credencials de la base de dades (`DB_*`) i `ENCRYPTION_SECRET` | El comportament de la 7.0 a la 7.2, eliminat a la 8.0.0 |

Sense `RTE_MODE` el [runner d'AnsibleForms](runner/) és sortint; no té mode database i no arrenca si s'hi defineix. El [runner de Node](run.html) s'executa llavors en mode database, durant tota la 7.x, i registra un avís `[DEPRECATED] This runner runs in database mode` en arrencar. Un runner afegit abans de la 7.3.0 té el mode **Base de dades (obsolet)** fins que [el passis a un altre](#database-deprecated).

---

## Sortint

El runner obre la connexió, així que funciona des d'una xarxa que no accepta cap connexió entrant:

* **El socket** : el runner truca a `CONTROLLER_URL` amb `/api/v2/rte/socket` afegit, per `wss://` (`ws://` per a una adreça `http://`), amb el seu `RTE_TOKEN` i el nom del seu runner, [`RTE_NAME`](../customization/server.html#env_RTE_NAME). Torna a trucar quan el socket cau
* **La primera vegada** : demana unir-se, i el seu runner espera l'aprovació d'un admin a **Connexions > Runners**, connectat però sense tasques (vegeu [Demanar unir-se](../runners/list.html#asking-to-join)). Un token d'unió, [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN), l'aprova a l'instant. A partir d'aleshores inicia sessió amb el seu propi token
* **La xarxa** : només des de la zona del runner cap al controlador, al port del controlador, a través d'un proxy quan ho indica `HTTPS_PROXY`. Un proxy invers davant del controlador ha de deixar passar el WebSocket en aquest camí (vegeu [WebSockets dels runners](../production/reverse-proxy.html#runner-websockets))
* **El certificat** : es comprova el certificat del controlador. Indica una CA privada amb `NODE_EXTRA_CA_CERTS`, o, només dins d'una xarxa de confiança, desactiva la comprovació amb [`CONTROLLER_TLS_VERIFY=0`](../customization/server.html#env_CONTROLLER_TLS_VERIFY)
* **El runner** : no necessita cap adreça, així que la seva credencial AnsibleForms només conté el token
* **Preparat** : `/ready` respon `503` fins que el socket cap al controlador està obert, i al [runner d'AnsibleForms](runner/) des de la 7.14.0 també mentre no pot fer servir el seu motor

Amb diversos nodes del controlador darrere d'un balancejador de càrrega, el node al qual arriba el runner en té el socket. Qualsevol node pot llançar una tasca: el node que té el socket l'envia al runner, en menys de dos segons quan la tasca s'ha llançat en un altre node.

---

## Entrant

El runner escolta al seu `PORT`, i el controlador hi truca a l'adreça de la seva credencial, amb `/rte/v1/socket` afegit i el token del runner. Amb diversos nodes del controlador, cada vegada només un té el socket de cada runner entrant; quan aquest node s'atura, un altre pren el relleu i hi torna a trucar. El controlador necessita l'entrada del runner a **Connexions > Runners** abans de poder-hi trucar: tipus AnsibleForms, mode **Entrant**, i una credencial AnsibleForms amb l'adreça del runner i el seu `RTE_TOKEN`. Hi arriba d'una de dues maneres:

| Com | Què cal definir |
|---|---|
| El runner demana unir-se | `CONTROLLER_URL` i [`RTE_URL`](../customization/server.html#env_RTE_URL) (l'adreça a la qual truca el controlador). El runner fa una sola crida, `POST /api/v2/rte/register`, i espera l'aprovació d'un admin: el controlador hi truca un cop aprovat (vegeu [Demanar unir-se](../runners/list.html#asking-to-join)). Amb `RTE_JOIN_TOKEN` s'aprova a l'instant. Un runner entrant amb `CONTROLLER_URL` però sense `RTE_URL` es nega a arrencar |
| Afegeixes tu el runner | Sense `CONTROLLER_URL`: afegeix el runner a **Connexions > Runners**, o al [config seed](../seed/), com mostra [El runner de Node](run.html#start-it) |

El projecte Docker Compose, el chart de Helm i el controlador de l'instal·lador executen el seu propi runner d'aquesta manera, entrant, declarat pel seed.

**Per HTTPS.** Amb [`HTTPS=1`](../customization/server.html#env_HTTPS) el runner serveix el seu socket per TLS, amb la clau i el certificat d'[`HTTPS_KEY`](../customization/server.html#env_HTTPS_KEY) i [`HTTPS_CERT`](../customization/server.html#env_HTTPS_CERT) (`key.pem` i `cert.pem` a la seva carpeta `certificates` per defecte). Un runner amb un `RTE_URL` `https://` envia aquest certificat quan demana unir-se, i el controlador el fixa: només truca al runner quan presenta el mateix certificat, de manera que un d'autosignat funciona sense CA. El runner registra l'empremta del certificat en arrencar (els 8 primers dígits hexadecimals del SHA-256 dels seus bytes DER, com a `abcd-ef12`), i el diàleg d'aprovació mostra la que ha rebut el controlador: comprova que coincideixen abans d'aprovar-lo. L'[instal·lador](../installation/installer.html#a-runner) configura els seus runners entrants d'aquesta manera, amb un certificat de la seva pròpia adreça.

---

## Base de dades (obsolet)

El runner de la 7.0 a la 7.2: el controlador crida la seva API per HTTP, i el runner reclama la tasca a la base de dades, hi escriu la sortida i manté al dia la seva pròpia fila de runner, amb [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER). [Mode base de dades](run.html#database-mode-deprecated) explica en què es diferencien els seus passos. Encara funciona a la 7.x, amb un avís a cada arrencada, i s'elimina a la 8.0.0. Per passar un runner d'aquests a un mode de socket, conserva la seva entrada a **Connexions > Runners** i el seu token:

1. Un runner del [config seed](../seed/): primer defineix-hi `rte_mode: outbound` o `rte_mode: inbound` al seed (entrant: amb l'adreça a la qual truca el controlador a l'`url` de la seva credencial). El runner no pot canviar ell mateix una entrada del seed
2. A el runner, defineix `RTE_MODE=outbound` amb `CONTROLLER_URL`, o `RTE_MODE=inbound` (amb `CONTROLLER_URL` i `RTE_URL` per fer la seva única crida de registre), i posa a [`RTE_NAME`](../customization/server.html#env_RTE_NAME) el nom que té el seu runner a **Connexions > Runners**. Conserva el seu `RTE_TOKEN`
3. Treu `DB_*` i `ENCRYPTION_SECRET` del seu entorn, i `RTE_REGISTER`, que només llegeix el mode base de dades, i després reinicia'l

Quan el runner actualitzat inicia sessió amb el nom i el token de la seva entrada, el controlador passa aquesta entrada al mode del runner a l'instant, sense aprovació, i registra *Runner '&lt;name&gt;' moved from database mode to outbound: its runner signed in with the runner's own token*. L'entrada ja no és una fila que el runner ha registrat, de manera que el worker no l'elimina mai quan el contenidor antic deixa de respondre. Un runner del config seed que encara és en mode database es rebutja, en canvi, amb *runner '&lt;name&gt;' is managed by the config seed in database mode: set rte_mode: outbound for it in the seed ..., then restart this runner*. No facis servir un token d'unió per a això: un token d'unió es rebutja per a un runner que ja està aprovat. Un runner entrant sense `CONTROLLER_URL` no fa cap crida, així que la seva entrada es queda en mode database: defineix `CONTROLLER_URL` i `RTE_URL` per fer el canvi. La pàgina de l'entrada mostra el seu mode però no el pot canviar. L'[instal·lador](../installation/installer.html#a-72-runner) actualitza un runner de la 7.2 d'aquesta manera.

---

## Què passa pel socket

En tots dos modes de socket, el controlador envia al runner cada tasca amb tot el que el runner llegia abans a la base de dades, i desa el que torna, la sortida, els esdeveniments, el registre de la tasca i el final, exactament una vegada. El controlador també envia les notificacions de final. **L'spool.** Cada lot de sortida, lot d'esdeveniments, registre, inici i final es numera i s'escriu al fitxer d'spool de la tasca ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) abans d'enviar-se, i es conserva fins que el controlador diu que l'ha desat. Després d'una reconnexió, al mateix node del controlador o a un altre, el runner torna a enviar el que no s'havia confirmat, i el controlador salta el que ja havia desat: no es perd res, i no es desa res dues vegades. Mantén l'spool en un volum, perquè un runner que es reinicia encara enviï el que no havia lliurat. El que un reinici fa a un playbook en execució depèn del runner: vegeu [Quan un runner s'atura o mor](several.html#when-a-runner-stops-or-dies).

**Capacitat.** El runner executa fins a [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbooks alhora, o el valor definit a la seva [pàgina de runner](../runners/runner-page.html#the-settings-tab), i indica al controlador cada 20 segons quants se n'executen. Una tasca per a un runner ple espera, tal com es descriu a [Diversos runners](several.html#several-jobs-on-one-runner).

**Els fitxers de la tasca.** [`RTE_FILES`](../customization/server.html#env_RTE_FILES), o l'ajust **Fitxers de tasques** de la seva pàgina de runner, indica d'on obté el runner els playbooks i els inventaris:

| `RTE_FILES` | D'on venen els fitxers |
|---|---|
| `transfer` (predeterminat) | El controlador envia la carpeta de playbooks i els inventaris amb la tasca, cadascun empaquetat i anomenat amb un hash del seu contingut. El runner els conserva empaquetats sota [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH), els darrers utilitzats fins a [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) (1024 MB per defecte), i només demana un hash que no té: una carpeta sense canvis no s'envia mai dues vegades. El runner no necessita cap disc compartit ni accés als repositoris |
| `local` | El runner s'executa des de les seves pròpies carpetes, com un runner en mode database: munta-hi els playbooks ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)), els inventaris ([`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH)) i els repositoris ([`REPO_PATH`](../customization/paths.html#env_REPO_PATH)) |

Amb `transfer`, cada tasca desempaqueta els seus fitxers en una carpeta privada pròpia, que s'elimina quan la tasca acaba: cap tasca no veu el que una altra ha escrit, i cap fitxer d'inventari o d'extravars no queda desempaquetat al disc del runner. Els runners poden compartir un mateix `RTE_CACHE_PATH`; cadascun conserva les seves tasques en una carpeta pròpia, i els altres eliminen la carpeta d'un runner que s'ha aturat (mort a mitja tasca, o recreat amb un altre nom d'amfitrió) al cap de 10 minuts. Des de la 7.14.0 s'envia una carpeta de qualsevol mida. Fins a la 7.13 una de més gran que `RTE_FILES_MAX_MB` (512 per defecte, la llegia el controlador) no s'enviava: la tasca fallava i deia que calia muntar la carpeta al runner. La carpeta ssh no s'envia mai. Un runner de Node conserva la seva pròpia clau privada i el seu `known_hosts` a `/home/node/.ssh`; una tasca del runner d'AnsibleForms rep la clau d'una [credencial SSH](../credentials/types.html#an-ssh-credentials-private-key), o d'una carpeta del runner amb [`RTE_JOB_MOUNTS`](runner/docker.html#host-folders-in-the-jobs).

**Esdeveniments registrats.** Des de la 7.3.0, un runner en qualsevol mode registra els esdeveniments estructurats d'un playbook al costat de la seva sortida de text: cada play, task i resultat de host, i el resum, escrits pel seu plugin de callback `af_events`. Un clic en un resultat de la sortida l'obre a partir d'aquests (vegeu [Seguir una tasca](../jobs/following.html#task-results)).

---

## Xarxa

Què cal obrir entre el controlador, el runner i els hosts gestionats, per mode:

| Mode | Des de | Cap a | Port |
|---|---|---|---|
| Sortint | El runner | El controlador, a `CONTROLLER_URL` | El port del controlador (`443` darrere de la majoria de proxies) |
| Entrant | Els nodes del controlador | El runner, a l'adreça de la seva credencial | El `PORT` del runner (`8000`) |
| Base de dades (obsolet) | El runner, i els nodes del controlador i el worker | La base de dades, i el runner | `3306`, i el `PORT` del runner |
| Tots els modes | El runner de Node, o els contenidors de tasca del runner d'AnsibleForms | Els hosts gestionats | ssh (`22`), WinRM, les seves API |

En un mode de socket el runner no es connecta mai a la base de dades. Només respon al socket i a les sondes: `/live` i `/ready`, i al runner de Node `/metrics`.
