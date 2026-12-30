---
layout: default
title: "Uruchamianie formularza"
nav_order: 1
translated_from: 0e95028adc716756c6a7ec511ea412b657e9313e
---

# Uruchamianie formularza
{: .no_toc }

Znajdź formularz, wypełnij go i uruchom jego zadanie teraz lub później
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla każdego, kto używa formularzy: od strony formularzy do działającego zadania.

---

## Znajdź formularz

**Formularze** w nagłówku pokazuje wszystkie formularze, które możesz uruchomić. To, co widzisz, zależy od twoich [ról](profile/permissions.html), więc ktoś inny z zespołu może widzieć inne formularze.

![Strona formularzy](assets/screenshots/dashboard.jpg)

- **Kategorie**: menu po lewej grupuje formularze; **Wszystkie formularze** pokazuje je wszystkie.
- **Szukaj**: pole nad formularzami filtruje je według nazwy.
- **Ulubione**: od wersji 7.11.0 gwiazdka na formularzu lub **Ulubiony** na jego stronie dodaje go do ulubionych, a **Ulubione** pokazuje potem tylko te formularze. Masz je w każdej przeglądarce.
- **Kafelki** lub **Lista**: przełącza sposób wyświetlania formularzy.

Jeśli nie widzisz formularza, którego się spodziewasz, najczęściej chodzi o role: zobacz [Brak formularza na pulpicie](troubleshooting.html#a-form-is-missing-from-the-dashboard).

---

## Wypełnij go

Otwórz formularz i wypełnij jego pola. Pole może zależeć od innego: lista może wypełnić się sama, gdy wybierzesz wartość nad nią, a pole może pojawiać się lub znikać w trakcie wypełniania.

![Formularz](assets/screenshots/form.jpg)

- **Wymagane pola** muszą mieć wartość, a wartość, która narusza regułę, jest oznaczana z podaniem przyczyny.
- **Strony**: [kreator](forms/wizard.html) pyta o pola krok po kroku.
- **Szukaj** nad polami podświetla pola, których nazwa zawiera wpisany tekst; **Enter** przechodzi do następnego.
- **Wczytaj z zapisanych** nad polami, gdy pozwala na to twoja rola, wypełnia formularz [zapisanymi](jobs/stored-jobs.html) wcześniej wartościami.
- **Historia** pokazuje, ile zwykle trwa formularz, jak często kończy się sukcesem i jego ostatnie uruchomienia, od wersji 7.14.0 (zobacz [Historia formularza](jobs/actions.html#form-history)).
- **Extravars**, gdy pozwala na to twoja rola, pokazuje podgląd tego, co otrzyma zadanie.
- **Link z wartościami**: `/form/<name>?field=value` otwiera formularz z tym polem wypełnionym, zamiast jego wartości domyślnej. Kilka łączy się znakiem `&`, a pole, które przyjmuje kilka wartości, się powtarza: `?env=dev&env=test`.
- **Panel ostrzeżeń**: pomarańczowy trójkąt nad polami pokazuje, że formularz ma problem, na przykład zapytanie, które się nie powiodło, lub odwołanie do nieznanego pola; kliknij go, aby przeczytać ostrzeżenia.
- **Przyciski debugowania**, z [opcją roli](repositories/role-options.html) `showDebugButtons`: lupa nad polami pokazuje ukryte pola, ta obok pola jego wyrażenie, a oko jego surową wartość.

---

## Uruchom go

**Wyślij** uruchamia zadanie. Strzałka obok zawiera pozostałe możliwości, każda widoczna, gdy pozwala na nią twoja rola:

| Wybór | Co się dzieje |
|---|---|
| **Wyślij** | Zadanie uruchamia się teraz |
| **Uruchom później (jednorazowo)** | Zadanie działa raz, w wybranym dniu i o wybranej godzinie |
| **Harmonogram (cykliczny)** | Formularz działa wielokrotnie, według harmonogramu |
| **Zapisz** | Nic się nie uruchamia: wartości są zachowywane, aby później je wczytać |

Drugą i trzecią możliwość opisuje strona [Harmonogramy](jobs/schedules.html), a ostatnią strona [Zapisane zadania](jobs/stored-jobs.html).

---

## Po uruchomieniu

Wynik zadania pojawia się pod formularzem i jest śledzony do końca zadania. Możesz opuścić stronę: zadanie działa dalej i znajdziesz je w **Zadania**.

- **Czeka na zatwierdzenie**: najpierw ktoś musi się zgodzić, zobacz [Zatwierdzenia](profile/approvals.html).
- **Działa**: śledź jego wynik lub zatrzymaj je przez **Przerwij**, zobacz [Śledzenie zadania](jobs/following.html).
- **Zakończyło się**: **Zamknij wynik** wraca do formularza z jego wartościami. Od wersji 7.10.0 strzałka obok stanu ma menu, w którym możesz zaplanować uruchomienie z tymi wartościami według harmonogramu, uruchomić je później lub je zapisać.
- **Nie powiodło się**: przeczytaj wynik, a potem [uruchom je ponownie](jobs/actions.html#relaunch-a-job), gdy pozwala na to twoja rola.

Co serwer sprawdza przy uruchomieniu i jakie są inne sposoby uruchomienia zadania, opisano w [Uruchamianie zadania](jobs/actions.html#launch-a-job).
