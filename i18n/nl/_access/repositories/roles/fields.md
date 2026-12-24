---
layout: default
title: "Velden van een rol"
parent: "Rollen"
nav_order: 3
translated_from: 62bc4bd4c867ab38c3896cfb6f93887bc5e82293
---

# Velden van een rol
{: .no_toc }

Alles wat een rol kan bevatten
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders die rollen met de hand schrijven, of willen weten wat een rol kan beperken.

---

## De velden

Elk item van `controller_roles:` heeft deze velden; een rol noemt minstens één groep of één gebruiker, de rol `default` uitgezonderd.

| Veld | Wat het bevat |
|---|---|
| `name` | De naam van de rol, uniek onder de rollen; een formulier noemt hem in zijn `roles` |
| `description` | Waarvoor de rol dient, getoond in de lijst van rollen |
| `groups` | De groepen waarvan de leden de rol krijgen, elk met zijn prefix: `local/operators`, `ldap/Domain Admins` |
| `users` | De gebruikers die de rol krijgen, elk met zijn prefix: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | Wat de gebruikers van de rol mogen doen, zie [Rolinstellingen](../role-options.html) |
| `credentials` | De referenties die de gebruikers van de rol mogen gebruiken, als reguliere expressies die de hele naam matchen (vanaf 7.0.0) |
| `secretStores` | De secret stores die de gebruikers van de rol inline mogen lezen, op naam (vanaf 7.0.0) |
| `runners` | De runners waarop de jobs van de rol mogen draaien, op naam (vanaf 7.0.0) |

De rol `default` neemt alleen `name`, `description` en `options` aan, zonder de instelling `admin`: een groep, een gebruiker of een beperking erin wordt geweigerd.

---

## Beperkingen op referenties, secret stores en runners

Een gebruiker van wie geen enkele rol `credentials` noemt, mag elke referentie gebruiken. Zodra een van zijn rollen ze noemt, mag hij gebruiken wat een van de rollen die ze noemen toestaat, en de rol `admin` is nooit beperkt; `__self__` is de eigen database van AnsibleForms. Een start die een referentie nodig heeft die de rollen niet toestaan, wordt geweigerd voordat de job wordt aangemaakt. Als de rollen `credentials` noemen maar geen `secretStores`, moet een inline gelezen geheim ook met `credentials` overeenkomen, met zijn hele verwijzing, zoals `vault:secret/myapp/.*`. `secretStores` en `runners` worden op dezelfde manier over de rollen gecombineerd: `runners` beperkt de `runner` van het formulier, of de standaardrunner als het er geen noemt.
