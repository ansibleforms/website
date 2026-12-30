---
layout: default
title: "Authenticatie"
parent: "Git-repositories"
nav_order: 2
translated_from: a1ad1cbd59ce3e2f12d5366c3db495e9e07c5da2
---

# Authenticatie
{: .no_toc }

HTTPS met een token, SSH met de gegenereerde sleutel, en eigen git-commando's
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Authenticatie

Hoe AnsibleForms zich authenticeert, hangt af van de vorm van de **Uri**.

### HTTPS met een token

Kies voor een private HTTPS-remote een **Referentie** met een personal access token of een wachtwoord, de gebruiker optioneel. Vanaf 7.6.0 heeft een Git-referentie die zich met een **Token** aanmeldt geen gebruiker: git stuurt dan de gebruiker `oauth2`, wat GitHub, GitLab en Azure DevOps aanvaarden.

Vanaf 7.3.0 meldt git zich aan via `GIT_ASKPASS`: de gebruiker en het token gaan naar elk git-commando dat met de server praat, nooit in de URL, dus ze blijven niet in `.git/config` van de clone staan en een gewijzigd token wordt bij de volgende pull of push gebruikt. Het token heeft leestoegang nodig om te pullen, en schrijftoegang om te pushen. Een openbare remote heeft geen referentie nodig.

Tot en met 7.2.0 werden beide in de URL gezet, als `https://<user>:<token>@git.example.com/team/forms.git`. Een clone die toen is gemaakt, houdt die URL tot zijn volgende pull of push, die zijn remote terugzet naar de eigen **Uri** van de repository.

### SSH met de gegenereerde sleutel

Voor een SSH-remote authenticeert AnsibleForms zich met een eigen sleutelpaar, dat het bij de eerste start genereert.

1. Open **Instellingen > Systeem > SSH** (**Instellingen > Verbindingen > SSH** tot en met 7.13), op het tabblad **Sleutel**, en kopieer de **Publieke sleutel**.
2. Voeg hem toe op de git-server, als deploy key van de repository (met schrijftoegang als je pusht), of bij een gebruiker met toegang.
3. Voeg de repository toe met een SSH-**Uri**, bijvoorbeeld `git@git.example.com:team/forms.git`, en kies geen referentie.

Het sleutelpaar staat in `.ssh/id_rsa` onder [`HOME_PATH`](../customization/paths.html#env_HOME_PATH), dus houd die map op persistente opslag, anders verandert de sleutel wanneer de container opnieuw wordt aangemaakt.

Om een andere sleutel te gebruiken, plak je die op hetzelfde tabblad in **Privésleutel** en klik je op **Opslaan**. Hij vervangt de huidige, die niet kan worden teruggelezen, en zijn publieke sleutel wordt eruit gemaakt: voeg die toe op de git-servers. Vanaf 7.14.0 wordt een onbruikbare sleutel, ongeldig, afgekapt of met een wachtwoordzin, geweigerd en blijft de gebruikte staan; een [config seed](../seed/) die er een aanlevert, stopt de start. Tot en met 7.13 verving die de werkende sleutel.

Bij een clone met een Uri van de vorm `user@host:path` voert AnsibleForms eerst `ssh-keyscan` uit op de host en voegt het de sleutel toe aan de known hosts. Voeg voor andere remotes de host toe op het tabblad **Known hosts** van dezelfde pagina **SSH**, vóór de eerste clone.

### Eigen git-commando's

De commando's voor clone, pull en push kunnen worden vervangen, bijvoorbeeld om git-opties toe te voegen, met drie instellingen.

| Instelling | Standaard | Wat AnsibleForms toevoegt |
|---|---|---|
| [`GIT_CLONE_COMMAND`](../customization/configuration.html#env_GIT_CLONE_COMMAND) | `git clone` | `-b <branch>`, `--verbose`, de Uri en de naam |
| [`GIT_PULL_COMMAND`](../customization/configuration.html#env_GIT_PULL_COMMAND) | `git pull` | `--verbose` |
| [`GIT_PUSH_COMMAND`](../customization/configuration.html#env_GIT_PUSH_COMMAND) | `git push` | `-u origin HEAD` |

Vanaf 7.3.0 draaien deze commando's zonder shell: aanhalingstekens werken, maar een shell-operator zoals `;`, `|`, `&&` of `>` wordt geweigerd.
