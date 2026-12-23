---
layout: default
title: "Sesje i tokeny"
nav_order: 5
has_children: true
has_toc: false
translated_from: e815e95741f4052e70cdafa49cff7993263e0863
---

# Sesje i tokeny
{: .no_toc }

Jak długo ważne są logowanie i token API i co kończy je wcześniej
{: .fs-6 .fw-300 }

---

Dla administratorów: ustaw, jak długo użytkownicy pozostają zalogowani, i dowiedz się, jak od razu zakończyć sesję lub token.

---

## Co daje dostęp

Wszystko, co wywołuje AnsibleForms, okazuje token, a są trzy rodzaje tokenów:

| Token | Kto go używa | Jak długo jest ważny |
|---|---|---|
| **Sesja** | Przeglądarka po zalogowaniu | Tak długo, jak jest używana; domyślnie `24h` bez użycia, zobacz [Sesje przeglądarki](sessions-and-tokens/sessions.html) |
| **Token API** | Skrypt, pipeline lub agent AI, jako użytkownik, który go utworzył | Tyle dni, ile wybrano przy tworzeniu, domyślnie najwyżej `90`, albo bezterminowo, zobacz [Tokeny API](sessions-and-tokens/api-tokens.html) |
| **Token twojego dostawcy tożsamości** | Integracja, która ma już token swojego użytkownika, od wersji 7.10.0 | Tyle, ile nada mu dostawca, zobacz [Uwierzytelnianie JWT](authentication/jwt.html) |

Dwa pierwsze AnsibleForms podpisuje jednym kluczem i prowadzi listę tych, które zakończył, wspólną dla wszystkich węzłów aplikacji. Sesję lub token API zawsze można więc zakończyć przed wygaśnięciem.

---

## W tej sekcji

Każdy temat ma własną stronę:

| Strona | Czego dotyczy |
|---|---|
| [Sesje przeglądarki](sessions-and-tokens/sessions.html) | Jak sesja jest podtrzymywana, jak długo trwa i kiedy dociera do niej nowa rola |
| [Tokeny API](sessions-and-tokens/api-tokens.html) | Kto może utworzyć token, jak długo jest ważny i czyje ma role |
| [Wcześniejsze kończenie](sessions-and-tokens/ending.html) | Wylogowanie użytkownika, unieważnienie tokenu lub zakończenie wszystkich sesji naraz |
| [Klucz podpisujący](sessions-and-tokens/signing-key.html) | Klucz stojący za każdym tokenem, na jednym lub kilku węzłach |
| [Rozwiązywanie problemów](sessions-and-tokens/troubleshooting.html) | Użytkownicy wylogowywani zbyt wcześnie i skrypty dostające odpowiedź 401 |
