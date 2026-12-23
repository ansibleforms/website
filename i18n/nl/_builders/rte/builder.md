---
layout: default
title: "AnsibleForms-builder"
nav_order: 1
has_children: true
has_toc: false
translated_from: 684ff8237c7efdac3c9cbbac6a0586f60816a259
---

# AnsibleForms-builder
{: .no_toc }

Draai de builder die de uitvoeringsomgevingen van de Designer bouwt
{: .fs-6 .fw-300 }

---

## Wat het is

De AnsibleForms-builder is een klein product op zich, [ansibleforms/builder](https://github.com/ansibleforms/builder), uitgebracht met elke release van AnsibleForms in dezelfde versie. Je voegt hem toe zoals een runner, onder **Instellingen > Verbindingen > Builders**, en hij maakt met zijn naam en token verbinding met de controller. Als iemand een uitvoeringsomgeving bouwt, schrijft de controller haar Dockerfile en geeft de build aan een builder die online is, met de aanmelding van de registry en de ondertekeningssleutel verzegeld voor die builder. De builder bouwt zijn image met BuildKit, pusht het, ondertekent het als dat gevraagd wordt, en stuurt het log van de build terug als een job op de pagina **Jobs**.

Hij pusht naar de registry die de uitvoeringsomgeving noemt, een van [Verbindingen > Registries](../registries.html), met het adres van die registry en de aanmelding van haar referentie. Met de **TLS-controle** van de registry uit pusht en ondertekent hij zonder het certificaat van de registry te controleren, voor een zelfondertekend certificaat.

Een builder vraagt een controller met uitvoeringsomgevingen, AnsibleForms 7.9.0 of later. Hij leest nooit de database of de repositories van de controller, en draait geen playbook.

---

## In deze sectie

Elk onderwerp heeft een eigen pagina:

| Pagina | Wat er aan bod komt |
|---|---|
| <span id="installing-it"></span><span id="joining-the-controller"></span>[Installeren en aansluiten](builder/installing.html) | Drie manieren om een builder te installeren, en drie manieren om hem toe te laten |
| <span id="docker"></span><span id="docker-compose"></span><span id="podman"></span>[Docker en Podman](builder/docker.html) | De builder draaien met Docker, Docker Compose of Podman |
| <span id="kubernetes"></span>[Kubernetes](builder/kubernetes.html) | De builder in een cluster draaien, met de Helm-chart |
| <span id="amd64-and-arm64"></span>[amd64 en arm64](builder/architectures.html) | Images voor beide architecturen bouwen vanaf één host |
| <span id="settings"></span>[Instellingen](builder/settings.html) | De omgevingsvariabelen van de builder, en parallelle builds |
| <span id="troubleshooting"></span>[Problemen oplossen](builder/troubleshooting.html) | Wat de berichten van de builder betekenen, en wat je controleert |
