---
layout: default
title: "Jobstatus"
parent: "Jobs"
nav_order: 1
translated_from: 6dbf177840b6392d491a552080faaf9e9733f315
---

# Jobstatus
{: .no_toc }

Jeder Status, den ein Job haben kann, und was Sie mit einem Job darin tun können
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Die Status
{: #job-statuses }

AnsibleForms setzt folgende Status auf einem Job. Die Liste zeigt jeden Status als farbige Plakette:

| Status | Bedeutung | Was Sie tun können |
|---|---|---|
| `running` | Der Job läuft, oder ein genehmigter oder pausierter Job wurde fortgesetzt | Seine Ausgabe verfolgen, ihn abbrechen, ein Playbook oder einen Workflow pausieren |
| `approve` | Der Job wartet an einem [Genehmigungspunkt](../forms/approval.html), bevor er läuft, vor einem Schritt eines Multistep oder an einem Genehmigungsknoten eines Workflows | Genehmigen Sie ihn oder lehnen Sie ihn ab, wenn Sie zu seinen Genehmigern gehören; ab 7.14.0 brechen Sie einen Workflow an einem Genehmigungsknoten ab, wenn Sie den Job abbrechen dürfen |
| `paused` | Der Job hält zwischen zwei Schritten: Jemand hat ihn [pausiert](pausing.html), oder sein Runner startete unter einem Playbook neu | Ihn fortsetzen, ihn abbrechen. Bleibt er länger als [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) pausiert (standardmäßig 24 Stunden), wird er abgebrochen |
| `success` | Das Playbook, die Vorlage oder jeder Schritt wurde ohne Fehler beendet | Ausgabe ansehen, neu starten, löschen |
| `failed` | Der Job endete mit einem Fehler, oder der Start selbst schlug fehl | Ausgabe ansehen, um den Grund zu sehen, neu starten, löschen |
| `warning` | Das Playbook wurde beendet, [erfordert aber Aufmerksamkeit](#a-job-that-needs-attention): Jemand muss es nachverfolgen. Oder ein Multistep wurde beendet, aber ein Schritt mit gesetztem `continue` schlug fehl | Auf der Job-Seite lesen, warum, es nachverfolgen, neu starten, löschen |
| `aborted` | Der Job wurde aus AnsibleForms abgebrochen, er blieb zu lange pausiert, oder er wurde auf dem Runner storniert, auf dem er lief, etwa AWX | Ausgabe ansehen, neu starten, löschen |
| `rejected` | Ein Genehmiger hat den Job abgelehnt, oder ab 7.12.0 ist die Frist seiner Genehmigung abgelaufen; was auf die Genehmigung wartete, lief nie | Ausgabe ansehen, neu starten, löschen |
| `abandoned` | AnsibleForms hat aufgehört, den Job zu verfolgen (siehe [Verwaiste Jobs](cleanup.html#abandoned-jobs)) | Die verwalteten Hosts prüfen, neu starten, löschen |

`running` ist blau, `success` grün und lautet **Erfolgreich**, und `failed` rot. `approve` lautet **Wartet auf Genehmigung**, und es und `paused` (**Pausiert**) sind orange, sodass sich ein Job, der auf eine Person wartet, von den gestoppten abhebt; `warning` lautet **Erfordert Aufmerksamkeit** und ist, wie `aborted` und `rejected`, gelb. `abandoned` ist grau: Niemand hat ihn gestoppt, was ihn ausführte, ist weg.

---

## Ein Job, der Aufmerksamkeit erfordert

Ab 7.8.0 kann ein Playbook, das wie vorgesehen beendet wurde, einem Operator aber noch Arbeit hinterlässt (eine Genehmigung an anderer Stelle, ein manueller Schritt, eine teilweise Anwendung), seinen Job als **Erfordert Aufmerksamkeit** (`warning`) mit einer Meldung beenden, statt mit einem `failed`, das nach kaputter Automatisierung aussieht, oder einem `success`, das verbirgt, was noch offen ist. Das Playbook teilt das auf eine von zwei Arten mit:

* eine **Statusdatei** neben dem Playbook, `<playbook_dir>/.joblogs/job_status_<jobid>.yml` (oder `.yaml`), auf einem AnsibleForms-Runner, der sie liest, sobald das Playbook endet, und sie dann entfernt
* **`set_stats`** mit dem Schlüssel `af_job_status`, auf einem AnsibleForms-Runner und auf AWX, AAP oder Ascender

{% raw %}
```yaml
# .joblogs/job_status_{{ __ansibleforms__.job.id }}.yml
status: attention        # or warning ; success leaves the job a success
message: >               # required : one line
  Follow-up required: 3 items are waiting for operator approval.
detail:                  # optional : anything
  - id: 1
    action: create
    object: group-a
```

```yaml
- name: Ask for attention
  ansible.builtin.set_stats:
    data:
      af_job_status:
        status: attention
        message: "3 items wait for operator approval"
```
{% endraw %}

AnsibleForms übergibt die Job-ID in den Extravars (`__ansibleforms__.job.id`), sodass das Playbook den Pfad der Datei bilden kann. Tut ein Playbook beides, gewinnt die Datei.

* Nur ein **erfolgreiches** Playbook kann als Erfordert Aufmerksamkeit enden: Ein fehlgeschlagener Job bleibt `failed` und ein abgebrochener `aborted`, egal was in der Datei steht
* Eine ungültige Datei (keine Meldung, ein anderer Status, fehlerhaftes YAML) wird ignoriert: Der Job bleibt erfolgreich, und seine Ausgabe nennt den Grund in einer `[WARNING]`-Zeile
* Die Meldung erscheint auf der Job-Seite in einem gelben Kasten, mit dem Detail darunter als YAML eingeklappt, als Tooltip des Status in der Liste und in der letzten Ausgabezeile des Jobs. **Erfordert Aufmerksamkeit** unter **Vergangenheit** im Jobs-Menü listet diese Jobs auf
* [Benachrichtigungen](../notifications/jobs.html) mit `onStatus: [warning]` werden für sie gesendet; die Mail und die Kanäle enthalten die Meldung, ein Webhook als [{% raw %}`{{statusMessage}}`{% endraw %}](../notification-channels/webhook.html)
* In einem Multistep gilt ein Schritt, der Aufmerksamkeit erfordert, als bestanden, und der nächste Schritt läuft; der Multistep erfordert dann ebenfalls Aufmerksamkeit. In einem [Workflow](../workflows/) zählt der Job für den nächsten Knoten als erfolgreich

Jobs von Semaphore, Rundeck und Jenkins können nicht als Erfordert Aufmerksamkeit enden.
