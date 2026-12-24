---
layout: default
title: "Delegowanie zatwierdzeń"
parent: "Zatwierdzenia"
nav_order: 2
translated_from: 167ffb453463f024205ddb945cf7cce6af2c0a27
---

# Delegowanie zatwierdzeń
{: .no_toc }

Pozwól komuś innemu zatwierdzać za ciebie, gdy cię nie ma
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla każdego, kto zatwierdza zadania: co może robić delegat i jak go wskazać.

---

## Co robi delegacja

Od 7.12.0 delegacja przekazuje twoje zatwierdzenia komuś innemu na jakiś czas, na przykład na urlop. Trafia do jednego z trzech:

- **Użytkownik**: ten użytkownik głosuje za ciebie.
- **Grupa**: każdy członek grupy głosuje za ciebie.
- **Rola**: każdy z tą rolą głosuje za ciebie.

Od pierwszego do ostatniego dnia, oba włącznie, w strefie czasowej aplikacji (**Ustawienia > Wygląd > Wartości domyślne**), twój delegat zatwierdza lub odrzuca za ciebie na każdym etapie zatwierdzenia, który cię wskazuje: przez jedną z twoich ról, jedną z twoich grup lub twojego użytkownika. Zobacz [Delegacja](../../forms/approval.html#delegation) na stronie zatwierdzenia.

- Grupa lub rola jest sprawdzana w chwili głosowania: kto wtedy do niej należy, może głosować za ciebie.
- Liczysz się raz w kworum etapu, ktokolwiek za ciebie głosuje.
- Głosy joba mówią, kto głosował i za kogo: `approved by john, for ldap/maria`.
- Przez grupę lub rolę mówią też, przez którą: `approved by john (ldap/DBAs), for ldap/maria`.
- Twój delegat nigdy nie zatwierdza za ciebie zadania, które sam uruchomiłeś, chyba że zatwierdzenie ustawia `allowSelf`, ale może je odrzucić.
- Twój delegat nie może przekazać dalej tego, co mu delegowałeś, a delegacja nie działa, dopóki któreś z was jest zablokowane.
- Dzwonek i **Zadania > Oczekuje na zatwierdzenie** pokazują twojemu delegatowi zadania, które czekają na ciebie. Wiadomość nadal trafia tylko na adresy i kanały wskazane w formularzu, więc powiadom swojego delegata albo użyj wspólnego kanału.
- Twój delegat może też głosować ze Slacka: głos liczy się tam za ciebie tak samo jak w aplikacji.
- Grupy to grupy z ostatniego logowania: użytkownik zewnętrzny (LDAP lub SSO), który nigdy się nie zalogował, nie ma jeszcze żadnych.

---

## Widok Zatwierdzenia

Od 7.12.0 **Profil > Zatwierdzenia** ma dwie karty, każda to tabela z liczbą obok nazwy:

- **Moje delegacje** (`/profile/approvals`): delegacje, które dałeś, z **Delegowano do**, pierwszym i ostatnim dniem oraz komentarzem.
- **Delegowane do mnie** (`/profile/approvals/to-me`): delegacje, które do ciebie trafiają, z **Delegujący**, tylko do odczytu.

**Delegowane do mnie** pokazuje te dane ci z imienia i te, które trafiają do ciebie przez jedną z twoich grup lub ról. Jej kolumna **Delegowano do** pokazuje, która. Każda karta ma zwykłe wyszukiwanie, **Kolumny** i **Eksportuj CSV** w wierszu tytułu.

---

## Nowa delegacja

**Nowa delegacja**, w wierszu tytułu **Moje delegacje**, otwiera okno dialogowe. Jego pierwsze pole, **Deleguj do**, wybiera rodzaj: **Użytkownik**, **Grupa** lub **Rola**. Pole pod nim podąża za wyborem:

- **Użytkownik**: `ldap/maria`. Kto zatwierdza za ciebie, jako typ/nazwa; sama nazwa jest lokalna.
- **Grupa**: `ldap/DBAs`. Każdy członek grupy może zatwierdzać za ciebie.
- **Rola**: `dba`. Każdy z tą rolą może zatwierdzać za ciebie.

Rolę wybiera się z listy wszystkich ról aplikacji. Użytkownika lub grupę się wpisuje: widok podpowiada twoje własne grupy, a także wszystkich użytkowników i wszystkie grupy, gdy możesz je widzieć w ustawieniach. Nieznana nazwa i tak jest przyjmowana, na przykład użytkownik zewnętrzny (LDAP lub SSO), który jeszcze się nie zalogował.

Potem **Początek** i **Koniec**, pierwszy i ostatni dzień, oraz opcjonalny **Komentarz**, na przykład powód.

- Delegacja do samego siebie, taka, która kończy się przed początkiem, lub taka, która nakłada się na inną twoją, jest odrzucana.
- **Usuń delegację**, w menu wiersza, kończy ją.
- Delegacja przechowywana w repozytorium lub w config seedzie pokazuje zamiast tego kłódkę i zmienia się ją tam.
- Delegacja, która się zakończyła, nie jest już wymieniana.
- Przy wyłączonej [opcji roli](../../repositories/role-options.html) `allowApprovalDelegation` nie możesz delegować, a delegacje, które już utworzyłeś, przestają się liczyć.
