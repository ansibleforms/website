---
layout: default
title: "Pola roli"
parent: "Role"
nav_order: 3
translated_from: 62bc4bd4c867ab38c3896cfb6f93887bc5e82293
---

# Pola roli
{: .no_toc }

Wszystko, co może zawierać rola
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla adminów, którzy piszą role ręcznie albo chcą wiedzieć, co rola może ograniczyć.

---

## Pola

Każdy wpis `controller_roles:` ma te pola; rola wskazuje co najmniej jedną grupę lub jednego użytkownika, z wyjątkiem roli `default`.

| Pole | Co zawiera |
|---|---|
| `name` | Nazwa roli, unikalna wśród ról; formularz podaje ją w swoich `roles` |
| `description` | Do czego służy rola, pokazywane na liście ról |
| `groups` | Grupy, których członkowie dostają rolę, każda z prefiksem: `local/operators`, `ldap/Domain Admins` |
| `users` | Użytkownicy, którzy dostają rolę, każdy z prefiksem: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | Co mogą robić użytkownicy roli, zobacz [Opcje ról](../role-options.html) |
| `credentials` | Poświadczenia, których mogą używać użytkownicy roli, jako wyrażenia regularne pasujące do całej nazwy (od 7.0.0) |
| `secretStores` | Magazyny sekretów, które użytkownicy roli mogą odczytywać inline, po nazwie (od 7.0.0) |
| `runners` | Runnery, na których mogą działać zadania roli, po nazwie (od 7.0.0) |

Rola `default` przyjmuje tylko `name`, `description` i `options`, bez opcji `admin`: grupa, użytkownik lub ograniczenie w niej są odrzucane.

---

## Ograniczenia poświadczeń, magazynów sekretów i runnerów

Użytkownik, którego żadna rola nie podaje `credentials`, może używać każdego poświadczenia. Gdy jedna z jego ról je podaje, może używać tego, na co pozwala którakolwiek z ról, które je podają, a rola `admin` nigdy nie jest ograniczona; `__self__` to własna baza danych AnsibleForms. Uruchomienie wymagające poświadczenia, na które role nie pozwalają, jest odrzucane przed utworzeniem zadania. Gdy role podają `credentials`, ale nie `secretStores`, sekret odczytywany inline też musi pasować do `credentials`, całym swoim odwołaniem, np. `vault:secret/myapp/.*`. `secretStores` i `runners` łączą się między rolami w ten sam sposób: `runners` ogranicza `runner` formularza albo domyślny runner, gdy formularz żadnego nie wskazuje.
