---
layout: default
title: Zatwierdzenia
parent: Twój profil
nav_order: 6
translated_from: ee21a50a3e8e328c74d2ed11236047ca0b9ab300
---

# Zatwierdzenia
{: .no_toc }

Twoje zatwierdzenia dla użytkownika, grupy lub roli, gdy cię nie ma
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Co robi delegacja

Od 7.12.0 delegacja przekazuje twoje zatwierdzenia komuś innemu na jakiś czas, na przykład na urlop. Trafia do jednego z trzech:

- **Użytkownik**: ten użytkownik głosuje za ciebie.
- **Grupa**: każdy członek grupy głosuje za ciebie.
- **Rola**: każdy z tą rolą głosuje za ciebie.

Od pierwszego do ostatniego dnia, oba włącznie, w strefie czasowej aplikacji (**Ustawienia > Wygląd > Wartości domyślne**), twój delegat zatwierdza lub odrzuca za ciebie na każdym etapie zatwierdzenia, który cię wskazuje: przez jedną z twoich ról, jedną z twoich grup lub twojego użytkownika. Zobacz [Delegacja](../forms/approval.html#delegation) na stronie zatwierdzenia.

- Grupa lub rola jest sprawdzana w chwili głosowania: kto wtedy do niej należy, może głosować za ciebie.
- Liczysz się raz w kworum etapu, ktokolwiek za ciebie głosuje.
- Głosy joba mówią, kto głosował i za kogo: `approved by john, for ldap/maria`.
- Przez grupę lub rolę mówią też, przez którą: `approved by john (ldap/DBAs), for ldap/maria`.
- Twój delegat nigdy nie głosuje za ciebie przy zadaniu, które sam uruchomiłeś, chyba że zatwierdzenie ustawia `allowSelf`.
- Twój delegat nie może przekazać dalej tego, co mu delegowałeś, a delegacja nie działa, dopóki któreś z was jest zablokowane.
- Twoje grupy to grupy z twojego ostatniego logowania: użytkownik katalogu, który nigdy się nie zalogował, nie ma jeszcze żadnych.

---

## Widok

Od 7.12.0 **Profil > Zatwierdzenia** ma dwie karty, każda to tabela z liczbą obok nazwy:

- **Moje delegacje** (`/profile/approvals`): delegacje, które dałeś, z **Delegowano do**, pierwszym i ostatnim dniem oraz komentarzem.
- **Delegowane do mnie** (`/profile/approvals/to-me`): delegacje, które do ciebie trafiają, z **Delegujący**, tylko do odczytu.

**Delegowane do mnie** pokazuje te dane ci z imienia i te, które trafiają do ciebie przez jedną z twoich grup lub ról. Jej kolumna **Delegowano do** pokazuje, która. Każda karta ma zwykłe wyszukiwanie, **Kolumny** i **Eksportuj CSV** w wierszu tytułu.

---

## Nowa delegacja

**Nowa delegacja**, w wierszu tytułu **Moje delegacje**, otwiera okno dialogowe. Jego pierwsze pole, **Deleguj do**, wybiera rodzaj: **Użytkownik**, **Grupa** lub **Rola**. Pole pod nim podąża za wyborem:

- **Użytkownik**: `ldap/maria`. Kto zatwierdza za Ciebie, jako typ/nazwa; sama nazwa jest lokalna.
- **Grupa**: `ldap/DBAs`. Każdy członek grupy może zatwierdzać za Ciebie.
- **Rola**: `dba`. Każdy z tą rolą może zatwierdzać za Ciebie.

Podczas pisania podpowiada twoje własne grupy i role, a także wszystkich użytkowników, grupy i role, gdy możesz je widzieć w ustawieniach. Nieznana nazwa i tak jest przyjmowana, na przykład użytkownik katalogu, który jeszcze się nie zalogował.

Potem **Początek** i **Koniec**, pierwszy i ostatni dzień, oraz opcjonalny **Komentarz**, na przykład powód.

- Delegacja do samego siebie, taka, która kończy się przed początkiem, lub taka, która nakłada się na inną twoją, jest odrzucana.
- **Usuń delegację**, w menu wiersza, kończy ją.
- Delegacja przechowywana w repozytorium pokazuje zamiast tego kłódkę i zmienia się ją w jej plikach.

---

## Kto może delegować

Każdy użytkownik może, chyba że jedna z jego ról wyłącza opcję roli `allowApprovalDelegation` (zobacz [Opcje ról](../repositories/roles.html#role-options)). Wtedy widok o tym mówi i nie oferuje **Nowa delegacja**.

---

## Wszystkie delegacje, w ustawieniach

**Ustawienia > Dostęp > Delegacje** pokazuje delegacje wszystkich użytkowników, dla admina, z ikoną użytkownika, grupy lub roli przed każdym delegatem. **Nowy** i **Edytuj** otwierają to samo okno, także z polem **Użytkownik**. Delegacja może też pochodzić z repozytorium z typem użycia **Delegacje**, z listy `controller_approval_delegations:` (zobacz [Konfiguracja w git](../repositories/config-as-code.html#approval-delegations)), lub z sekcji `approval_delegations:` seeda:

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

`delegate_type` to `user`, `group` lub `role`, `user`, gdy go brak, i mówi, co nazywa `delegate_to`.

Każdy wpis jest rozpoznawany po swoim użytkowniku i pierwszym dniu.
