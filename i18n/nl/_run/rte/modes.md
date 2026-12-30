---
layout: default
title: "Modi"
parent: "AnsibleForms-runner"
nav_order: 1
translated_from: ccd7d5597dd80a1a87b5c558e0317acd324378e4
---

# Hoe een runner met de controller praat
{: .no_toc }

Uitgaand, inkomend of database: wie met wie verbinding maakt, en wat erover gaat
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: sinds 7.3.0 praat een runner met de controller over één WebSocket en bevat hij geen databasereferenties. Kies de modus die past bij het netwerk ertussen: wie een verbinding mag openen naar wie, en via welke proxy's en firewalls die loopt.

---

## De drie modi

[`RTE_MODE`](../customization/server.html#env_RTE_MODE) op de runner zegt hoe hij de controller bereikt; zijn item onder **Verbindingen > Runners** toont dezelfde **Modus**:

| Modus | Wie de verbinding opent | Wat de runner bevat | Voor |
|---|---|---|---|
| `outbound` | De runner maakt verbinding met de controller op [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) en houdt één WebSocket open | Zijn `RTE_TOKEN`, geen databasereferenties | Een DMZ, NAT, of een zone die geen inkomende verbindingen toestaat: van buitenaf bereikt niets de runner |
| `inbound` | De controller maakt verbinding met de runner op het adres van zijn referentie en houdt één WebSocket open | Zijn `RTE_TOKEN`, geen databasereferenties | Een netwerk waarin de centrale kant elke verbinding opent, een compose-project, een pod |
| `database` (verouderd) | De controller roept de API van de runner via HTTP aan, en de runner leest en schrijft zelf de database van de controller | De referenties van de database (`DB_*`) en `ENCRYPTION_SECRET` | Het gedrag van 7.0 tot en met 7.2, verwijderd in 8.0.0 |

Zonder `RTE_MODE` is de [AnsibleForms-runner](runner/) uitgaand; hij heeft geen databasemodus en weigert daarmee te starten. De [Node-runner](run.html) draait dan in databasemodus, heel 7.x lang, en logt bij zijn start een waarschuwing `[DEPRECATED] This runner runs in database mode`. Een runner die vóór 7.3.0 is toegevoegd, heeft de modus **Database (verouderd)** tot je hem [overzet](#database-deprecated).

---

## Uitgaand

De runner opent de verbinding, dus het werkt vanuit een netwerk dat helemaal geen inkomende verbinding accepteert:

* **De socket** : de runner maakt verbinding met `CONTROLLER_URL`, met `/api/v2/rte/socket` erachter, via `wss://` (`ws://` voor een `http://`-adres), met zijn `RTE_TOKEN` en de naam van zijn runner, [`RTE_NAME`](../customization/server.html#env_RTE_NAME). Hij maakt opnieuw verbinding als de socket wegvalt
* **De eerste keer** : hij vraagt om aan te sluiten, en wacht op de goedkeuring van een admin onder **Verbindingen > Runners**, verbonden maar zonder jobs (zie [Vragen om aan te sluiten](../runners/list.html#asking-to-join)). Een jointoken, [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN), keurt hem meteen goed. Vanaf dan meldt hij zich aan met zijn eigen token
* **Het netwerk** : alleen van de zone van de runner naar de controller, op de poort van de controller, via een proxy als `HTTPS_PROXY` dat zegt. Een reverse proxy voor de controller moet de WebSocket op dat pad doorlaten (zie [runner-WebSockets](../production/reverse-proxy.html#runner-websockets))
* **Het certificaat** : het certificaat van de controller wordt gecontroleerd. Noem een private CA met `NODE_EXTRA_CA_CERTS`, of schakel, alleen binnen één vertrouwd netwerk, de controle uit met [`CONTROLLER_TLS_VERIFY=0`](../customization/server.html#env_CONTROLLER_TLS_VERIFY)
* **De runner** : die heeft geen adres nodig, dus zijn AnsibleForms-referentie bevat alleen het token
* **Gereed** : `/ready` antwoordt `503` totdat de socket naar de controller open is, en bij de [AnsibleForms-runner](runner/) vanaf 7.14.0 ook zolang die zijn engine niet kan gebruiken

Met meerdere controller-nodes achter een load balancer houdt de node die de runner bereikt zijn socket vast. Elke node mag een job starten: de node die de socket vasthoudt, stuurt hem naar de runner, binnen twee seconden als de job op een andere node is gestart.

---

## Inkomend

De runner luistert op zijn `PORT`, en de controller maakt verbinding met hem op het adres van zijn referentie, met `/rte/v1/socket` erachter en het token van de runner. Met meerdere controller-nodes houdt er steeds één de socket van elke inkomende runner vast; als die node stopt, neemt een andere het over en maakt opnieuw verbinding. De controller heeft het item van de runner onder **Verbindingen > Runners** nodig voordat hij verbinding met hem kan maken: type AnsibleForms, modus **Inkomend**, en een AnsibleForms-referentie met het adres van de runner en zijn `RTE_TOKEN`. Dat komt er op een van twee manieren:

| Hoe | Wat in te stellen |
|---|---|
| De runner vraagt om aan te sluiten | `CONTROLLER_URL` en [`RTE_URL`](../customization/server.html#env_RTE_URL) (het adres waarmee de controller verbinding maakt). De runner doet één aanroep, `POST /api/v2/rte/register`, en wacht op de goedkeuring van een admin: de controller maakt verbinding met hem zodra hij is goedgekeurd (zie [Vragen om aan te sluiten](../runners/list.html#asking-to-join)). Met `RTE_JOIN_TOKEN` is hij meteen goedgekeurd. Een inkomende runner met `CONTROLLER_URL` maar zonder `RTE_URL` weigert te starten |
| Je voegt de runner toe | Geen `CONTROLLER_URL`: voeg de runner toe onder **Verbindingen > Runners**, of in de [config seed](../seed/), zoals in [De Node-runner](run.html#start-it) |

Het Docker Compose-project, de Helm-chart en de controller van het installatieprogramma draaien hun eigen runner op deze manier, inkomend, gedeclareerd door de seed.

**Via HTTPS.** Met [`HTTPS=1`](../customization/server.html#env_HTTPS) bedient de runner zijn socket via TLS, met de sleutel en het certificaat van [`HTTPS_KEY`](../customization/server.html#env_HTTPS_KEY) en [`HTTPS_CERT`](../customization/server.html#env_HTTPS_CERT) (standaard `key.pem` en `cert.pem` in zijn map `certificates`). Een runner met een `RTE_URL` die met `https://` begint, stuurt dat certificaat mee wanneer hij vraagt om aan te sluiten, en de controller pint het: hij maakt alleen verbinding met de runner als die hetzelfde certificaat presenteert, zodat een zelfondertekend certificaat werkt zonder CA. De runner logt bij het starten de vingerafdruk van het certificaat (de eerste 8 hexadecimale cijfers van de SHA-256 van de DER-bytes, als `abcd-ef12`), en het goedkeuringsdialoogvenster toont de vingerafdruk die de controller ontving: controleer dat ze overeenkomen voordat je hem goedkeurt. Het [installatieprogramma](../installation/installer.html#a-runner) zet zijn inkomende runners zo op, met een certificaat van hun eigen adres.

---

## Database (verouderd)

De runner van 7.0 tot en met 7.2: de controller roept zijn API via HTTP aan, en de runner claimt de job in de database, schrijft daar de uitvoer en houdt zijn eigen runnerrij bij, met [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER). [Databasemodus](run.html#database-mode-deprecated) zegt hoe zijn stappen verschillen. Hij werkt nog in 7.x, met een waarschuwing bij elke start, en wordt in 8.0.0 verwijderd. Om zo'n runner naar een socketmodus te verplaatsen, behoud je zijn item onder **Verbindingen > Runners** en zijn token:

1. Een runner van de [config seed](../seed/): stel daarvoor eerst `rte_mode: outbound` of `rte_mode: inbound` in de seed in (inkomend: met het adres waarmee de controller verbinding maakt in de `url` van zijn referentie). De runner kan een item uit de seed niet zelf wijzigen
2. Stel op de runner `RTE_MODE=outbound` in met `CONTROLLER_URL`, of `RTE_MODE=inbound` (met `CONTROLLER_URL` en `RTE_URL` om zijn ene registratieaanroep te doen), en stel [`RTE_NAME`](../customization/server.html#env_RTE_NAME) in op de naam die zijn runner heeft onder **Verbindingen > Runners**. Behoud zijn `RTE_TOKEN`
3. Verwijder `DB_*` en `ENCRYPTION_SECRET` uit zijn omgeving, en `RTE_REGISTER`, dat alleen de databasemodus leest, en herstart hem daarna

Wanneer de bijgewerkte runner zich aanmeldt met de naam en het token van zijn item, verplaatst de controller dat item meteen naar de modus van de runner, zonder goedkeuring, en logt *Runner '&lt;name&gt;' moved from database mode to outbound: its runner signed in with the runner's own token*. Het item is dan geen rij meer die de runner heeft geregistreerd, dus de worker verwijdert het nooit als de oude container niet meer antwoordt. Een runner van de config seed die nog in databasemodus staat, wordt in plaats daarvan geweigerd, met *runner '&lt;name&gt;' is managed by the config seed in database mode: set rte_mode: outbound for it in the seed ..., then restart this runner*. Gebruik hiervoor geen jointoken: een jointoken wordt geweigerd voor een runner die al is goedgekeurd. Een inkomende runner zonder `CONTROLLER_URL` doet geen aanroep, dus zijn item blijft in databasemodus: stel `CONTROLLER_URL` en `RTE_URL` in voor de overgang. De pagina van het item toont zijn modus, maar kan hem niet wijzigen. Het [installatieprogramma](../installation/installer.html#a-72-runner) werkt een runner van 7.2 op deze manier bij.

---

## Wat er over de socket gaat

In beide socketmodi stuurt de controller de runner elke job met alles wat de runner vroeger in de database las, en slaat wat terugkomt, de uitvoer, de events, het joblog en het einde, precies één keer op. De controller verstuurt ook de eindmeldingen. **De spool.** Elke uitvoerbundel, eventbundel, log, start en einde wordt genummerd en naar het spoolbestand van de job geschreven ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) voordat het wordt verstuurd, en bewaard tot de controller zegt dat hij het heeft opgeslagen. Na een nieuwe verbinding, met dezelfde controller-node of een andere, stuurt de runner opnieuw wat niet was bevestigd, en de controller slaat over wat hij al had opgeslagen: er gaat niets verloren, en niets wordt twee keer opgeslagen. Houd de spool op een volume, zodat een runner die herstart nog verstuurt wat hij nog niet had afgeleverd. Wat een herstart met een draaiend playbook doet, hangt af van de runner: zie [Als een runner stopt of uitvalt](several.html#when-a-runner-stops-or-dies).

**Capaciteit.** De runner draait tot [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbooks tegelijk, of de waarde die op zijn [runnerpagina](../runners/runner-page.html#the-settings-tab) is ingesteld, en vertelt de controller elke 20 seconden hoeveel er draaien. Een job voor een volle runner wacht, zoals beschreven in [Meerdere runners](several.html#several-jobs-on-one-runner).

**De bestanden van de job.** [`RTE_FILES`](../customization/server.html#env_RTE_FILES), of de instelling **Jobbestanden** van zijn runnerpagina, zegt waar de runner de playbooks en de inventarissen vandaan haalt:

| `RTE_FILES` | Waar de bestanden vandaan komen |
|---|---|
| `transfer` (standaard) | De controller stuurt de playbookmap en de inventarissen met de job mee, elk ingepakt en genoemd naar een hash van de inhoud. De runner bewaart ze ingepakt onder [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH), de laatst gebruikte tot [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) (standaard 1024 MB), en vraagt alleen om een hash die hij niet heeft: een ongewijzigde map wordt nooit twee keer verstuurd. De runner heeft geen gedeelde schijf en geen toegang tot de repositories nodig |
| `local` | De runner draait vanuit zijn eigen mappen, zoals een runner in databasemodus: koppel de playbooks ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)), de inventarissen ([`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH)) en de repositories ([`REPO_PATH`](../customization/paths.html#env_REPO_PATH)) erop |

Met `transfer` pakt elke job zijn bestanden uit in een eigen privémap, die wordt verwijderd als de job eindigt: geen job ziet wat een andere schreef, en geen inventaris- of extravars-bestand blijft uitgepakt op de schijf van de runner staan. Runners mogen één `RTE_CACHE_PATH` delen; elk houdt zijn jobs in een eigen map, en de map van een runner die is gestopt (midden in een job beëindigd, of opnieuw aangemaakt met een andere hostnaam) wordt door de andere na 10 minuten verwijderd. Vanaf 7.14.0 wordt een map van elke grootte verstuurd. Tot en met 7.13 gebeurde dat niet met een map groter dan `RTE_FILES_MAX_MB` (standaard 512, gelezen door de controller): de job mislukte en zei dat je de map in plaats daarvan op de runner moest koppelen. De ssh-map wordt nooit verstuurd. Een Node-runner houdt zijn eigen privésleutel en `known_hosts` in `/home/node/.ssh`; een job van de AnsibleForms-runner krijgt zijn sleutel uit een [SSH-referentie](../credentials/types.html#an-ssh-credentials-private-key), of uit een map van de runner met [`RTE_JOB_MOUNTS`](runner/docker.html#host-folders-in-the-jobs).

**Vastgelegde events.** Sinds 7.3.0 legt een runner in elke modus de gestructureerde events van een playbook vast naast de tekstuitvoer: elke play, taak en hostresultaat, en de recap, geschreven door zijn callback-plugin `af_events`. Een klik op een resultaat in de uitvoer opent het daaruit (zie [Een job volgen](../jobs/following.html#task-results)).

---

## Netwerk

Wat je per modus moet openzetten tussen de controller, de runner en de beheerde hosts:

| Modus | Van | Naar | Poort |
|---|---|---|---|
| Uitgaand | De runner | De controller, op `CONTROLLER_URL` | De poort van de controller (`443` achter de meeste proxy's) |
| Inkomend | De controller-nodes | De runner, op het adres van zijn referentie | De `PORT` van de runner (`8000`) |
| Database (verouderd) | De runner, en de controller-nodes en de worker | De database, en de runner | `3306`, en de `PORT` van de runner |
| Elke modus | De Node-runner, of de jobcontainers van de AnsibleForms-runner | De beheerde hosts | ssh (`22`), WinRM, hun API's |

In een socketmodus maakt de runner nooit verbinding met de database. Hij beantwoordt alleen de socket en de probes: `/live` en `/ready`, en op de Node-runner ook `/metrics`.
