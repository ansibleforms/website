---
layout: default
title: "Role"
nav_order: 4
has_children: true
has_toc: false
redirect_from:
  - /config/roles.html
translated_from: 2cdda9447ad48e93cfc1ee81813f99b13d4ea1e4
---

# Role
{: .no_toc }

Które formularze widzą użytkownicy i co mogą robić w aplikacji
{: .fs-6 .fw-300 }

---

Dla administratorów: role określają, kto może się zalogować, jakie formularze każdy użytkownik widzi i uruchamia oraz co jeszcze może robić w aplikacji.

---

## Jak działają role

Rola wskazuje użytkowników i grupy, a każdy, kogo wskazuje, dostaje to, co ona daje. Formularz wymienia w swoim polu `roles` role, które mogą go uruchamiać.

```yaml
controller_roles:
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators          # kto dostaje rolę
    options:
      allowJobRelaunch: true     # na co im pozwala
```

| Pytanie | Gdzie jest odpowiedź |
|---|---|
| Które formularze widzi użytkownik? | Te, które wymieniają jedną z jego ról, zobacz [Formularze](../forms/) |
| Co jeszcze może robić w aplikacji? | `options` roli: [Opcje ról](role-options.html) |
| A jeśli użytkownik ma kilka ról? | Widzi formularze ich wszystkich; opcja, którą jedna z nich wyłącza, pozostaje wyłączona: [Jak łączy się kilka ról](role-options.html#how-several-roles-combine) |
| A jeśli żadna rola nie wskazuje użytkownika? | Nadal ma [rolę `default`](roles/admin-and-default.html#the-default-role), jak każdy zalogowany użytkownik |

---

## W tej sekcji

Każdy temat ma własną stronę:

| Strona | Czego dotyczy |
|---|---|
| [Kto dostaje rolę](roles/members.html) | Wskazywanie w roli użytkowników i grup, lokalnych lub zewnętrznych |
| [Role admin i default](roles/admin-and-default.html) | Dwie role, które istnieją zawsze |
| [Pola roli](roles/fields.html) | Wszystko, co może zawierać rola |
| [Opcje ról](role-options.html) | Na co rola pozwala swoim członkom i jak łączy się kilka ról |
| [Edytowanie ról w aplikacji](roles/editing.html) | Strona Role, jej kreator i kto może zmieniać role |
| [Gdzie przechowywane są role](roles/files.html) | W repozytorium git lub w lokalnym folderze |
