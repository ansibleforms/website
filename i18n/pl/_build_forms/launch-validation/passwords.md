---
layout: default
title: "Hasła"
parent: "Weryfikacja uruchomienia"
nav_order: 5
translated_from: 4cd3ef37c226aa4027fc81021ea1dce3bd9be947
---

# Hasła
{: .no_toc }

Jak pola haseł są weryfikowane, przechowywane i trzymane z dala od API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pole hasła jest weryfikowane jak każde inne pole. Jego wartość jest jednak przechowywana na serwerze i nigdy nie jest zwracana klientowi.

---

## Gdzie przechowywane jest hasło

Serwer przechowuje hasło razem z zadaniem, w jego extravars:

* **Zatwierdzenie** może wtedy kontynuować zadanie z hasłem wprowadzonym przez użytkownika.
* **Ponowne uruchomienie w pierwotnej postaci** może je odtworzyć, gdy weryfikacja uruchomienia nie jest ustawiona na `enforce`.

Od wersji 7.13.0 hasło jest przechowywane zaszyfrowane, kluczem [`ENCRYPTION_SECRET`](../security/secrets/encryption-secret.html), i odszyfrowywane dopiero wtedy, gdy zadanie trafia do swojego runnera. Zadanie zapisane wcześniej zachowuje hasło w dotychczasowej postaci. Gdy hasła nie da się już odszyfrować, bo sekret się zmienił, ponowne uruchomienie zadania w pierwotnej postaci jest odrzucane: uruchom formularz od nowa i wprowadź hasło.

Zapisane hasło jest używane wyłącznie na serwerze.

---

## Co zwracają API

Żadne API nigdy nie zwraca hasła:

* Zadanie odczytane przez REST API lub przez `get_job` serwera MCP ma zamaskowane wszystkie pola `password` swojego formularza, także wewnątrz wierszy list i podformularzy YAML.
* `MASK_EXTRAVARS_REGEX` (domyślnie `password|secret|token`) maskuje też każdą zmienną extravars, której nazwa pasuje, dla sekretów, które nie są polami haseł.
* Od wersji 7.13.0 tytuł lub wiadomość zatwierdzenia, które wskazują pole hasła, `$(field)`, pokazują w prośbie o zatwierdzenie jego maskę.

---

## Co otrzymuje ponowne uruchomienie

Aby wstępnie wypełnić ponowne uruchomienie, przeglądarka otrzymuje surowe dane formularza zadania. Te dane nigdy nie zawierają hasła, nawet wewnątrz wierszy list czy podformularzy YAML, więc użytkownik wprowadza hasło ponownie.

Pole hasła ukryte przez zależności formularza nie jest potrzebne i nie trzeba go wprowadzać ponownie.
