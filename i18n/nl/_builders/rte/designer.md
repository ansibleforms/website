---
layout: default
title: "In de Designer"
parent: "Uitvoeringsomgevingen"
nav_order: 2
translated_from: 0ca880ea6918df0b1248499bd5d03b7ec7e66c7a
---

# Uitvoeringsomgevingen in de Designer
{: .no_toc }

Definieer een uitvoeringsomgeving in de Designer, bewaar haar in git, bouw haar
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor formulierauteurs en beheerders: beschrijf het image dat je playbooks nodig hebben, en laat een builder het bouwen, vanaf 7.9.0.

---

## Bouw het in de Designer

Vanaf 7.9.0 beschrijf je een uitvoeringsomgeving in de Designer; een [builder](builder.html) bouwt het image, pusht en ondertekent het.

1. Geef een repository het gebruik **Uitvoeringsomgevingen** (**Instellingen > Verbindingen > Repositories**); ze bevat de definities.
2. Open in de Designer **Uitvoeringsomgevingen**, klik op **Nieuwe uitvoeringsomgeving**, geef haar een naam, en vul haar in op **Visueel** of **YAML**.
3. **Opslaan**, dan **Push** om het in de repository te committen, en **Bouwen**: de build is een job op de pagina **Jobs**, met zijn log live.

Elke uitvoeringsomgeving wordt gebouwd vanaf `ansibleforms-rte-base` van de release van de app, dus een met de tag `app` waarvan het image voor een oudere release is gebouwd, staat in een melding boven de editor, met **Opnieuw bouwen**. **Bouwen** heeft een builder nodig die online is, en wordt oranje als de definitie sinds haar laatste geslaagde build is gewijzigd.

Een formulier draait zijn jobs in een uitvoeringsomgeving met een geslaagde build door haar te noemen, `executionEnvironment: rte-netapp`, op een runner die elke job in een eigen container draait (zie [Zijn uitvoeringsomgeving](../forms/ansible.html#its-execution-environment)). Het vindt het image via de job van de laatste geslaagde build, die vanaf 7.14.0 [bewaard blijft](../jobs/cleanup.html#job-retention) zolang de omgeving bestaat.

---

## De definitie

Elke uitvoeringsomgeving is een eigen map in de repository, naar haar genoemd, die alleen haar definitie bevat:

```text
execution_environments/
  rte-netapp/
    execution_environment.yaml
```

Haar `execution_environment.yaml` somt op wat er in het image gaat, onder `runner_execution_environments:`:

```yaml
runner_execution_environments:
  - name: rte-netapp
    description: NetApp playbooks of the storage team
    arch: all
    python: "3.15"
    ansible_core: "2.22"
    ansible_collections:
      - name: netapp.ontap
        version: 23.1.0
    python_packages:
      - netapp-lib
    os_packages:
      - sshpass
    registry:
      name: ghcr
      path: af/rte-netapp
      tag: app
    sbom: true
    sign:
      credential: cosign-key
```

Elke sleutel behalve de naam mag ontbreken, al heeft een build een `registry` nodig; de werkbalk van het tabblad **YAML** stelt elk deel in een dialoogvenster in.

Vóór 7.10.0 was de sleutel `runner_rte:`, en die wordt nog steeds gelezen: de Designer hernoemt hem wanneer hij een item van het bestand opslaat. Vóór 7.11.0 heette het bestand `rte.yaml`, dat ook nog wordt gelezen.

| Sleutel | Wat het is |
|---|---|
| `name` | De naam van de uitvoeringsomgeving, van haar map en van haar image: kleine letters, cijfers, punten, streepjes en underscores |
| `arch` | `all`, één image voor amd64 en arm64 zoals de gepubliceerde, of alleen `amd64` of `arm64`; `all` als hij ontbreekt. Een andere architectuur dan die van de host van de builder vraagt [QEMU op die host](builder/architectures.html) |
| `python` | De python van het image, van 3.11 tot 3.15; 3.15 als hij ontbreekt |
| `ansible_core` | Een ansible-core-release (`2.22`) of -versie (`2.22.0`) die op die python draait; de nieuwste die dat doet als hij ontbreekt |
| `ansible_collections` | De collections, elk met zijn `name` (namespace.name), een optionele `version`, de nieuwste als die ontbreekt, en een optionele `source`, de Galaxy-server waar hij vandaan komt. Wat elke collection zelf nodig heeft, zijn `requirements.txt` en `bindep.txt` (of zijn `meta/execution-environment.yml`), wordt ermee geïnstalleerd, zoals ansible-builder doet |
| `python_packages` | Python-pakketten, als regels van een `requirements.txt`; een regel die met `-` begint, een optie zoals `-r` of `--index-url`, wordt geweigerd |
| `os_packages` | Pakketten van Debian 13 (trixie) |
| `registry` | `name`: een registry uit [Verbindingen > Registries](../registries.html), met haar adres, haar TLS-controle en haar login; `path`: het pad van het image daarin, zijn naam als het ontbreekt; `tag`: `app`, de release van de app (`7.9.0`), zodat een nieuwe build elke upgrade volgt, of een eigen tag |
| `sbom` | Pusht een software bill of materials met het image mee; aan als de sleutel ontbreekt, `false` voor geen |
| `sign` | `credential`: een referentie van het type **Ondertekeningssleutel**, waarmee de builder het image ondertekent met cosign 3; controleer het met `cosign verify --key <public key>` van cosign 3 (cosign 2 leest zijn handtekeningen niet) |

Het Dockerfile, `ansible.cfg` en de requirements-bestanden worden bij elke build opnieuw geschreven, uit de definitie en de release van de app, dus ze raken in de repository nooit verouderd. Het tabblad **Bestanden** toont ze zoals de builder ze krijgt.

---

## De sectie Uitvoeringsomgevingen

De sectie heeft de bestandsverkenner en de editor van de Designer, zoals de andere secties. De verkenner toont elke definitie, met **Nieuwe uitvoeringsomgeving** in de kop. Het tabblad **Visueel** toont het **Basis-image** waarop de uitvoeringsomgeving wordt gebouwd, het tabblad **YAML** heeft de knoppen van de teksteditor, en **Valideren** controleert de geopende YAML. **Importeren** in de werkbalk voegt de definities van een YAML-bestand toe. De geschiedenis van een uitvoeringsomgeving is de git-geschiedenis van haar bestand, waarbij elke versie haar item toont (zie [De Designer](../designer/)).

Twee [rolinstellingen](../repositories/role-options.html) zeggen wie ze mag wijzigen en bouwen: `allowRteDesign`, standaard aan, bewerkt de definities, en `allowRteBuild`, standaard alleen voor een admin, bouwt ze. Zonder de eerste is de sectie alleen-lezen.
