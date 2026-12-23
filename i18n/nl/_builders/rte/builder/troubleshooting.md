---
layout: default
title: "Problemen oplossen"
parent: "AnsibleForms-builder"
nav_order: 6
translated_from: 9d17a2672db9f0bc5f2d01b436c45924c206af56
---

# Problemen oplossen
{: .no_toc }

Wat de berichten van de builder betekenen, en wat je controleert
{: .fs-6 .fw-300 }

---

Voor beheerders van wie de builder niet start, niet aansluit of niet pusht.

Het log van de builder zegt waarom hij niet kan starten of aansluiten; de eigen fouten van een build staan in het log van zijn job.

| Wat je ziet | Wat je controleert |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Draai hem met de twee beveiligingsopties, of zet `BUILDKIT_HOST`. Voeg onder rootless Podman `--user 0 --privileged` toe |
| `violates PodSecurity`, er start geen pod | Zijn namespace staat niet op het niveau **privileged**: label hem, of zet `builder.buildkitHost` |
| Een verbinding geweigerd met 401 | Zijn `RTE_NAME` of `RTE_TOKEN` is niet de naam van de builder en het token van zijn referentie, of het jointoken is op, verlopen of ingetrokken |
| Een verbinding geweigerd met 409 | Een runner, geen builder, heeft zijn naam: zet een andere `RTE_NAME` |
| `waiting for an admin to approve it` | Keur hem goed in **Instellingen > Verbindingen > Builders** |
| **Bouwen** zegt `No builder is online` | Start een builder, keur hem goed en zet hem aan onder **Instellingen > Verbindingen > Builders** |
| `cannot build linux/arm64`, of `linux/amd64` | De host heeft geen QEMU voor de andere architectuur: zie [amd64 en arm64](architectures.html) |
| Een build wacht met `Waiting for a free slot` | De builder draait zoveel builds als hij mag: verhoog **Max. gelijktijdige builds** op zijn tabblad **Instellingen**, of voeg een builder toe |
| Een push zegt `unauthorized` | De gebruiker, het wachtwoord of het token van de referentie van de registry: **Verbinding testen** op de registry controleert ze |
| Een push zegt `x509: certificate signed by unknown authority` | De registry heeft een zelfondertekend certificaat: zet haar **TLS-controle** uit |
| `server gave HTTP response to HTTPS client` | De registry antwoordt via gewone http: een registry wordt alleen via https bereikt |
| **Bouwen** zegt `The registry '<name>' is disabled` | De registry staat uit: zet haar aan onder **Verbindingen > Registries** |
| `the signing key does not open with its password` | Het wachtwoord van de referentie van de ondertekeningssleutel is niet dat van de sleutel; het image is gepusht, zonder handtekening |
