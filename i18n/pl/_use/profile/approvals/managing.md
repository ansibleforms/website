---
layout: default
title: "Zarządzanie delegacjami"
parent: "Zatwierdzenia"
nav_order: 3
translated_from: b6a61579849e54a912aabcead639f8cedcee1329
---

# Zarządzanie delegacjami
{: .no_toc }

Kto może delegować i delegacje wszystkich użytkowników
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: opcja roli, lista w ustawieniach i delegacje przechowywane w plikach.

---

## Kto może delegować

Każdy użytkownik może, chyba że jedna z jego ról wyłącza opcję roli `allowApprovalDelegation` (zobacz [Opcje ról](../../repositories/role-options.html)). Wtedy widok o tym mówi i nie oferuje **Nowa delegacja**.

---

## Wszystkie delegacje, w ustawieniach

**Ustawienia > Dostęp > Delegacje** pokazuje delegacje wszystkich użytkowników, dla osób z opcją roli `showSettings` lub, od wersji 7.13.0, `showAccessSettings`, z ikoną użytkownika, grupy lub roli przed każdym delegatem. **Dodaj delegację** i **Edytuj** otwierają to samo okno, także z polem **Użytkownik**. Delegacja może też pochodzić z repozytorium z typem zastosowania **Delegacje**, z listy `controller_approval_delegations:` (zobacz [Konfiguracja jako kod](../../repositories/config-types.html#approval-delegations)), lub z sekcji `approval_delegations:` config seeda:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays

  - user: ldap/tom
    delegate_type: group
    delegate_to: ldap/DBAs
    start: 2027-02-01
    end: 2027-02-14
```

`delegate_type` to `user`, `group` lub `role`, `user`, gdy go brak, i mówi, co nazywa `delegate_to`. Każdy wpis jest odnajdywany po użytkowniku i pierwszym dniu.
