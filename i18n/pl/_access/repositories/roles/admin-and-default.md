---
layout: default
title: "Role admin i default"
parent: "Role"
nav_order: 2
translated_from: 4883dd859e8747ec73cb9744254e9de5de555c0a
---

# Role admin i default
{: .no_toc }

Dwie role, które istnieją zawsze
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla adminów: kto ma wszystko i co dostaje każdy.

Każdy zestaw ról ma rolę `admin` i rolę `default`, a strona ról pokazuje obie jako **Wymagane**: zapis bez którejkolwiek jest odrzucany.

---

## Rola admin

Członkowie roli `admin` są administratorami: każdy formularz, projektant, ustawienia i użytkownicy. Rola o innej nazwie także czyni swoich członków administratorami dzięki [opcji `admin`](../role-options.html), więc zespół zachowuje własne nazewnictwo (`platformAdmins`, `infra_admins`). Gdy ról w ogóle nie da się odczytać, członkowie `local/admins` nadal dostają rolę `admin`, by móc się zalogować i je naprawić.

---

## Rola default

Każdy zalogowany użytkownik ma rolę `default`, więc formularz z `roles: [default]` jest dostępny dla każdego, kto może się zalogować. Nie ma dostępu anonimowego: nikt nie dostaje tej roli bez zalogowania. Nie wskazuje grup ani użytkowników, bo i tak obowiązuje wszystkich, nie może też ustawiać opcji `admin` ani ograniczać poświadczeń, magazynów sekretów czy runnerów. Jej `options` są wartościami domyślnymi dla wszystkich, jak opisano w [Opcje ról](../role-options.html).

---

## Jej dawna nazwa, public

Przed wersją 7.0.0 `default` nazywała się `public`, a stara nazwa nadal działa:

- **W formularzu** `roles: [public]` nadal pasuje do każdego użytkownika, więc formularze w repozytoriach nie wymagają zmian.
- **W konfiguracji bazowej** rola o nazwie `public` jest przy wczytywaniu przemianowywana na `default`, po utworzeniu kopii zapasowej.
- **W pliku ról**: w pliku lokalnego folderu nazwa jest zmieniana w samym pliku. Rola w repozytorium jest podawana jako `default`, z ostrzeżeniem w dzienniku, dopóki nie zmienisz jej nazwy w git.
- **W szablonie ytt** rola jest przemianowywana tylko w tym, co szablon generuje, z ostrzeżeniem; 8.0 odrzuci tam `public`.

Zestaw ról z rolą `default` i rolą `public` jednocześnie jest odrzucany, bo to ta sama rola.
