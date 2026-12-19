---
layout: default
title: Zatwierdzenia
parent: Twój profil
nav_order: 6
translated_from: 6f23763aa676f77549aa2eff602909b856ad7196
---

# Zatwierdzenia
{: .no_toc }

Przekaż swoje zatwierdzenia innemu użytkownikowi podczas nieobecności
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Co robi delegacja

Od 7.12.0 delegacja przekazuje twoje zatwierdzenia innemu użytkownikowi na pewien czas, na przykład na urlop.

Od pierwszego do ostatniego dnia, oba włącznie, w strefie czasowej aplikacji (**Ustawienia > Wygląd > Wartości domyślne**), twój delegat zatwierdza lub odrzuca za ciebie na każdym etapie zatwierdzenia, który cię wskazuje: przez jedną z twoich ról, jedną z twoich grup lub twojego użytkownika. Głosy zadania mówią, kto głosował i za kogo, `approved by john, for ldap/maria`, a ty liczysz się raz w kworum etapu, niezależnie od tego, kto głosuje. Zobacz [Delegacja](../forms/approval.html#delegation) na stronie zatwierdzenia.

- Twój delegat nigdy nie głosuje za ciebie przy zadaniu, które sam uruchomiłeś, chyba że zatwierdzenie ustawia `allowSelf`.
- Twój delegat nie może przekazać dalej tego, co mu delegowałeś, a delegacja nie działa, dopóki któreś z was jest zablokowane.
- Twoje grupy to grupy z twojego ostatniego logowania: użytkownik katalogu, który nigdy się nie zalogował, nie ma jeszcze żadnych.

---

## Twoje delegacje

**Profil > Zatwierdzenia** pokazuje twoje delegacje, z użytkownikiem, pierwszym i ostatnim dniem oraz komentarzem. **Nowa delegacja**, w wierszu tytułu, otwiera okno dialogowe:

| Pole | Co przyjmuje |
|---|---|
| **Deleguj do** | Użytkownika, jako `<type>/<username>`: `ldap/john`, `entraid/anna` lub samą nazwę dla użytkownika lokalnego |
| **Początek**, **Koniec** | Pierwszy i ostatni dzień |
| **Komentarz** | Opcjonalnie, np. powód |

Delegacja do samego siebie, taka, która kończy się przed początkiem, lub taka, która nakłada się na inną twoją, jest odrzucana. **Usuń delegację**, w menu wiersza, kończy ją. Delegacja przechowywana w repozytorium pokazuje zamiast tego kłódkę i zmienia się ją w jej plikach.

Poniżej **Delegowane do mnie** pokazuje delegacje, które dali ci inni, tylko do odczytu.

---

## Kto może delegować

Każdy użytkownik może, chyba że jedna z jego ról wyłącza opcję roli `allowApprovalDelegation` (zobacz [Opcje ról](../repositories/roles.html#role-options)). Wtedy widok o tym mówi i nie oferuje **Nowa delegacja**.

---

## Wszystkie delegacje, w ustawieniach

**Ustawienia > Dostęp > Delegacje** pokazuje delegacje wszystkich użytkowników, dla admina. **Nowy** i **Edytuj** otwierają to samo okno, także z polem **Użytkownik**. Delegacja może też pochodzić z repozytorium z typem użycia **Delegacje**, z listy `controller_approval_delegations:` (zobacz [Konfiguracja w git](../repositories/config-as-code.html#approval-delegations)), lub z sekcji `approval_delegations:` seeda:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays
```

Każdy wpis jest rozpoznawany po swoim użytkowniku i pierwszym dniu.
