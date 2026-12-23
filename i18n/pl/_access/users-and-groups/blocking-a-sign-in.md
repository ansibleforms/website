---
layout: default
title: "Blokowanie logowania"
parent: "Użytkownicy i grupy"
nav_order: 4
translated_from: e25457cd15d05260cbf0901d45d8d4ce88073fe8
---

# Blokowanie logowania
{: .no_toc }

Blokowanie dostępu użytkownika bez usuwania czegokolwiek
{: .fs-6 .fw-300 }

---

Dla administratorów: zakończ sesje użytkownika i odrzuć jego następne logowanie.

Przełącznik **Zezwól na logowanie** na stronie użytkownika blokuje go, lokalnego lub z katalogu, bez usuwania czegokolwiek.

Po wyłączeniu i zapisaniu przyciskiem **Zapisz**, po potwierdzeniu, sesje i tokeny API użytkownika kończą się natychmiast, a każde logowanie jest odrzucane, dopóki ponownie go nie włączysz. Lista użytkowników ma w menu każdego wiersza **Zablokuj logowanie** i **Zezwól na logowanie**, które robią to samo bez zapisywania. Token dostawcy [uwierzytelniania JWT](../authentication/jwt.html) jest odrzucany w ciągu 30 sekund.

Nie możesz zablokować użytkownika `admin` ani własnego logowania.
