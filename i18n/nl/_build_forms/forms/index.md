---
layout: default
title: "Formulierbestanden"
nav_order: 1
has_children: true
has_toc: false
permalink: /forms/
translated_from: be11bc1ec463a1d1817d8771c0b65efb9b1a318b
---

# Formulierbestanden
{: .no_toc }

Definieer de formulieren die je gebruikers invullen
{: .fs-6 .fw-300 }

---

## Verzenden uitschakelen zolang een veld ongeldig is

Standaard kun je altijd op **Verzenden** drukken, en een veld dat zijn validatie niet doorstaat houdt de start dan tegen. Vanaf 7.13.0 toont `disableSubmitWhenInvalid: true` **Verzenden** uitgeschakeld zolang een zichtbaar veld ongeldig is, en de tooltip noemt de velden (`Ongeldig of ontbreekt: Reason`).

```yaml
- name: Node maintenance
  type: ansible
  playbook: maintenance.yaml
  disableSubmitWhenInvalid: true
  fields:
    - name: reason
      type: text
      label: Reason
      required: true
```

- Het menu naast **Verzenden** (plannen, later uitvoeren, opslaan) is dan ook uitgeschakeld.
- Terwijl een expressie of een query wordt geëvalueerd, blijft de knop zoals hij was.
- In een [wizard](wizard.html) kijkt **Verzenden** van de laatste stap naar elke stap die wordt getoond en niet is overgeslagen.
- In de designer is het de schakelaar **Verzenden uit zolang ongeldig**, bij de opties van het formulier op het tabblad **Visueel**.

De [referentie](ansible.html#ansible_disableSubmitWhenInvalid) van de eigenschap heeft een voorbeeld dat een run blokkeert zolang er een conflicterend proces draait.

---

Voor formulierauteurs: hoe formulieren in YAML worden geschreven, waar ze vandaan worden geladen en de eigenschappen van elk formuliertype.

Formulieren vormen de kern van AnsibleForms. Elk formulier is een webinterface die invoer van de gebruiker verzamelt en met die gegevens een Ansible-playbook uitvoert, een sjabloon van AWX, AAP of Ascender, een sjabloon van Semaphore, een job van Rundeck of Jenkins, of een [workflow](../workflows/).

Formulieren worden gedefinieerd in YAML-bestanden in de formulierenmap. Elk YAML-bestand bevat één formulier of een lijst met formulieren, en je kunt submappen gebruiken om ze te ordenen.

**VIDEO**: [Je eerste formulier maken](https://www.youtube.com/watch?v=lIhYZ9Et5Ic)

---

## De opbouw van een formulier

Elk formulier in AnsibleForms wordt geconfigureerd met een reeks eigenschappen. **[Gemeenschappelijke eigenschappen](common.html)** somt de eigenschappen op die voor alle formuliertypen gelden; de pagina's per type beschrijven de extra eigenschappen.

---

## Hoe formulieren worden geladen

AnsibleForms laadt formulieren vanaf de volgende locaties:

1. **UIT REPOSITORIES** : alle repositories waarbij de schakelaar "Gebruiken voor formulieren?" aanstaat (meerdere repositories worden ondersteund)
   - Formulieren uit alle ingeschakelde repositories worden automatisch samengevoegd.
   - In elke repository wordt eerst gezocht naar een submap `forms/`.
   - Bestaat er geen submap `forms/`, dan wordt de root van de repository gebruikt.
   - Formulieren die in de designer zijn gemaakt en nog niet zijn gepusht, worden bewaard in een stagingmap ([`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH)) en samen met de andere geladen.

2. **UIT DE LOKALE MAP** : de lokale map `forms/` ([`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH)), wanneer bij geen enkele repository "Gebruiken voor formulieren?" aanstaat

{: .warning }
> **Let op:** staat "Gebruiken voor formulieren?" bij meerdere repositories aan, dan worden al hun formulieren samengevoegd. Formuliernamen moeten over alle repositories heen uniek zijn om conflicten te voorkomen.

---

## Formulieren voor bepaalde versies

Een formulier kan zeggen voor welke versies van AnsibleForms het is, met `appVersion`, een versiebereik zoals npm ze schrijft. Een versie buiten het bereik laadt het formulier niet: geen tegel, geen start, geen herstart of planning. Zonder dat is een formulier voor elke versie. *(toegevoegd in 7.9.0)*

| `appVersion` | voor |
|---|---|
| `>=7.9` | 7.9 en later |
| `<8` | versies vóór 8.0 (een formulier dat verdwijnt) |
| `7.9.x` | elke 7.9 |
| `7.9.2` | precies 7.9.2 |
| `>=7.5 <7.9` | vanaf 7.5, vóór 7.9 |
| `7.8.x \|\| >=7.10` | het een of het ander |

Een release candidate telt als zijn release: `7.9.0-rc.12` is `7.9.0`.

### Hetzelfde formulier, twee keer

Een formuliernaam mag meer dan eens gedefinieerd worden als elke kopie voor andere versies is, zodat één set formulieren meerdere versies van AnsibleForms bedient. De kopie voor de draaiende versie wordt geladen, de andere niet. Een kopie met `appVersion` wint van een kopie zonder. Kopieën waarvan de bereiken een versie delen zijn duplicaten, zoals voorheen: de eerst gelezen wordt gebruikt.

```yaml
# eerst : de versies vóór 7.9 laden deze kopie en slaan de andere over
- name: Create VM
  type: ansible
  roles: [default]
  playbook: create_vm.yaml
  fields: []
# 7.9 en later : deze kopie
- name: Create VM
  type: ansible
  appVersion: ">=7.9"
  roles: [default]
  playbook: create_vm.yaml
  fields: []
```

Versies vóór 7.9 kennen `appVersion` niet en weigeren een formulier dat het heeft. Houd voor hen een kopie **zonder** `appVersion` en zet die **eerst**, in een eerder bestand of hoger in hetzelfde bestand: zij laden die en slaan de andere kopie over als duplicaat.

De Designer toont elke kopie, met haar bereik naast haar naam. Een kopie die niet voor de draaiende versie is, wordt er niet door gevalideerd, want die kan niet weten wat een andere versie aanvaardt: je kunt ze bewerken en opslaan, met een waarschuwing dat niets ze controleert.

---

## Waar een formulier draait

Het type van een formulier bepaalt op wat voor [runner](../runners.html) zijn job draait: een AnsibleForms-runner voor `ansible`, een AWX-runner voor `awx`, `aap` en `ascender`, en een runner van het eigen type voor `semaphore`, `rundeck` en `jenkins`.

- `runner: <name>` op het formulier kiest op naam een runner van dat type; zonder die sleutel draait de job op de standaardrunner van het type.
- Een runner die onder **Verbindingen > Runners** is uitgeschakeld, laat de job mislukken, of het formulier hem nu noemt of hij de standaard is. De job valt nooit terug op een andere runner.
- Wanneer een van de [rollen](../repositories/roles/fields.html) van de gebruiker `runners` opsomt, mag de job alleen draaien op een runner die zo'n rol opsomt; anders wordt hij geweigerd. Rollen zonder die lijst beperken het niet, en een admin wordt nooit beperkt.

---

## In deze sectie

De volgende pagina's beschrijven de eigenschappen van formulieren in detail:

| Pagina | Wat er aan bod komt |
|---|---|
| [Formuliertypen](../form-types.html) | De eigenschappen van elk formuliertype, van Ansible-playbooks tot workflows |
| [Gemeenschappelijke eigenschappen](common.html) | Eigenschappen die voor alle formuliertypen gelden (`name`, `description`, `appVersion`, `help`, `type`, `fields`) |
| [Categorieën](../repositories/categories.html) | De formulieren groeperen op de pagina Formulieren |
| [Constanten](../repositories/constants.html) | Waarden die elk formulier kan hergebruiken |
| [Wizard](wizard.html) | De invoer van een formulier over meerdere pagina's verdelen (werkt bovenop elk uitvoerbaar formuliertype) |
| [Subformulier](subform.html) | Subformulieren gebruiken alleen de gemeenschappelijke eigenschappen |
| [Goedkeuringspunten](approval.html) | Een job stilzetten tot hij is goedgekeurd (`approval`) |
| [Meldingen](../notifications/jobs.html) | E-mails en kanaalberichten versturen bij jobstatussen of gebeurtenissen (`notifications`), in de sectie Meldingen |
| [Acties bij jobstatus](job-status-action.html) | Iets doen op het formulier wanneer een job van status verandert (`onSubmit`, `onSuccess`, ...) |
