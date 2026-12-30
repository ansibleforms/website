---
layout: default
title: "Configuració d'un runner"
parent: "Connectar un runner"
nav_order: 3
translated_from: 637e32d020f4fb10bb86eb864a669066e31d2ddb
---

# Configuració d'un runner
{: .no_toc }

Pestanyes, la configuració d'un runner d'AnsibleForms, i Prova la connexió
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Pestanyes

La pàgina d'un runner mostra els seus camps en pestanyes, més el que s'hi executa:

| Pestanya | Què conté |
|---|---|
| Detalls | El nom, la descripció, el **Tipus** i la **Versió**, i després els interruptors **És el predeterminat** i **Activat**. Per a un runner d'AnsibleForms també el seu **Mode**, l'`RTE_MODE` amb què s'executa (vegeu [Modes](../rte/modes.html)), i en un mode de socket la seva **Connexió** |
| Configuració | Només d'un runner d'AnsibleForms: la seva **Imatge per defecte**, la seva **Imatge** i els seus ajustos (vegeu [La pestanya Configuració](#the-settings-tab)) |
| Credencials | La **Credencial** amb què inicia sessió, una credencial de Connexions > Credencials del tipus del runner, que conté el seu token o accés i l'adreça del seu servidor. La d'un runner d'AnsibleForms conté el seu `RTE_TOKEN`, i la seva adreça tret que sigui sortint. **Projecte** per a Semaphore, Rundeck i Jenkins |
| Formularis | Els formularis que s'hi executen, i com: **El nomena** o **Com a runner per defecte**. Una fila obre el formulari |
| Tasques | Les 100 darreres tasques que s'hi han executat, amb el seu estat, inici, final i durada. Una fila obre la tasca |

Cada pestanya té la seva pròpia adreça, com ara `/settings/runners/<id>/rte` per a Configuració, de manera que un enllaç o una adreça d'interès l'obre. Un runner sense aquesta pestanya s'obre a Detalls.

**Nom** és el nom amb què el runner inicia sessió, el seu `RTE_NAME`. Després d'un canvi de nom aquí, defineix `RTE_NAME` amb el nom nou allà on s'executa el runner i reinicia'l, o un runner amb `CONTROLLER_URL` demanarà unir-se com a nou amb el nom antic. Canvia també el `runner:` dels formularis que l'anomenen. Des de la 7.14.0 les tasques que ha executat segueixen el nom nou; fins a la 7.13 conserven l'antic.

**Tipus** i **Mode** són només de lectura: un runner conserva el seu tipus, i el seu mode és aquell amb què es va unir. **Versió** és la versió d'un runner d'AnsibleForms, un guió fins que es connecta; per a un altre producte, la versió que va llegir l'última prova de connexió.

**Connexió** és una insígnia, **Connectat** o **No connectat**. En passar-hi el punter, **Connectat** mostra el node del controlador que té el seu socket, la versió del runner, i quantes de les seves tasques s'executen. **No connectat** vol dir que cap node del controlador no hi té un socket: comprova que el runner s'executa, la seva adreça o `CONTROLLER_URL`, i el seu token.

Els dos interruptors de la pestanya Detalls són camps com els altres, escrits amb **Desa**. **És el predeterminat** fa que el runner sigui el predeterminat del seu tipus; es desactiva fent que un altre runner sigui el predeterminat. **Activat** activa o desactiva el runner: desactivat, no hi va cap tasca, tampoc com a predeterminat del seu tipus (vegeu [Predeterminat i Activat](list.html#default-and-enabled)).

Un runner que ha demanat unir-se s'obre amb un requadre groc, **Aquest runner ha demanat unir-se**, amb la seva empremta i el que ha dit de si mateix, i **Aprova** i **Rebutja** (vegeu [Aprovar un runner](list.html#approving-a-runner)). Un runner del [config seed](../seed/) ho indica a la part superior de la seva pàgina, i és només de lectura. Sense el rol **admin**, la pàgina de tots els runners és només de lectura.

---

## La pestanya Configuració

La pestanya Configuració gestiona un runner d'AnsibleForms des del controlador, sense editar-ne l'entorn on s'executa.

**Configuració.** Un runner en mode sortint o entrant té quatre ajustos, cadascun buit per defecte:

| Ajust | El mateix que | Què fa |
|---|---|---|
| Màxim de tasques simultànies | [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Quants playbooks executa alhora, `10` per defecte i `10000` com a màxim; `0` no posa cap límit |
| Memòria cau de fitxers | [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Quant dels fitxers de tasca que li ha enviat el controlador conserva, en MB, `1024` per defecte i `1048576` com a màxim; `0` no en conserva cap |
| Temps d'espera en aturar | [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Quant de temps espera un [runner de Node](../rte/run.html) que s'atura els seus playbooks en execució, `25` segons per defecte i `86400` com a màxim. El runner d'AnsibleForms no el fa servir: els contenidors de les seves tasques continuen mentre es reinicia |
| Fitxers de tasques | [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | **Transferència**: el controlador envia els fitxers d'una tasca amb la tasca. **Local**: s'executa des de les seves pròpies carpetes muntades |

**Quin valor guanya.** Un valor a la pàgina guanya a la mateixa variable definida al runner. Un camp deixat buit fa servir la variable pròpia del runner, o si no el valor predeterminat. Sota cada camp la pàgina indica quin: **Substitueix RTE_MAX_JOBS definida al runner (3).**, o **Buit: el runner fa servir la seva RTE_MAX_JOBS, 3.**; el text indicatiu mostra el valor que representa un camp buit.

**Com arriben al runner.** Els ajustos es desen amb el runner a la base de dades del controlador. El controlador els envia pel socket del runner quan es connecta i cada vegada que es desen, i el runner els aplica a l'instant: una memòria cau més petita es retalla, un límit nou compta a partir de la tasca següent. El runner només els conserva a la memòria i no escriu cap fitxer: després d'un reinici els torna a rebre en connectar-se, abans de la seva primera tasca.

Un runner de Node en mode base de dades (obsolet) no té socket: llegeix aquests ajustos de les seves pròpies variables, i la pestanya ho indica.

**Imatge per defecte.** Des de la 7.9.0 un [runner](../rte/runner/) connectat, que executa cada tasca en un contenidor propi, té una **Imatge per defecte** en aquesta pestanya: la imatge en què s'executen les seves tasques quan el seu formulari no n'indica cap. Ofereix `rte-full`, `rte-core` i els entorns d'execució del Dissenyador amb una compilació correcta. Deixada a **La seva pròpia imatge (RTE_IMAGE)**, les tasques s'executen a l'`RTE_IMAGE` del runner. Un formulari n'indica una de pròpia amb `executionEnvironment` (vegeu [El seu entorn d'execució](../forms/ansible.html#its-execution-environment)). Un runner de Node executa cada tasca en la seva pròpia imatge, de manera que la seva pestanya no té aquest camp.

**Imatge.** La imatge triada quan es va afegir el runner a la interfície, per iniciar-ne el contenidor, amb un botó per copiar-la. És una nota: el que executa el runner es canvia allà on s'executa.

---

## Prova la connexió

Els botons de dalt a la dreta actuen sobre el runner tal com està desat. Al costat de **Desa** hi ha **Prova la connexió** i **Suprimeix**, i a la pestanya Credencials **Afegeix una credencial**, que crea una credencial del tipus del runner i la tria. Un token o una contrasenya no es tornen a mostrar mai un cop desats: canvia'ls a la credencial.

**Prova la connexió** comprova que el runner respon i que accepta el seu token o accés, i ho indica en un missatge: **La connexió amb el runner és correcta**, o per què ha fallat. Per a un runner d'AnsibleForms el missatge hi afegeix la seva versió i el node del controlador que té el seu socket, i per a un runner de Node la seva versió d'ansible-core. No executa cap tasca. Per a un runner d'AnsibleForms també comprova el contracte que parla el runner (vegeu [El contracte](../rte/images.html#the-contract)):

| Mode | Què llegeix la prova | Quan falla |
|---|---|---|
| Sortint o Entrant | Qui té el seu socket, tal com ho registra cada node del controlador, i el que ha dit el runner quan s'ha connectat. No crida res | Cap node del controlador no hi té un socket: *the runner '&lt;name&gt;' (outbound) is not connected: it has not dialed the controller: check its CONTROLLER_URL, its token and the network from the runner to the controller*, o per a un d'entrant, *no controller node could dial it at &lt;address&gt;: check its RTE_URL, its token and the network from the controller to the runner*. O el runner parla un altre contracte que no és el 3 |
| Base de dades (obsolet) | El `/rte/v1/health` del runner, cridat amb el seu token | El runner no respon a la seva adreça, rebutja el token, o parla un altre contracte que no és el 2 |

Des de la 7.14.0 la prova també falla per a un runner que està connectat però no pot fer servir el seu motor (Docker, Podman o Kubernetes), per exemple amb un `ENGINE_SOCKET_GID` equivocat, i en dona el motiu: *the runner '&lt;name&gt;' is connected but cannot use its engine, so no job can run: permission denied*. La pàgina **Estat** en diu llavors **cannot run jobs**. El runner mateix ha de ser de la 7.14.0 o posterior: un de més antic no ho diu, i la seva prova diu que és correcta.

La insígnia de **Connexió** de la pestanya Detalls mostra l'estat del socket sense cap prova: un runner que no pot fer servir el seu motor hi és **Connectat**.
