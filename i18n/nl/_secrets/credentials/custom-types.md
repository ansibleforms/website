---
layout: default
title: "Eigen referentietypes"
parent: "Referenties"
nav_order: 4
translated_from: 829d0978737613bec8d6dd625ffaaa1d61ab4214
---

{% raw %}
# Eigen referentietypes
{: .no_toc }

Bepalen wat uw eigen referenties vragen en wat een job ervan krijgt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders en ontwerpers van formulieren: maak vanaf 7.15.0 een referentietype voor een dienst die de [ingebouwde typen](types.html) niet dekken.

---

## Zo werkt het

Een referentietype bepaalt welke velden zijn referenties vragen en hoe een job hun waarden krijgt. De types worden in de ontwerper gemaakt en in git bewaard, in de vorm die AWX voor zijn eigen aangepaste types gebruikt.

1. Vink **Referentietypes** aan op het tabblad **Gebruik** van een [repository](../repositories/config-as-code.html#the-usage-types). Meerdere repositories mogen het hebben.
2. Open **Ontwerper &gt; Referentietypes**, kies **Nieuw referentietype**, voeg de velden toe en wat een job krijgt, en sla op en push. Het voorbeeld toont beide.
3. Op de [pagina met referenties](list.html) staat het type nu met zijn naam in het dialoogvenster voor toevoegen. Vul de velden in.
4. Noem de referentie in de `credentials` van een formulier, zoals elke andere:

```yaml
- name: Open a ticket
  type: ansible
  playbook: ticket.yml
  credentials:
    snow: my-servicenow
```

---

## Een type definiëren

De ontwerper schrijft dit voor u, en de YAML-import neemt een uit AWX geëxporteerd type aan. Het bestand mag elke naam hebben, in elke map van de repository:

```yaml
controller_credential_types:
  - name: ServiceNow
    description: The ServiceNow API
    inputs:
      fields:
        - { id: host, label: Instance }
        - { id: token, label: API token, secret: true }
        - { id: ca, label: CA certificate, multiline: true }
      required: [host, token]
    injectors:
      extra_vars:
        snow_url: "https://{{ host }}/api"
      env:
        SN_TOKEN: "{{ token }}"
        SN_CA_FILE: "{{ tower.filename.ca }}"
      file:
        template.ca: "{{ ca }}"
```

| Sleutel | Betekenis |
|---|---|
| `name`, `description` | De naam die het dialoogvenster voor toevoegen toont, en een optionele beschrijving |
| `inputs.fields` | Wat een referentie vraagt. `type` is `string` (standaard) of `boolean`; `secret`, `multiline`, `choices`, `default` en `help_text` zijn optioneel |
| `inputs.required` | De velden die niet leeg mogen blijven |
| `injectors` | Wat een job naast de waarden krijgt, zie [Wat een job krijgt](#what-a-job-gets) |

---

## Wat een job krijgt

Het playbook krijgt de waarden altijd onder de naam die het formulier de referentie geeft: `{{ snow.host }}` in het voorbeeld. Het type kan nog drie dingen toevoegen:

| Onderdeel | Wat het geeft | Runners |
|---|---|---|
| `extra_vars` | Variabelen van het playbook | Alle |
| `env` | Variabelen van de omgeving van het playbook | Alleen AnsibleForms |
| `file` | Bestanden, alleen voor de job en verwijderd als die eindigt | Alleen AnsibleForms |

In hun teksten is `{{ host }}` de waarde van een veld en `{{ tower.filename }}` het pad van het bestand, of `{{ tower.filename.ca }}` voor dat van `template.ca`. Een bestand mag het pad van een ander noemen. Op een AWX-, Semaphore-, Rundeck- of Jenkins-runner draait de job zonder de omgevingsvariabelen en de bestanden, en zijn uitvoer zegt dat.

---

## Goed om te weten

Deze regels voorkomen dat een job met de verkeerde login draait:

- **Geheimen**: geheime velden worden versleuteld bewaard, nooit meer getoond en in de uitvoer van de job gemaskeerd, hoe ze ook heten.
- **Een type in gebruik** kan niet worden hernoemd of verwijderd, en zijn repository niet verwijderd of uitgezet.
- **Een job stopt** met de reden als het type weg is, een verplicht veld geen waarde heeft, of twee van zijn referenties dezelfde variabele een andere waarde geven.
- **Geweigerde variabelen**: een type kan geen variabelen zetten die veranderen hoe het playbook of de app draait, zoals `PATH`, `LD_*`, `PYTHON*`, `ANSIBLE_*` of die van de app zelf.
- **Types uit AWX**: filters en `{% if %}` worden niet ondersteund; een type dat ze bevat wordt met een melding geweigerd.
- **Geheimopslag**: een eigen referentie bewaart haar eigen waarden en leest ze niet uit een [geheimopslag](../secret-stores/).
- **Een oudere runner**, van voor 7.15.0, weigert alleen de jobs die omgevingsvariabelen of bestanden nodig hebben.
- **Een verloren runner**: hervat u een playbook waarvan de runner verloren ging, dan worden de bestanden opnieuw gemaakt op nieuwe paden. Gebruik telkens de variabele van het type, geen kopie van het pad bewaard met `set_fact`.
{% endraw %}
