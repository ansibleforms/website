---
layout: default
title: "Pojęcia"
nav_order: 3
translated_from: 47a680671c91cc1711e72bcf90416e2d6573f5e9
---

# Pojęcia
{: .no_toc }

Terminy używane w tej dokumentacji, każdy z linkiem do swojej strony
{: .fs-6 .fw-300 }

---

## Słowniczek

Pojęcia w porządku alfabetycznym:

| Termin | Znaczenie |
|---|---|
| **[Runner AnsibleForms](rte/runner/)** | Runner, który uruchamia playbooki i workflow, w aplikacji typu **AnsibleForms**; uruchamia każde zadanie we własnym kontenerze lub podzie |
| **[Punkt zatwierdzenia](forms/approval.html)** | Pauza w zadaniu, dopóki nie zatwierdzi go wystarczająca liczba zatwierdzających lub nie odrzuci go jeden z nich |
| **[Builder](rte/builder.html)** | Usługa, która buduje środowiska wykonawcze zdefiniowane w Projektancie i wypycha ich obrazy do rejestru; nie uruchamia zadań |
| **[Kategoria](repositories/categories.html)** | Grupa w drzewie formularzy wyświetlanym na stronie Formularze, trzymana pod `controller_categories:` |
| **[Config seed](seed/)** | Plik YAML (`CONFIG_SEED_PATH`), który deklaruje obiekty administracyjne, na przykład runnery i poświadczenia |
| **[Konfiguracja w git](repositories/config-as-code.html)** | Konfiguracja jako kod: ustawienia, dostęp i połączenia trzymane w repozytorium git, odczytywane i zapisywane w obu kierunkach |
| **[Stała](repositories/constants.html)** | Wartość, którą każdy formularz może wskazać w placeholderze, `$(NAME)`, trzymana pod `controller_constants:` |
| **[Kontroler](how-it-works.html#architecture)** | Serwer AnsibleForms: interfejs WWW, API i stojąca za nimi baza danych; każde zadanie przekazuje runnerowi i sam nie uruchamia żadnego playbooka |
| **[Poświadczenie](credentials.html)** | Zapisane dane logowania, zaszyfrowane kluczem `ENCRYPTION_SECRET`: użytkownik i hasło (oraz host, port, baza danych), a od wersji 7.3.0 także adres i sekrety usługi, na przykład katalogu LDAP, dostawcy SSO, runnera lub HashiCorp Vault |
| **[Projektant](designer/)** | Edytor w przeglądarce dla kategorii, stałych, formularzy, playbooków, inwentarzy, plików zmiennych, workflow i środowisk wykonawczych, z którego korzysta jedna osoba naraz |
| **[Środowisko wykonawcze](runtime-environments.html)** | W skrócie EE: obraz, w którym działa zadanie, z pythonem, ansible-core i kolekcjami (`ansibleforms-rte-full` lub własny) |
| **[Wyrażenie](expressions/)** | JavaScript, który oblicza wartość pola, w przeglądarce (`runLocal: true`) lub na serwerze |
| **[Extravars](formfields/)** | Zmienne wysyłane do playbooka lub szablonu, budowane z wartości pól |
| **[Formularz](forms/)** | Definicja YAML, która zbiera dane wejściowe i uruchamia playbook, szablon lub workflow |
| **[Pole formularza](formfields/)** | Jedno pole wejściowe formularza, na przykład `text`, `enum` lub `checkbox`; jego wartość staje się extravar |
| **[Zadanie](jobs/)** | Jedno uruchomienie formularza, z jego stanem, extravars i wynikiem, przechowywane w historii zadań |
| **[Token dołączenia](runners/list.html#join-tokens)** | Token (`afj_...`), który od razu zatwierdza nowy runner lub builder, bez czekania na admina |
| **[Weryfikacja uruchomienia](launch-validation/)** | Własna kontrola uruchomienia po stronie serwera, jego reguł i extravars, niezależnie od tego, kto je wysyła |
| **[Runner Node](rte/run.html)** | Pierwszy runner AnsibleForms, serwer uruchomiony z `AF_ROLE=rte`, który uruchamia każdy playbook wewnątrz własnego kontenera; przestarzały, do usunięcia w 8.0 |
| **[Kanał powiadomień](notification-channels.html)** | Serwer pocztowy, kanał Slacka lub Teams, czat Telegrama albo webhook, do którego trafiają powiadomienia i prośby o zatwierdzenie |
| **[Folder trwały](customization/paths.html)** | Folder z plikami, które AnsibleForms musi zachować między restartami i aktualizacjami |
| **[Symbol zastępczy](expressions/placeholders.html)** | Odwołanie zapisane jako `$(name)`, zastępowane wartością innego pola, stałej lub bieżącego użytkownika |
| **[Rejestr](registries.html)** | Rejestr kontenerów, do którego obrazy środowisk wykonawczych są wypychane i z którego są pobierane |
| **[Repozytorium](repositories/)** | Zdalne repozytorium git, które AnsibleForms klonuje i aktualizuje, dla formularzy, playbooków lub ustawień wskazanych przez jego typy zastosowania |
| **[Rola](repositories/roles.html)** | Zbiór użytkowników i grup; formularz wymienia role, które mogą go widzieć i uruchamiać, `default` oznacza wszystkich |
| **[Opcja roli](repositories/role-options.html)** | Przełącznik roli, który pozwala jej członkom używać funkcji, na przykład `showDesigner` lub `allowJobRelaunch` |
| **[Runner](runners.html)** | Miejsce, w którym działa zadanie, dodawane w **Połączenia > Runnery**: runner AnsibleForms dla playbooków albo AWX, AAP, Ascender, Semaphore, Rundeck lub Jenkins dla szablonów i jobów. Formularz wybiera go przez `runner:` albo działa na domyślnym runnerze swojego typu |
| **[Harmonogram](jobs/schedules.html)** | Formularz ustawiony do późniejszego uruchomienia, raz o wybranej porze lub cyklicznie |
| **[Magazyn sekretów](secret-stores/)** | Połączenie z HashiCorp Vault lub CyberArk, które dostarcza użytkownika i hasło poświadczenia |
| **[Podformularz](forms/subform.html)** | Zestaw pól wielokrotnego użytku, który opisuje wiersze pola `list` lub obiekt pola `yaml` |
| **[Worker](production/scaling.html#roles)** | Praca kontrolera w tle, na przykład harmonogramy, kopie zapasowe i synchronizacje repozytoriów; osobny proces, gdy jest kilka węzłów kontrolera |
| **[Workflow](workflows/)** | Graf playbooków, zatwierdzeń i innych workflow połączonych przy sukcesie, przy błędzie lub zawsze, w składni AWX |
{: .terms }
