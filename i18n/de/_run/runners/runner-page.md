---
layout: default
title: "Runner-Einstellungen"
parent: "Einen Runner verbinden"
nav_order: 3
translated_from: 637e32d020f4fb10bb86eb864a669066e31d2ddb
---

# Die Einstellungen eines Runners
{: .no_toc }

Seine Tabs, die Einstellungen eines AnsibleForms-Runners, Verbindung testen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Tabs

Die Seite eines Runners zeigt seine Felder in Tabs, dazu, was auf ihm läuft:

| Tab | Was er enthält |
|---|---|
| Details | Der Name, die Beschreibung, der **Typ** und die **Version**, dann die Schalter **Standard** und **Aktiviert**. Bei einem AnsibleForms-Runner auch sein **Modus**, der `RTE_MODE`, mit dem er läuft (siehe [Modi](../rte/modes.html)), und in einem Socket-Modus seine **Verbindung** |
| Einstellungen | Nur bei einem AnsibleForms-Runner: sein **Standard-Image**, sein **Image** und seine Einstellungen (siehe [Der Tab Einstellungen](#the-settings-tab)) |
| Anmeldedaten | Den **Anmeldedaten-Eintrag**, mit dem er sich anmeldet, Anmeldedaten aus Verbindungen > Anmeldedaten vom Typ des Runners, die sein Token oder seine Anmeldung und die Adresse seines Servers enthalten. Die eines AnsibleForms-Runners enthalten sein `RTE_TOKEN` und seine Adresse, sofern er nicht ausgehend ist. **Projekt** bei Semaphore, Rundeck und Jenkins |
| Formulare | Die Formulare, die auf ihm laufen, und wie: **Nennt ihn** oder **Als Standard-Runner**. Eine Zeile öffnet das Formular |
| Jobs | Die letzten 100 Jobs, die auf ihm liefen, mit Status, Start, Ende und Dauer. Eine Zeile öffnet den Job |

Jeder Tab hat eine eigene Adresse, etwa `/settings/runners/<id>/rte` für Einstellungen, sodass ein Link oder ein Lesezeichen ihn öffnet. Ein Runner ohne diesen Tab öffnet sich auf Details.

**Name** ist der Name, mit dem sich der Runner anmeldet, sein `RTE_NAME`. Setzen Sie nach einer Umbenennung hier `RTE_NAME` dort, wo der Runner läuft, auf den neuen Namen und starten Sie ihn neu, sonst bittet ein Runner mit einer `CONTROLLER_URL` unter dem alten Namen als neuer um Beitritt. Ändern Sie auch das `runner:` der Formulare, die ihn nennen. Ab 7.14.0 folgen die Jobs, die er ausgeführt hat, dem neuen Namen; bis 7.13 behalten sie den alten.

**Typ** und **Modus** sind schreibgeschützt: Ein Runner behält seinen Typ, und sein Modus ist der, mit dem er beigetreten ist. **Version** ist das Release eines AnsibleForms-Runners, ein Strich, bis er sich verbindet; bei einem anderen Produkt die Version, die sein letzter Verbindungstest gelesen hat.

**Verbindung** ist eine Plakette, **Verbunden** oder **Nicht verbunden**. Beim Überfahren zeigt **Verbunden** den Controller-Knoten, der seinen Socket hält, das Release des Runners und wie viele seiner Jobs laufen. **Nicht verbunden** bedeutet, dass kein Controller-Knoten einen Socket zu ihm hält: Prüfen Sie, ob der Runner läuft, seine Adresse oder `CONTROLLER_URL` und sein Token.

Die beiden Schalter des Tabs Details sind Felder wie die anderen und werden mit **Speichern** geschrieben. **Standard** macht den Runner zum Standard seines Typs; ausgeschaltet wird er, indem man einen anderen Runner zum Standard macht. **Aktiviert** schaltet den Runner ein oder aus: Ausgeschaltet geht kein Job an ihn, auch nicht als Standard seines Typs (siehe [Standard und Aktiviert](list.html#default-and-enabled)).

Ein Runner, der um Beitritt gebeten hat, öffnet sich mit einem gelben Kasten, **Dieser Runner möchte beitreten**, mit seinem Fingerabdruck und dem, was er über sich gesagt hat, sowie **Freigeben** und **Ablehnen** (siehe [Einen Runner freigeben](list.html#approving-a-runner)). Ein Runner des [Config-Seeds](../seed/) sagt das oben auf seiner Seite und ist schreibgeschützt. Ohne die Rolle **admin** ist die Seite jedes Runners schreibgeschützt.

---

## Der Tab Einstellungen

Der Tab Einstellungen verwaltet einen AnsibleForms-Runner aus dem Controller heraus, ohne seine Umgebung dort zu bearbeiten, wo er läuft.

**Einstellungen.** Ein Runner im ausgehenden oder eingehenden Modus hat vier Einstellungen, jede standardmäßig leer:

| Einstellung | Entspricht | Was sie tut |
|---|---|---|
| Max. gleichzeitige Jobs | [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Wie viele Playbooks er gleichzeitig ausführt, standardmäßig `10` und höchstens `10000`; `0` setzt keine Grenze |
| Cache für Jobdateien | [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Wie viel der vom Controller gesendeten Jobdateien er behält, in MB, standardmäßig `1024` und höchstens `1048576`; `0` behält keine |
| Wartezeit beim Stoppen | [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Wie lange ein stoppender [Node-Runner](../rte/run.html) auf seine laufenden Playbooks wartet, standardmäßig `25` Sekunden und höchstens `86400`. Der AnsibleForms-Runner verwendet das nicht: Die Container seiner Jobs laufen weiter, während er neu startet |
| Jobdateien | [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | **Übertragung**: Der Controller sendet die Dateien eines Jobs mit dem Job. **Lokal**: Er arbeitet aus seinen eigenen eingehängten Ordnern |

**Welcher Wert gewinnt.** Ein Wert auf der Seite gewinnt über dieselbe auf dem Runner gesetzte Variable. Ein leer gelassenes Feld verwendet die eigene Variable des Runners, sonst den Standard. Unter jedem Feld sagt die Seite, welcher: **Überschreibt RTE_MAX_JOBS auf dem Runner (3).** oder **Leer: Der Runner nutzt seine eigene RTE_MAX_JOBS, 3.**; der Platzhalter zeigt den Wert, für den ein leeres Feld steht.

**Wie sie den Runner erreichen.** Die Einstellungen werden mit dem Runner in der Datenbank des Controllers gespeichert. Der Controller sendet sie über den Socket des Runners, wenn dieser sich verbindet und wann immer sie gespeichert werden, und der Runner wendet sie sofort an: Ein kleinerer Cache wird gekürzt, eine neue Grenze zählt ab dem nächsten Job. Der Runner hält sie nur im Speicher und schreibt keine Datei: Nach einem Neustart erhält er sie beim Verbinden erneut, vor seinem ersten Job.

Ein Node-Runner im Datenbankmodus (veraltet) hat keinen Socket: Er liest diese Einstellungen aus seinen eigenen Variablen, und der Tab sagt das.

**Standard-Image.** Ab 7.9.0 hat ein verbundener [Runner](../rte/runner/), der jeden Job in einem eigenen Container ausführt, auf diesem Tab ein **Standard-Image**: das Image, in dem seine Jobs laufen, wenn ihr Formular keines nennt. Es bietet `rte-full`, `rte-core` und die Ausführungsumgebungen des Designers mit erfolgreichem Build an. Bleibt es bei **Sein eigenes Image (RTE_IMAGE)**, laufen die Jobs im `RTE_IMAGE` des Runners. Ein Formular nennt sein eigenes mit `executionEnvironment` (siehe [Seine Ausführungsumgebung](../forms/ansible.html#its-execution-environment)). Ein Node-Runner führt jeden Job in seinem eigenen Image aus, daher hat sein Tab kein solches Feld.

**Image.** Das Image, das gewählt wurde, als der Runner in der Oberfläche hinzugefügt wurde, um seinen Container daraus zu starten, mit einer Schaltfläche zum Kopieren. Es ist eine Notiz: Was der Runner ausführt, ändern Sie dort, wo er läuft.

---

## Verbindung testen

Die Schaltflächen oben rechts wirken auf den Runner, wie er gespeichert ist. Neben **Speichern** stehen **Verbindung testen** und **Löschen** und im Tab Anmeldedaten **Anmeldedaten hinzufügen**, das Anmeldedaten vom Typ des Runners anlegt und auswählt. Ein Token oder Passwort wird nach dem Speichern nie wieder angezeigt: Ändern Sie es in den Anmeldedaten.

**Verbindung testen** prüft, dass der Runner antwortet und sein Token oder seine Anmeldung akzeptiert, und sagt das in einer Meldung: **Runner-Verbindung ist OK** oder warum es fehlschlug. Bei einem AnsibleForms-Runner ergänzt die Meldung sein Release und den Controller-Knoten, der seinen Socket hält, bei einem Node-Runner seine ansible-core-Version. Es führt keinen Job aus. Bei einem AnsibleForms-Runner prüft es außerdem den Vertrag, den der Runner spricht (siehe [Der Vertrag](../rte/images.html#the-contract)):

| Modus | Was der Test liest | Wann er fehlschlägt |
|---|---|---|
| Ausgehend oder Eingehend | Wer seinen Socket hält, wie jeder Controller-Knoten es festhält, und was der Runner beim Verbinden gesagt hat. Er ruft nichts auf | Kein Controller-Knoten hält einen Socket zu ihm: *the runner '&lt;name&gt;' (outbound) is not connected: it has not dialed the controller: check its CONTROLLER_URL, its token and the network from the runner to the controller*, oder bei einem eingehenden *no controller node could dial it at &lt;address&gt;: check its RTE_URL, its token and the network from the controller to the runner*. Oder der Runner spricht einen anderen Vertrag als 3 |
| Datenbank (veraltet) | Den Endpunkt `/rte/v1/health` des Runners, mit seinem Token aufgerufen | Der Runner antwortet nicht unter seiner Adresse, weist das Token ab oder spricht einen anderen Vertrag als 2 |

Ab 7.14.0 schlägt der Test auch bei einem Runner fehl, der verbunden ist, aber seine Engine (Docker, Podman oder Kubernetes) nicht verwenden kann, zum Beispiel mit einer falschen `ENGINE_SOCKET_GID`, und nennt den Grund: *the runner '&lt;name&gt;' is connected but cannot use its engine, so no job can run: permission denied*. Die Seite **Status** zeigt für ihn dann **cannot run jobs**. Der Runner selbst muss 7.14.0 oder neuer sein: Ein älterer sagt es nicht, und sein Test meldet OK.

Die Plakette **Verbindung** im Tab Details zeigt den Socket-Zustand ohne Test: Ein Runner, der seine Engine nicht verwenden kann, ist dort **Verbunden**.
