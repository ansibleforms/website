---
layout: default
title: "Poczta"
parent: "Kanały"
nav_order: 1
translated_from: a49cc61a5d7bcb893b5236725a1d13ae0862dbd7
---

# Poczta
{: .no_toc }

Poczta przez serwer SMTP i domyślny serwer poczty
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Do czego służy

Kanał pocztowy to serwer poczty, przez który wysyła AnsibleForms: prośby o zatwierdzenie, o które prosi formularz, jego powiadomienia o zadaniach i własne maile aplikacji. Może to być serwer SMTP albo, od 7.6.0, Microsoft 365, opisany na stronie [Microsoft 365](microsoft-365.html). Możesz mieć ich kilka, na przykład po jednym na dział, a formularz wybiera jeden, wskazując go w `channels:`. Formularz, który nie wskazuje żadnego kanału pocztowego, wysyła maile przez kanał **domyślny**.

---

## Czego potrzebujesz najpierw

Adresu i portu serwera poczty, informacji, czy używa TLS, oraz konta, którym się loguje, jeśli jakieś jest. W AnsibleForms trafia to do poświadczenia: w [Połączenia > Poświadczenia](../credentials.html) utwórz poświadczenie **smtp** z polami **Serwer poczty**, **Port poczty**, **Używaj TLS** i loginem. Przekaźnik, który przyjmuje pocztę bez logowania, dostaje poświadczenie smtp z **Bez logowania**: tylko serwer, port i TLS, bez użytkownika i hasła.

---

## Dodawanie

W **Połączenia > Powiadomienia** wybierz **Dodaj kanał powiadomień**, nadaj mu nazwę, na przykład `mail-ops`, i wybierz typ **Poczta**. Następują dwa kroki:

- **Poświadczenia**: **Poświadczenie**, które utworzyłeś, czyli smtp, albo poświadczenie Microsoft Entra ID do wysyłania przez Microsoft 365. Z Entra ID pojawia się też **Wysyłaj przez**; zobacz [Microsoft 365](microsoft-365.html).
- **Nadawca**: pole **Nadawca**, adres, z którego według odbiorców przychodzi mail, na przykład `ansibleforms@example.com`.

Pierwszy kanał pocztowy staje się domyślnym.

---

## Domyślny kanał pocztowy

Domyślny jest zawsze jeden kanał pocztowy, oznaczony na liście pigułką **Domyślny**. **Ustaw jako domyślny** w menu wiersza przenosi to na inny kanał, podobnie jak przełącznik **Domyślny** na karcie **Szczegóły** strony kanału.

Od 7.6.0 aplikacja nie wysyła poczty, dopóki żaden kanał pocztowy nie jest domyślny lub dopóki domyślny jest wyłączony; tylko formularz, który wskazuje własny kanał pocztowy, nadal przez niego wysyła. Przed 7.6.0 ustawienia poczty były na stronie ustawień; aktualizacja zamieniła je w domyślny kanał pocztowy o nazwie `default`, z nowym poświadczeniem smtp `mail-login` do logowania.

---

## Starsze kanały z własnym serwerem

Kanał utworzony, zanim poświadczenia zawierały serwer, zachowuje na swojej stronie własne **Serwer poczty**, **Port poczty** i **Używaj TLS** i loguje się loginem swojego poświadczenia. Kanał w ogóle bez poświadczenia jest przekaźnikiem: wysyła bez logowania przez serwer podany na swojej stronie. Gdy kanał wskaże poświadczenie z serwerem, serwer wpisany w kanale zostaje zapomniany.

---

## Co wysyła

Prośba o zatwierdzenie to mail z tytułem i wiadomością formularza oraz, od 7.12.0, trzema przyciskami: **Zatwierdź**, **Odrzuć** i **Otwórz zadanie**. Zatwierdź i Odrzuć otwierają przegląd zadania w AnsibleForms z gotowym wyborem; zatwierdzający wciąż potwierdza go tam. Powiadomienie o zadaniu to mail z tytułem, tekstem i przyciskiem do zadania; gdy zadanie się kończy, tekstem jest wynik zadania. Dopóki **Publiczny główny adres URL** (**System > Ogólne**, karta **Serwer**) jest pusty, żadne z nich nie jest wysyłane, a dziennik to odnotowuje, chociaż **Wyślij test** działa.

---

## Jako kod

W repozytorium lub w config seed kanał pocztowy wskazuje swoje poświadczenie:

```yaml
controller_notifications:
  - name: mail-ops
    type: mail
    credential: smtp-login
    from_address: ansibleforms@example.com
    is_active: true          # domyślny kanał pocztowy
```

W [config seed](../seed/) ten sam wpis trafia do `notifications:` (`notification_channels:` przed 7.8.0, nadal odczytywane, ale przestarzałe); stare klucze `mail_*` w `settings:` nadal działają, ale też są przestarzałe. Zobacz [Jako kod](../notifications/as-code.html).

---

## Testowanie

**Wyślij test** pyta o adres i wysyła na niego mail testowy przez kanał w zapisanej postaci. Działa też dla wyłączonego kanału, a gdy się nie powiedzie, okno podaje powód.
