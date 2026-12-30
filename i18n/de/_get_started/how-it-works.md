---
layout: default
title: "Wie es funktioniert"
nav_order: 2
translated_from: a6e5f98f580df3cff4f16e468d38a62cdee2af6a
---

# Wie es funktioniert
{: .no_toc }

Die Teile einer Installation, was bei einem Start passiert und wo Daten aufbewahrt werden
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Architektur

Der Controller ist ein Node.js-Server, der die Webanwendung und eine REST-API bereitstellt, gestützt auf eine MySQL-Datenbank. Er liest Formulare aus YAML-Dateien und führt selbst nichts aus: Er übergibt jeden Job an einen [Runner](runners.html). Ein Playbook geht an einen [AnsibleForms-Runner](rte/runner/), der `ansible-playbook` für jeden Job in einem eigenen Container ausführt, aus dem Image einer [Ausführungsumgebung](runtime-environments.html), und eine Vorlage oder ein Job geht an AWX, AAP, Ascender, Semaphore, Rundeck oder Jenkins:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">Architektur von AnsibleForms</title>
<desc id="afd-desc">Der Browser und ein optionaler MCP-Client sprechen mit dem Controller. Der Controller speichert seine Daten in MySQL und im persistenten Ordner und verbindet sich mit Datenquellen, Secret Stores, Git-Repositories, Anmeldeanbietern, Benachrichtigungskanälen, Syslog-Servern, Trace-Collectors und einem optionalen Modellanbieter. Er übergibt jeden Job an einen Runner: ein Playbook an einen von einem oder mehreren AnsibleForms-Runnern, jeweils über einen WebSocket, die ansible-playbook in einem Container pro Job ausführen und die Ausgabe zurücksenden, den Container aus dem Image einer Ausführungsumgebung, und eine Vorlage oder einen Job an AWX, AAP, Ascender, Semaphore, Rundeck oder Jenkins. Ein optionaler AnsibleForms-Builder, der seine Builds vom Controller erhält, baut die Images der Ausführungsumgebungen.</desc>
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
<text class="afd-t" x="105" y="99" text-anchor="middle">Browser</text>
<text class="afd-s" x="105" y="118" text-anchor="middle">Formulare, Designer, Jobs, Chat</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">MCP-Client</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">optional</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">Controller</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Web-App und REST-API</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">Formulare, Ausdrücke</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">Workflows, Zeitpläne</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">MCP-Server (optional)</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">Datenquellen</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">Datenbanken, APIs, Dateien</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">Secret Stores</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Git-Repositories</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">Formulare, Playbooks, Config</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">Anmeldeanbieter</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">Benachrichtigungen</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">Mail, Slack, Teams, Webhooks</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Syslog, Trace-Collectors</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">Protokoll, Audit-Trail, Traces</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">Modellanbieter</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">optional, Chat-Assistent</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">Persistenter Ordner</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">Formulare, Playbooks, Rollen</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="445" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="463" text-anchor="middle">Jobs, Einstellungen, Audit</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">Runner</text>
<rect class="afd-inner afd-back afd-opt" x="398" y="416" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="392" y="422" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="386" y="428" width="158" height="60" rx="8"/>
<text class="afd-t" x="465" y="453" text-anchor="middle">AnsibleForms-Runner</text>
<text class="afd-s" x="465" y="471" text-anchor="middle">einer oder mehrere</text>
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
<text class="afd-t" x="470" y="590" text-anchor="middle">Job-Container</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">aus einem EE-Image</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">ein Container pro Job</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">Jobs, Ausgabe</text>
<text class="afd-s" x="448" y="364">Playbooks über einen WebSocket</text>
<rect class="afd-box afd-opt" x="210" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="590" text-anchor="middle">AnsibleForms-Builder</text>
<text class="afd-s" x="285" y="608" text-anchor="middle">optional, baut EE-Images</text>
<polyline class="afd-line afd-opt" points="370,332 370,530 285,530 285,563" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="360" y1="595" x2="393" y2="595" marker-end="url(#afd-arrow)"/>
</svg>
</div>

Die Komponenten im Diagramm haben jeweils eine eigene Rolle:

| Komponente | Rolle |
|---|---|
| **Browser** | Die Vue-Webanwendung: die Formulare, der [Designer](gui/designer-and-git.html), der Jobverlauf und die Einstellungen |
| **Controller** | Wertet die Formulare aus, zeichnet die Jobs auf, führt die Workflows und die Zeitpläne aus, übergibt jeden Job an seinen Runner und verfolgt ihn, und stellt die [REST-API](api/) bereit |
| **Runner** | Wo Jobs laufen, hinzugefügt unter **Verbindungen > Runner**: Ein Formular nennt einen mit `runner: <name>` oder verwendet den Standard-Runner seines Typs (siehe [Runner](runners.html)) |
| **AnsibleForms-Runner** | Ein oder mehrere [AnsibleForms-Runner](rte/runner/): Jeder führt [Ansible-Formulare](forms/ansible.html) in einem Container pro Job aus, aus dem Image einer [Ausführungsumgebung](runtime-environments.html) mit seinen Python-Bibliotheken und Collections, und sendet die Ausgabe und den Endstatus über einen WebSocket an den Controller zurück, ohne Datenbank-Anmeldedaten (siehe [Wie ein Job läuft](run/)) |
| **AnsibleForms-Builder** | Optional: ein oder mehrere [Builder](rte/builder.html), die jeweils die im Designer definierten [Ausführungsumgebungen](runtime-environments.html) bauen und ihre Images in eine [Registry](registries.html) pushen, aus der die Runner sie ziehen |
| **AWX** | Optional, ein Runner: Ein [AWX-Formular](forms/awx.html) startet darauf eine Job- oder Workflow-Vorlage, und der Controller verfolgt ihre Ausgabe |
| **AAP** | Optional, ein Runner: wie AWX, für die Red Hat Ansible Automation Platform |
| **Ascender** | Optional, ein Runner: wie AWX, für Ascender |
| **Semaphore** | Optional, ein Runner: Ein [Semaphore-Formular](forms/semaphore.html) startet darauf eine Vorlage, und der Controller verfolgt ihre Ausgabe |
| **Rundeck** | Optional, ein Runner: Ein [Rundeck-Formular](forms/rundeck.html) startet darauf einen Job, und der Controller verfolgt seine Ausgabe |
| **Jenkins** | Optional, ein Runner: Ein [Jenkins-Formular](forms/jenkins.html) baut darauf einen Job, und der Controller verfolgt seine Ausgabe |
| **MySQL / MariaDB** | Enthält die Jobs und ihre Ausgabe, das Audit-Protokoll sowie die Benutzer, Anmeldedaten und Einstellungen, mit denen der Controller arbeitet; nur der Controller liest und schreibt sie |
| **Persistenter Ordner** | Enthält die Dateien, die kein Repository enthält, etwa die Formulare, die Playbooks und die Rollen, dazu die Klone der Repositories, die Protokolle und die Backups |
| **Datenquellen** | Füllen die Felder: [Datenbankabfragen](formfields/enum.html), [REST-APIs](expressions/rest-apis.html), Dateien und [andere Funktionen](expressions/remote.html) |
| **Secret Stores** | Liefern Benutzer und Passwort von Anmeldedaten zum Zeitpunkt der Verwendung, siehe [Secret Stores](secret-stores/) |
| **Git-Repositories** | Bewahren die Formulare, die Playbooks und die Workflows auf, seit 7.8.0 auch die Benutzer, die Anmeldedaten, die Runner und die Einstellungen, als YAML-Dateien unter Versionskontrolle (siehe [Konfiguration in Git](repositories/config-as-code.html)) |
| **Anmeldeanbieter** | Melden die Benutzer an: [LDAP, Entra ID und OIDC](authentication/), neben den lokalen Benutzern |
| **Benachrichtigungskanäle** | Transportieren die [Benachrichtigungen](notifications/jobs.html) und die Genehmigungsanfragen: [Mail, Slack, Microsoft Teams, Telegram oder ein Webhook](notification-channels.html) |
| **Syslog-Server** | Empfangen das Protokoll und den Audit-Trail, während sie geschrieben werden, siehe [Syslog](production/logs.html#syslog) |
| **Trace-Collectors** | Optional, ab 7.13.0: empfangen einen OpenTelemetry-Trace jedes Jobs, siehe [Tracing](production/tracing.html) |
| **MCP-Client, Chat** | Optional, beide standardmäßig aus: der [MCP-Server](mcp/) und der [Chat-Assistent](chat/), der einen Modellanbieter braucht |

Standardmäßig betreibt ein Container den Controller, mit der Web-App und der Hintergrundarbeit, neben einem AnsibleForms-Runner. Für mehrere App-Knoten hinter einem Load Balancer und einen Worker für die Hintergrundarbeit siehe [Skalierung](production/scaling.html), und für mehr Runner [Mehrere Runner](rte/several.html).

### Gebaut mit

Jeder Teil baut auf diesen Komponenten auf:

| Teil | Technologie |
|---|---|
| **Controller** | Node.js und Express |
| **Datenbank** | MySQL oder MariaDB |
| **Weboberfläche** | Vue 3, mit Bootstrap 5 und Font Awesome |
| **AnsibleForms-Runner** | Go, führt jeden Job mit Docker, Podman oder Kubernetes aus |
| **AnsibleForms-Builder** | Go, baut die Images mit BuildKit |

---

## Was passiert, wenn Sie ein Formular starten

Ein Start durchläuft dieselben Schritte, ob er aus dem Browser oder über die [REST-API](api/jobs.html) kommt:

1. **Laden** : Der Controller liest die Formulare aus ihren Dateien, sendet nur die, die die [Rollen](repositories/roles.html) des Benutzers erlauben, und wertet Server-Ausdrücke aus
2. **Senden** : der Browser macht aus den Feldwerten Extravars und sendet sie an `POST /api/v2/job`
3. **Prüfen** : der Controller lädt das Formular für die Rollen des Benutzers neu und prüft, bei eingeschalteter [Start-Validierung](launch-validation/), die Werte
4. **Aufzeichnen** : der Job wird mit dem Status `running` gespeichert, und was AnsibleForms dem Playbook über den Job mitteilt (seine ID, das Formular, der Benutzer, die Version), wird den Extravars als `__ansibleforms__` hinzugefügt
5. **Genehmigen** : ein Formular mit einem [`approval`](forms/approval.html)-Punkt wartet, bis ein Genehmiger den Job annimmt
6. **Anmeldedaten** : für ein Playbook liest der Controller (nie der Runner) die Anmeldedaten des Formulars aus der Datenbank oder einem [Secret Store](secret-stores/)
7. **Ausführen** : der Job geht an seinen Runner, den, den das Formular mit `runner:` nennt, oder den Standard seines Typs. Für ein Playbook sendet der Controller den Job über den WebSocket des Runners an seinen AnsibleForms-Runner, mit den für ihn versiegelten Anmeldedaten, und der Runner führt `ansible-playbook` in einem neuen Container aus (siehe [Wie ein Job läuft](run/)), und AWX, AAP, Ascender, Semaphore, Rundeck oder Jenkins führt eine Vorlage oder einen Job aus. Ein [Workflow](workflows/) führt seine Knoten aus, jeden als eigenen Job auf seinem eigenen Runner
8. **Verfolgen** : der Controller speichert die Ausgabe in der Datenbank, sobald sie ankommt, bei einem Playbook vom Runner über seinen Socket gesendet, oder von den anderen Runnern gelesen. Ab 7.12.0, mit eingeschaltetem [`AWX_WEBSOCKET`](customization/features.html#env_AWX_WEBSOCKET) (standardmäßig aus), senden AWX, AAP und Ascender jede Änderung über ihren WebSocket, statt abgefragt zu werden. Die Formularseite liest den Job alle zwei Sekunden neu, und die Seite Jobs verfolgt ihn live, während der Controller jede Änderung ankündigt
9. **Beenden** : der Job erhält seinen Endstatus, und seine [`notifications`](notifications/jobs.html) gehen per Mail und an seine [Benachrichtigungskanäle](notification-channels.html) hinaus, wenn das Formular sie anfordert

---

## Wo was gespeichert wird

Manches wird nur in Dateien aufbewahrt, manches nur in der MySQL-Datenbank. Die Benutzer, die Verbindungen, die Zeitpläne und die meisten Einstellungen liegen in der Datenbank und lassen sich zusätzlich in Git aufbewahren:

| Was | In Dateien | In der MySQL-Datenbank |
|---|---|---|
| Formulare, Playbooks, Workflows, Inventare, Variablendateien, Rollen, Kategorien und Konstanten | Immer: in einem [Git-Repository](repositories/) oder im persistenten Ordner | Nein |
| Im Designer definierte [Ausführungsumgebungen](rte/designer.html) | Immer: in einem Git-Repository | Nein |
| Benutzer, Gruppen, Anmeldedaten, Secret Stores, Datenbanken, Runner, Zeitpläne, Benachrichtigungskanäle, Anmeldungen und Erscheinungsbild | Wenn ein Git-Repository [für sie verwendet wird](repositories/config-as-code.html), seit 7.8.0 | Immer: die Kopie, mit der der Controller arbeitet |
| Die Einstellungen **Allgemein**, **Jobs**, **Sicherheit** und **MCP**, der SSH-Schlüssel und die bekannten Hosts | Immer: in `.env` und im SSH-Ordner des Servers und in einem für sie verwendeten Git-Repository | Nur die **Öffentliche Root-URL** |
| Jobs, Ausgabe, Genehmigungen, gespeicherte Jobs, API-Token und das Audit-Protokoll | Nein | Immer |

### In Git
{: .no_toc }

Ein Repository bewahrt jede Art von Objekt in YAML-Dateien auf, in beide Richtungen gelesen und geschrieben: Ein Pull bringt die Änderungen der Dateien in die Datenbank, und ein Speichern in der App schreibt sie in die Datei zurück, wo sie warten, bis **Push** sie an Git sendet. Die Datei entscheidet dann, was das Objekt ist, und die Datenbank enthält die Kopie, die läuft, mit dem, was nie in Git landet. Ein Zeitplan zum Beispiel hat sein Formular und seine Zeiten in der Datei und seinen letzten Lauf und seinen Status nur in der Datenbank. Ohne ein für sie verwendetes Repository liegen diese Objekte allein in der Datenbank.

Git enthält nie ein Secret: Eine Datei nennt eine Variable, etwa `${LDAP_BIND_PASSWORD}`, und den Wert bewahrt der Server selbst auf, verschlüsselt in der Datenbank (siehe [Secrets aus der Umgebung](secrets-from-the-environment.html)). Der [Config-Seed](seed/) ist der andere Weg, diese Objekte in einer Datei zu deklarieren, angewendet bei jedem Start.

### In der Datenbank
{: .no_toc }

Es ist die MySQL-Datenbank `AnsibleForms`, beim ersten Start angelegt, sofern `ALLOW_SCHEMA_CREATION` nicht `0` ist. Die letzte Spalte sagt, was auch ein Git-Repository enthalten kann:

| Was | Inhalt | Auch in Git |
|---|---|---|
| **Jobs** | Jeder [Job](jobs/), mit seinem Status, seinen Extravars und seiner Ausgabe | Nein |
| **Genehmigungen** | Wer einen Job [genehmigt oder abgelehnt](forms/approval.html) hat, und die [Vertretungen](profile/approvals/delegating.html) | Ja, die Vertretungen |
| **Gespeicherte Jobs** | Die Formularwerte, die Benutzer [gespeichert](jobs/stored-jobs.html) haben, um sie erneut zu laden | Nein |
| **Zeitpläne** | Die [Zeitpläne](jobs/schedules.html), mit ihrem letzten Lauf und Status | Ja, ohne den letzten Lauf und Status |
| **Benutzer und Gruppen** | Die lokalen [Benutzer und Gruppen](users-and-groups.html), ihre Passwörter als Hash, und die LDAP- und SSO-Benutzer, wie zuletzt gesehen | Ja, ohne ihre Passwörter; bei einem LDAP- oder SSO-Benutzer nur die Beschreibung und eine gesperrte Anmeldung |
| **Anmeldedaten** | Die [Anmeldedaten](credentials.html), ihre Secrets verschlüsselt mit [`ENCRYPTION_SECRET`](customization/security.html#env_ENCRYPTION_SECRET) | Ja, ohne ihre Secrets |
| **Verbindungen** | Die Runner, Secret Stores, Datenbanken, Registries, Repositories, Benachrichtigungskanäle, Syslog-Server und Trace-Collectors | Ja, ohne ihre Secrets |
| **Anmeldungen** | Die Einstellungen für [LDAP und SSO](authentication/) | Ja, ohne ihre Secrets |
| **Erscheinungsbild** | Die Einstellungen zum [Erscheinungsbild](appearance.html), die Labels und die Ankündigungen | Ja |
| **Haftungsausschluss** | Die Versionen des [Haftungsausschlusses](disclaimer.html) und wer sie akzeptiert hat | Ja, die Versionen |
| **API-Token** | Welche [API-Token](profile/api-token.html) Benutzer erstellt haben, nicht die Token selbst, und die vorzeitig beendeten Sitzungen | Nein |
| **Audit-Protokoll** | Wer was geändert hat, und wann (siehe [Audit-Protokoll](observability/audit-log.html)) | Nein |

### Im persistenten Ordner
{: .no_toc }

Er enthält, was kein Repository enthält und was der Server für sich selbst schreibt. Er ist `/app/dist/persistent` im Image und `server/persistent` aus dem Quellcode; jeder Pfad hat seine eigene [Variable](customization/paths.html):

| Standardpfad | Variable | Inhalt |
|---|---|---|
| `roles/` | [`ROLES_PATH`](customization/paths.html#env_ROLES_PATH) | Die Rollen, die kein Repository hält (siehe [Rollen](repositories/roles.html)) |
| `categories/` | [`CATEGORIES_PATH`](customization/paths.html#env_CATEGORIES_PATH) | Die Kategorien, die kein Repository hält (siehe [Kategorien](repositories/categories.html)) |
| `constants/` | [`CONSTANTS_PATH`](customization/paths.html#env_CONSTANTS_PATH) | Die Konstanten, die kein Repository hält (siehe [Konstanten](repositories/constants.html)) |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | Die Formulardateien, `.yaml` oder `.yml`, nach Belieben in Unterordnern |
| `vars/` | [`VARS_FILES_PATH`](customization/paths.html#env_VARS_FILES_PATH) | Die Variablendateien, die die Formulare laden |
| `workflows/` | [`WORKFLOWS_PATH`](customization/paths.html#env_WORKFLOWS_PATH) | Die [Workflow](workflows/)-Dateien |
| `inventories/` | [`INVENTORY_PATH`](customization/paths.html#env_INVENTORY_PATH) | Die Inventare |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | Die Playbooks der `ansible`-Formulare und ihr Arbeitsverzeichnis |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | Die Klone der Git-Repositories, mit den Dateien, die sie enthalten |
| `forms_staging/` | [`FORMS_STAGING_PATH`](customization/paths.html#env_FORMS_STAGING_PATH) | Die Formulare, die im Designer gespeichert und noch nicht in ihr Repository gepusht wurden |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | Die Kopien, die der Designer vor dem Speichern anlegt |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | Die Datenbank-Backups |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | Die über `file`-Felder hochgeladenen Dateien |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | Pro Tag ein Protokoll und ein Fehlerprotokoll, `ansibleforms.<date>.log` und `ansibleforms.errors.<date>.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | Das Zertifikat und der Schlüssel, wenn `HTTPS` `1` ist |
| `.env` | | Die von den Einstellungsseiten gespeicherten Umgebungsvariablen (sofern `ALLOW_ENV_EDIT` nicht `0` ist) |

Der erzeugte SSH-Schlüssel liegt in [`HOME_PATH`](customization/paths.html#env_HOME_PATH), standardmäßig außerhalb des persistenten Ordners. Wie Sie all das sichern, steht unter [Backups](production/backups.html).
