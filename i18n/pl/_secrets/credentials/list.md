---
layout: default
title: "Strona poświadczeń"
parent: "Poświadczenia"
nav_order: 2
translated_from: d977fe95ec221c03ac94a15d27de3807df0b208a
---

# Strona poświadczeń
{: .no_toc }

Lista poświadczeń i okno, które dodaje nowe
{: .fs-6 .fw-300 }

Strona w **Połączenia > Poświadczenia** wyświetla każde poświadczenie z jego **Włączone**, **Nazwą**, **Typem**, **Opisem** i **Używane przez**, czyli liczbą rekordów, formularzy i workflowów, które je wskazują (zobacz [Poświadczenia w użyciu](../credentials.html#credentials-in-use)).

**Dodaj poświadczenie** otwiera okno w krokach:

| Krok | Pola |
|---|---|
| Poświadczenie | Nazwa (wymagana) i opis. |
| Typ | Jeden z 21 typów, zobacz niżej. Od 7.15.0 także Twoje [własne typy](custom-types.html), pod ich nazwą. |
| Magazyn | Gdzie są przechowywane użytkownik i hasło: **Baza danych** (zaszyfrowane w bazie danych AnsibleForms) lub **Magazyn sekretów**. W **Magazyn sekretów** opcja **Wskaż klucz** odczytuje sekret, który już jest w magazynie, a **Zapisz w kluczu** zapisuje w magazynie, przy **Zapisie**, użytkownika i hasło wpisane w kroku **Logowanie**. Potem wybierz magazyn i wypełnij **Odwołanie**; jego przykład zależy od magazynu: ścieżka HashiCorp Vault lub konto CyberArk. Nie dla CyberArk ani HashiCorp Vault, którymi loguje się magazyn sekretów. |
| Logowanie | Czym i gdzie loguje się dany typ, zobacz niżej. |

Krok **Typ** wyświetla typy według nazwy: AAP, AnsibleForms, API, Ascender, AWX, Rejestr kontenerów, CyberArk, Baza danych, Git, HashiCorp Vault, Jenkins, LDAP, Microsoft Entra ID, Open ID, Rundeck, Semaphore, Klucz podpisu, SMTP, SSH, Kolektor śladów oraz Użytkownik i hasło (zobacz [Typy poświadczeń](types.html)).

Krok **Logowanie** zawiera każde pole typu, łącznie z adresem; nie ma osobnego kroku połączenia. Od wersji 7.6.0 niektóre typy najpierw pytają, jak się logują, i pokazują tylko to, czego to wymaga (zobacz [Jak poświadczenie się loguje](types.html#how-a-credential-signs-in)):

| Typy | Pola kroku Logowanie |
|---|---|
| Każdy typ poza CyberArk i Klucz podpisu | Hasło lub to, co je zastępuje: **Hasło użytkownika powiązania** w LDAP, **Client secret** w Entra ID i Open ID, **Token** w HashiCorp Vault, AnsibleForms i Kolektor śladów, **Token API** w Semaphore, Rundeck i Jenkins, **Token** lub **Hasło** w AWX, AAP, Ascender i Git, **Hasło lub token** rejestru kontenerów. Brak przy kluczu prywatnym SSH i przekaźniku SMTP; opcjonalne przy certyfikacie Entra ID |
| Każdy typ poza HashiCorp Vault, AnsibleForms, Semaphore, Rundeck i Klucz podpisu | Użytkownik: AppID w CyberArk, bind DN w LDAP, client ID w Entra ID i Open ID; wymagany dla rejestru kontenerów, opcjonalny dla kolektora śladów. Brak przy **Token** (AWX, AAP, Ascender, Git) lub **Bez logowania** (SMTP) |
| SSH, Baza danych | **Host** i **Port**; dla bazy danych także **Silnik** i **Baza danych** |
| SSH | Od wersji 7.6.0 **Logowanie za pomocą**: **Hasło** albo **Klucz prywatny** z **Kluczem prywatnym** i opcjonalnym **Hasłem klucza** |
| AWX, AAP, Ascender, Git | Od wersji 7.6.0 **Logowanie za pomocą**: **Token** (bez użytkownika) lub **Hasło** (użytkownik i jego hasło) |
| Użytkownik i hasło, API | Od wersji 7.6.0 przełącznik **Dodaj host i port**, po haśle, pokazuje opcjonalne **Host** i **Port** |
| SMTP | **Serwer poczty** (wymagany), **Port poczty** i **Używaj TLS**; od wersji 7.6.0 **Logowanie za pomocą**: **Bez logowania** (przekaźnik) lub **Logowanie** (użytkownik i jego hasło) |
| LDAP | **Serwery** katalogu (wymagane), jego **Port** i **Włącz TLS**; z TLS także **Ignoruj certyfikaty**, albo **Pakiet CA** i **Certyfikat** klienta |
| Microsoft Entra ID | **Tenant ID** (wymagany) i **Identyfikator URI przekierowania**; od wersji 7.6.0 **Logowanie za pomocą**: **Sekret** (**Client secret**) lub **Certyfikat** (**Certyfikat** i jego klucz prywatny, tylko poczta) |
| Open ID | **Wystawca** (wymagany) i **Identyfikator URI przekierowania** |
| HashiCorp Vault, CyberArk, AnsibleForms, AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins | **Serwer**, adres, do którego się loguje, wymagany, z **Pomiń weryfikację certyfikatu** i **Pakietem CA** |
| CyberArk | **Certyfikat klienta** i **Klucz klienta** |
| Kolektor śladów | **Nagłówek tokenu**, nagłówek, który niesie token, `Authorization`, gdy pole jest puste |
| Klucz podpisu | **Klucz prywatny** cosign (wymagany) i jego hasło, **Hasło klucza** |

Przy **Wskaż klucz** okno nie pyta o użytkownika i hasło: podaje je magazyn. Krok **Logowanie** zachowuje wtedy tylko pola adresu danego typu (SSH, baza danych, serwery poczty i katalogu, adres serwera, opcjonalny host i port typów Użytkownik i hasło oraz API od wersji 7.6.0, użytkownik i nagłówek tokenu kolektora śladów), a poświadczenie typu Git lub Rejestr kontenerów w ogóle nie ma kroku **Logowanie**: zapisuje się je z kroku **Magazyn**.

Przy **Zapisz w kluczu** (od 7.6.0) krok **Logowanie** pyta o użytkownika i hasło, oferując tylko wybory logowania z hasłem (zobacz [Jak poświadczenie się loguje](types.html#how-a-credential-signs-in)), a **Zapisz** zapisuje je w magazynie pod **Odwołaniem**; AnsibleForms przechowuje tylko magazyn i odwołanie. Oferowane są tylko magazyny, które zezwalają na zapis, a **Dodaj magazyn sekretów** tworzy taki z już włączonym zapisem. Klucz, w którym jest już sekret, zostaje zastąpiony tylko po zaznaczeniu **Nadpisz sekret, który już tam jest**, zob. [Zapisywanie poświadczeń](../secret-stores/#writing-credentials).

Wiersz otwiera własną stronę poświadczenia. Jego menu oferuje **Edytuj**, **Testuj połączenie** (tylko poświadczenia bazy danych), **Włącz** lub **Wyłącz** (od 7.9.0, od razu, zobacz [Wyłączanie poświadczenia](../credentials.html#turning-a-credential-off)) i **Usuń**. Hasło zmienia się na stronie poświadczenia, na karcie **Logowanie**.
