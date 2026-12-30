---
layout: default
title: "Opruimen"
parent: "Onderhoud"
nav_order: 2
translated_from: fe829832120835fcc845a0225bf68610920d2180
---

# Opruimen
{: .no_toc }

Jobs die door een herstart zijn afgebroken, en hoe lang afgeronde jobs bewaard blijven
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Verlaten jobs

Een lopende job wordt gevolgd door het AnsibleForms-proces dat hem startte. Stopt dat volgen, dan wordt de job gemarkeerd als `abandoned`:

* **Bij het opstarten** worden de jobs die dit proces vóór zijn herstart volgde, en de jobs van vóór 7 die door geen enkel proces worden gevolgd, als verlaten gemarkeerd als ze nog `running` zijn of worden afgebroken; het log toont `Abandoned <n> jobs`. Een workflowjob die op een van zijn goedkeuringen wacht, wordt ook gemarkeerd. Een job die op een AnsibleForms-runner draait, wordt niet aangeraakt: die gaat door zonder het proces dat hem startte.
* **Elke minuut** markeert de [systeemtaak](system-tasks.html) **Gestopte nodes vrijgeven** de jobs als verlaten die worden gevolgd door een ander AnsibleForms-proces, of door een runner in databasemodus, dat 2 minuten niet meer heeft geantwoord; het log toont `Abandoned <n> jobs followed by a node that stopped answering`. Een runner in een socketmodus krijgt [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) (standaard 60) om terug te komen, en een job waarmee hij niet terugkomt, wordt meteen verlaten. Een playbook dat [checkpoints](pausing.html#resuming-after-a-runner-restart) bijhield, wordt in plaats daarvan gepauzeerd.
* **Elk uur** markeert de systeemtaak **Verlaten jobs beëindigen** de jobs als verlaten die meer dan een dag geleden zijn gestart, nog `running` zijn en een dag lang geen uitvoer schreven. Een job die op een AnsibleForms-runner draait, blijft ook hier ongemoeid: die runner handelt zijn eigen jobs af wanneer hij herstart.

Vanaf 7.3.0 wordt een sjabloonjob op AWX, AAP of Ascender die door een herstart of een gestopt knooppunt is verlaten, weer opgepakt als hij in de afgelopen 24 uur is gestart: één AnsibleForms-proces neemt hem over, volgt hem opnieuw op de runner, en de job eindigt met wat daar echt is gebeurd. Jobs op de andere runners, playbooks, workflows en multistep-jobs blijven verlaten.

Vanaf 7.14.0 verstuurt een verlaten job de [melding](../notifications/jobs.html#when-it-is-sent) van het formulier voor `abandoned` of `any`, één keer, 10 minuten of meer nadat hij werd verlaten en alleen als hij dat dan nog is. Jobs die vóór de upgrade naar 7.14.0 werden verlaten, jobs die 30 dagen stil zijn en de verlaten jobs van een teruggezette back-up versturen er geen.

Een verlaten playbook kan gedeeltelijk zijn uitgevoerd. Controleer de beheerde hosts voordat je het herstart; zie [Een job toont de status abandoned](../troubleshooting.html#a-job-shows-the-status-abandoned).

---

## Bewaartermijn van jobs

Afgeronde jobs blijven zoveel dagen bewaard als de beheerder instelt in [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS). De nachtelijke systeemtaak **Oude jobs verwijderen** (om 2:30) verwijdert de afgeronde jobs, met hun uitvoer en stappen, die meer dan dat aantal dagen geleden zijn geëindigd. Ze verwijdert alleen jobs met status `success`, `failed`, `warning`, `aborted`, `rejected` of `abandoned`, dus lopende jobs en jobs die op goedkeuring wachten, blijven bewaard hoe oud ze ook zijn. De standaard is `90` sinds 7.6.0 (`0` daarvoor), en `0` bewaart elke job.

Vanaf 7.14.0 blijft ook de laatste geslaagde buildjob van elke [uitvoeringsomgeving](../rte/designer.html) bewaard, hoe oud hij ook is: hij bevat het image waarin de jobs van de omgeving draaien. Die job met de hand verwijderen wordt geweigerd zolang de omgeving bestaat: bouw haar eerst opnieuw. Haar eerdere en mislukte builds worden verwijderd zoals elke andere job. Tot en met 7.13 mislukten de formulieren van een omgeving zodra die job weg was; bouw zo'n omgeving nog één keer.

Deze tijden zijn de standaard: vanaf 7.8.0 wijzigt een beheerder ze op de pagina van de taak, onder **Jobs > Systeem**, en ziet daar elke run (zie [Systeemtaken](system-tasks.html)). Vanaf 7.9.0 kan **Oude jobs verwijderen** daar ook worden uitgeschakeld.
