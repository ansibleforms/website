---
layout: default
title: "Com funciona"
nav_order: 2
translated_from: a6e5f98f580df3cff4f16e468d38a62cdee2af6a
---

# Com funciona
{: .no_toc }

Les parts d'una instal·lació, què passa en un llançament i on es desen les dades
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Arquitectura

El controlador és un servidor Node.js que serveix l'aplicació web i una API REST, amb una base de dades MySQL al darrere. Llegeix els formularis de fitxers YAML i no executa res per si mateix: lliura cada tasca a un [runner](runners.html). Un playbook va a un [runner d'AnsibleForms](rte/runner/), que executa `ansible-playbook` en un contenidor propi per a cada tasca, a partir de la imatge d'un [entorn d'execució](runtime-environments.html), i una plantilla o un job va a AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">Arquitectura d'AnsibleForms</title>
<desc id="afd-desc">El navegador i un client MCP opcional es comuniquen amb el controlador. El controlador desa les seves dades a MySQL i a la carpeta persistent, i es connecta a fonts de dades, magatzems de secrets, repositoris git, proveïdors d'inici de sessió, canals de notificació, servidors syslog, col·lectors de traces i un proveïdor de models opcional. Lliura cada tasca a un runner: un playbook a un d'un o diversos runners d'AnsibleForms, cadascun a través d'un WebSocket, que executen ansible-playbook en un contenidor per tasca i en retornen la sortida, el contenidor a partir de la imatge d'un entorn d'execució, i una plantilla o un job a AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins. Un builder d'AnsibleForms opcional, que rep les compilacions del controlador, compila les imatges dels entorns d'execució.</desc>
<style>
.afd-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afd-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afd-solid{fill:var(--body-background-color)}
.afd-back{stroke-opacity:.45}
.afd-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afd-opt{stroke-dasharray:5 4}
.afd-t{fill:currentColor;font-size:12px;font-weight:600}
.afd-s{fill:var(--af-muted);font-size:10.5px}
.afd-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afd-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afd-go{stroke:var(--link-color);stroke-opacity:.85;stroke-width:1.5;fill:none}
</style>
<defs>
<marker id="afd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afd-box" x="20" y="70" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="99" text-anchor="middle">Navegador</text>
<text class="afd-s" x="105" y="118" text-anchor="middle">formularis, tasques, xat</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">Client MCP</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">opcional</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">Controlador</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Aplicació web i API REST</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">Formularis, expressions</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">Workflows, programacions</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">Servidor MCP (opcional)</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">Fonts de dades</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">bases de dades, API, fitxers</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">Magatzems de secrets</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Repositoris git</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">formularis, playbooks, config</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">Inici de sessió</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">Notificacions</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">correu, Slack, Teams, etc.</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Syslog i col·lectors</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">registre, auditoria, traces</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">Proveïdor de models</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">opcional, assistent de xat</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">Carpeta persistent</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">formularis, playbooks, rols</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="445" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="463" text-anchor="middle">tasques, ajustos, auditoria</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">Runners</text>
<rect class="afd-inner afd-back afd-opt" x="398" y="416" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="392" y="422" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="386" y="428" width="158" height="60" rx="8"/>
<text class="afd-t" x="465" y="453" text-anchor="middle" style="font-size:11.5px">Runner d'AnsibleForms</text>
<text class="afd-s" x="465" y="471" text-anchor="middle">un o diversos</text>
<rect class="afd-inner afd-opt" x="568" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="437" text-anchor="middle">AWX</text>
<rect class="afd-inner afd-opt" x="656" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="437" text-anchor="middle">AAP</text>
<rect class="afd-inner afd-opt" x="568" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="471" text-anchor="middle">Ascender</text>
<rect class="afd-inner afd-opt" x="656" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="471" text-anchor="middle">Semaphore</text>
<rect class="afd-inner afd-opt" x="568" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="505" text-anchor="middle">Rundeck</text>
<rect class="afd-inner afd-opt" x="656" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="505" text-anchor="middle">Jenkins</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="553" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="559" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-opt" x="395" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="470" y="590" text-anchor="middle">Contenidor de tasca</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">d'una imatge EE</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">un contenidor per tasca</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">tasques, sortida</text>
<text class="afd-s" x="448" y="364">playbooks per un WebSocket</text>
<rect class="afd-box afd-opt" x="210" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="590" text-anchor="middle">Builder d'AnsibleForms</text>
<text class="afd-s" x="285" y="608" text-anchor="middle">opcional, compila imatges EE</text>
<polyline class="afd-line afd-opt" points="370,332 370,530 285,530 285,563" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="360" y1="595" x2="393" y2="595" marker-end="url(#afd-arrow)"/>
</svg>
</div>

Cada component del diagrama té el seu propi paper:

| Component | Paper |
|---|---|
| **Navegador** | L'aplicació web Vue: els formularis, el [Dissenyador](gui/designer-and-git.html), l'historial de tasques i la configuració |
| **Controlador** | Avalua els formularis, registra les tasques, executa els workflows i les programacions, lliura cada tasca al seu runner i en fa el seguiment, i serveix l'[API REST](api/) |
| **Runners** | On s'executen les tasques, afegits a **Connexions > Runners**: un formulari n'anomena un amb `runner: <name>`, o fa servir el runner predeterminat del seu tipus (consulta [runners](runners.html)) |
| **Runner d'AnsibleForms** | Un o diversos [runners d'AnsibleForms](rte/runner/): cadascun executa els [formularis d'Ansible](forms/ansible.html) en un contenidor per tasca, a partir de la imatge d'un [entorn d'execució](runtime-environments.html) amb les seves biblioteques de python i les seves col·leccions, i envia la sortida i l'estat final al controlador a través d'un WebSocket, sense credencials de la base de dades (consulta [Com s'executa una tasca](run/)) |
| **Builder d'AnsibleForms** | Opcional: un o diversos [builders](rte/builder.html), cadascun dels quals compila els [entorns d'execució](runtime-environments.html) definits al Dissenyador i en puja les imatges a un [registre](registries.html), d'on les baixen els runners |
| **AWX** | Opcional, un runner: un [formulari d'AWX](forms/awx.html) hi llança una plantilla de job o de workflow, i el controlador en segueix la sortida |
| **AAP** | Opcional, un runner: el mateix que AWX, per a Red Hat Ansible Automation Platform |
| **Ascender** | Opcional, un runner: el mateix que AWX, per a Ascender |
| **Semaphore** | Opcional, un runner: un [formulari de Semaphore](forms/semaphore.html) hi llança una plantilla, i el controlador en segueix la sortida |
| **Rundeck** | Opcional, un runner: un [formulari de Rundeck](forms/rundeck.html) hi llança un job, i el controlador en segueix la sortida |
| **Jenkins** | Opcional, un runner: un [formulari de Jenkins](forms/jenkins.html) hi fa el build d'un job, i el controlador en segueix la sortida |
| **MySQL / MariaDB** | Conté les tasques i la seva sortida, el registre d'auditoria, i els usuaris, les credencials i els ajustos amb què funciona el controlador; només el controlador hi llegeix i hi escriu |
| **Carpeta persistent** | Conté els fitxers que no són a cap repositori, com ara els formularis, els playbooks i els rols, juntament amb els clons dels repositoris, els registres i les còpies de seguretat |
| **Fonts de dades** | Emplenen els camps: [consultes a bases de dades](formfields/enum.html), [API REST](expressions/rest-apis.html), fitxers i [altres funcions](expressions/remote.html) |
| **Magatzems de secrets** | Proporcionen l'usuari i la contrasenya d'una credencial en el moment d'usar-la, consulta [Magatzems de secrets](secret-stores/) |
| **Repositoris git** | Desen els formularis, els playbooks i els workflows, i des de la 7.8.0 també els usuaris, les credencials, els runners i la configuració, com a fitxers YAML sota control de versions (consulta [Configuració a git](repositories/config-as-code.html)) |
| **Proveïdors d'inici de sessió** | Inicien la sessió dels usuaris: [LDAP, Entra ID i OIDC](authentication/), a més dels usuaris locals |
| **Canals de notificació** | Porten les [notificacions](notifications/jobs.html) i les sol·licituds d'aprovació: [correu, Slack, Microsoft Teams, Telegram o un webhook](notification-channels.html) |
| **Servidors syslog** | Reben el registre i la traça d'auditoria a mesura que s'escriuen, consulta [Syslog](production/logs.html#syslog) |
| **Col·lectors de traces** | Opcionals, des de la 7.13.0: reben una traça d'OpenTelemetry de cada tasca, consulta [Traces](production/tracing.html) |
| **Client MCP, xat** | Opcionals, tots dos desactivats per defecte: el [servidor MCP](mcp/) i l'[assistent de xat](chat/), que necessita un proveïdor de models |

Per defecte, un contenidor executa el controlador, amb l'aplicació web i la feina en segon pla, al costat d'un runner d'AnsibleForms. Per a diversos nodes d'aplicació darrere d'un balancejador de càrrega i un worker que executa la feina en segon pla, consulta [Escalat](production/scaling.html), i per a més runners [Diversos runners](rte/several.html).

### Construït amb

Cada part es basa en aquests components:

| Part | Tecnologia |
|---|---|
| **Controlador** | Node.js i Express |
| **Base de dades** | MySQL o MariaDB |
| **Interfície web** | Vue 3, amb Bootstrap 5 i Font Awesome |
| **Runner d'AnsibleForms** | Go, que executa cada tasca amb Docker, Podman o Kubernetes |
| **Builder d'AnsibleForms** | Go, que compila les imatges amb BuildKit |

---

## Què passa quan llances un formulari

Un llançament passa pels mateixos passos tant si ve del navegador com de l'[API REST](api/jobs.html):

1. **Càrrega** : el controlador llegeix els formularis dels seus fitxers, envia només els que permeten els [rols](repositories/roles.html) de l'usuari, i avalua les expressions del servidor
2. **Enviament** : el navegador converteix els valors dels camps en extravars i els envia amb `POST /api/v2/job`
3. **Comprovació** : el controlador torna a carregar el formulari per als rols de l'usuari i, amb la [validació del llançament](launch-validation/) activada, comprova els valors
4. **Registre** : la tasca es desa amb l'estat `running`, i el que AnsibleForms diu al playbook sobre la tasca (el seu id, el formulari, l'usuari, la versió) s'afegeix a les extravars com a `__ansibleforms__`
5. **Aprovació** : un formulari amb un punt d'[`approval`](forms/approval.html) espera fins que un aprovador accepta la tasca
6. **Credencials** : per a un playbook, el controlador (mai el runner) llegeix les credencials del formulari de la base de dades o d'un [magatzem de secrets](secret-stores/)
7. **Execució** : la tasca va al seu runner, el que el formulari anomena amb `runner:` o el predeterminat del seu tipus. Per a un playbook, el controlador envia la tasca al seu runner d'AnsibleForms pel WebSocket del runner, amb les credencials segellades per a ell, i el runner executa `ansible-playbook` en un contenidor nou (consulta [Com s'executa una tasca](run/)), i AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins executa una plantilla o un job. Un [workflow](workflows/) executa els seus nodes, cadascun com una tasca pròpia al seu propi runner
8. **Seguiment** : el controlador desa la sortida a la base de dades a mesura que arriba, enviada pel runner a través del seu socket en el cas d'un playbook, o llegida dels altres runners. Des de la 7.12.0, amb [`AWX_WEBSOCKET`](customization/features.html#env_AWX_WEBSOCKET) activat (està desactivat per defecte), AWX, AAP i Ascender envien cada canvi pel seu websocket, en lloc que se'ls consulti periòdicament. La pàgina del formulari torna a llegir la tasca cada dos segons, i la pàgina Tasques la segueix en directe a mesura que el controlador anuncia cada canvi
9. **Final** : la tasca rep el seu estat final, i les seves [`notifications`](notifications/jobs.html) s'envien per correu i als seus [canals de notificació](notification-channels.html) quan el formulari les demana

---

## On es desen les coses

Algunes coses només es desen en fitxers, i d'altres només a la base de dades MySQL. Els usuaris, les connexions, les programacions i la major part de la configuració són a la base de dades, i també es poden desar a git:

| Què | En fitxers | A la base de dades MySQL |
|---|---|---|
| Formularis, playbooks, workflows, inventaris, fitxers de variables, rols, categories i constants | Sempre: en un [repositori git](repositories/), o a la carpeta persistent | No |
| [Entorns d'execució](rte/designer.html) definits al Dissenyador | Sempre: en un repositori git | No |
| Usuaris, grups, credencials, magatzems de secrets, bases de dades, runners, programacions, canals de notificació, inicis de sessió i aparença | Quan un repositori git [es fa servir per a ells](repositories/config-as-code.html), des de la 7.8.0 | Sempre: la còpia amb què funciona el controlador |
| La configuració **General**, **Tasques**, **Seguretat** i **MCP**, la clau SSH i els amfitrions coneguts | Sempre: al `.env` i a la carpeta SSH del servidor, i en un repositori git que es faci servir per a ells | Només l'**URL arrel pública** |
| Tasques, sortida, aprovacions, tasques desades, tokens d'API i el registre d'auditoria | No | Sempre |

### A git
{: .no_toc }

Un repositori desa cada mena d'objecte en fitxers YAML, llegits i escrits en tots dos sentits: un pull porta els canvis dels fitxers a la base de dades, i quan deses a l'aplicació els canvis es tornen a escriure al fitxer, on esperen fins que **Push** l'envia a git. Llavors és el fitxer qui decideix què és l'objecte, i la base de dades conté la còpia que s'executa, amb el que mai no va a git. Una programació, per exemple, té el seu formulari i el seu horari al fitxer, i la seva darrera execució i el seu estat només a la base de dades. Sense un repositori que es faci servir per a ells, aquests objectes són només a la base de dades.

Git no conté mai cap secret: un fitxer anomena una variable, com ara `${LDAP_BIND_PASSWORD}`, i el servidor en desa el valor ell mateix, xifrat a la base de dades (consulta [Secrets des de l'entorn](secrets-from-the-environment.html)). El [config seed](seed/) és l'altra manera de declarar aquests objectes en un fitxer, que s'aplica a cada arrencada.

### A la base de dades
{: .no_toc }

És la base de dades MySQL `AnsibleForms`, creada a la primera arrencada tret que `ALLOW_SCHEMA_CREATION` sigui `0`. L'última columna diu què pot contenir també un repositori git:

| Què | Contingut | També a git |
|---|---|---|
| **Tasques** | Cada [tasca](jobs/), amb el seu estat, les extravars i la sortida | No |
| **Aprovacions** | Qui ha [aprovat o rebutjat](forms/approval.html) una tasca, i les [delegacions](profile/approvals/delegating.html) | Sí, les delegacions |
| **Tasques desades** | Els valors de formulari que els usuaris han [desat](jobs/stored-jobs.html) per tornar-los a carregar | No |
| **Programacions** | Les [programacions](jobs/schedules.html), amb la seva darrera execució i el seu estat | Sí, sense la darrera execució ni l'estat |
| **Usuaris i grups** | Els [usuaris i grups](users-and-groups.html) locals, amb les contrasenyes en forma de hash, i els usuaris LDAP i SSO tal com es van veure per última vegada | Sí, sense les contrasenyes; d'un usuari LDAP o SSO, només la descripció i si té l'inici de sessió bloquejat |
| **Credencials** | Les [credencials](credentials.html), amb els secrets xifrats amb [`ENCRYPTION_SECRET`](customization/security.html#env_ENCRYPTION_SECRET) | Sí, sense els secrets |
| **Connexions** | Els runners, els magatzems de secrets, les bases de dades, els registres d'imatges, els repositoris, els canals de notificació, els servidors syslog i els col·lectors de traces | Sí, sense els secrets |
| **Inicis de sessió** | La configuració de [LDAP i SSO](authentication/) | Sí, sense els secrets |
| **Aparença** | La configuració d'[aparença](appearance.html), les etiquetes i els anuncis | Sí |
| **Avís legal** | Les versions de l'[avís legal](disclaimer.html), i qui les ha acceptat | Sí, les versions |
| **Tokens d'API** | Quins [tokens d'API](profile/api-token.html) han creat els usuaris, no els tokens mateixos, i les sessions acabades abans d'hora | No |
| **Registre d'auditoria** | Qui ha canviat què, i quan (consulta [Registre d'auditoria](observability/audit-log.html)) | No |

### A la carpeta persistent
{: .no_toc }

Conté el que no conté cap repositori, i el que el servidor escriu per a ell mateix. És `/app/dist/persistent` a la imatge i `server/persistent` des del codi font; cada camí té la seva pròpia [variable](customization/paths.html):

| Ruta predeterminada | Variable | Contingut |
|---|---|---|
| `roles/` | [`ROLES_PATH`](customization/paths.html#env_ROLES_PATH) | Els rols que cap repositori no conté (vegeu [Rols](repositories/roles.html)) |
| `categories/` | [`CATEGORIES_PATH`](customization/paths.html#env_CATEGORIES_PATH) | Les categories que cap repositori no conté (vegeu [Categories](repositories/categories.html)) |
| `constants/` | [`CONSTANTS_PATH`](customization/paths.html#env_CONSTANTS_PATH) | Les constants que cap repositori no conté (vegeu [Constants](repositories/constants.html)) |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | Els fitxers de formularis, `.yaml` o `.yml`, en subcarpetes si vols |
| `vars/` | [`VARS_FILES_PATH`](customization/paths.html#env_VARS_FILES_PATH) | Els fitxers de variables que carreguen els formularis |
| `workflows/` | [`WORKFLOWS_PATH`](customization/paths.html#env_WORKFLOWS_PATH) | Els fitxers de [workflow](workflows/) |
| `inventories/` | [`INVENTORY_PATH`](customization/paths.html#env_INVENTORY_PATH) | Els inventaris |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | Els playbooks dels formularis `ansible`, i el seu directori de treball |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | Els clons dels repositoris git, amb els fitxers que contenen |
| `forms_staging/` | [`FORMS_STAGING_PATH`](customization/paths.html#env_FORMS_STAGING_PATH) | Els formularis desats al Dissenyador i dels quals encara no s'ha fet push al seu repositori |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | Les còpies que fa el Dissenyador abans de desar |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | Les còpies de seguretat de la base de dades |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | Els fitxers pujats mitjançant camps `file` |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | Un registre i un registre d'errors cada dia, `ansibleforms.<date>.log` i `ansibleforms.errors.<date>.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | El certificat i la clau, quan `HTTPS` és `1` |
| `.env` | | Les variables d'entorn desades des de les pàgines de configuració (tret que `ALLOW_ENV_EDIT` sigui `0`) |

La clau SSH generada és a [`HOME_PATH`](customization/paths.html#env_HOME_PATH), fora de la carpeta persistent per defecte. Per fer una còpia de seguretat de tot això, consulta [Còpies de seguretat](production/backups.html).
