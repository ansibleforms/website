---
layout: default
title: "Rozwiązywanie problemów"
parent: "Sekrety ze środowiska"
nav_order: 6
translated_from: 8020a36256fc9828ddf526c5c29a19e751d6b625
---

# Rozwiązywanie problemów
{: .no_toc }

Zmienna, której brakuje, która jest odrzucana lub ma inną wartość, niż oczekujesz
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: komunikaty seeda są w dzienniku serwera, a repozytorium w wyniku jego pull.

---

## Komunikaty

Komunikat wskazuje zmienną lub pole:

| Komunikat | Co zrobić |
|---|---|
| `Seed file references undefined environment variables: LDAP_BIND_PASSWORD` | W seedzie: ustaw zmienną tam, gdzie działa aplikacja, i uruchom ją ponownie. Pusta wartość liczy się jako ustawiona |
| `it references undefined environment variables: LDAP_BIND_PASSWORD` | To samo dla wpisu z repozytorium: ustaw ją, uruchom ponownie i wykonaj pull jeszcze raz |
| `password must be an ${ENV} reference: a secret is never written plain in git` | Zastąp jawny sekret zmienną i zmień ten sekret, bo git zachowuje swoją historię |
| `it references DB_PASSWORD, the server's own` | Użyj zmiennej o innej nazwie: repozytorium nigdy nie odczytuje własnych zmiennych serwera |

---

## Czy zmienna tam jest?

Te polecenia mówią, czy zmienna dotarła do serwera, nie pokazując jej wartości:

```bash
docker exec <container> sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
kubectl -n ansibleforms exec deployment/<name> -- sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
```

---

## Wartość jest ustawiona, ale logowanie się nie udaje

Wartość, która dotarła, prawdopodobnie nie jest tą, którą wpisano:

| Gdzie jest ustawiona | Co sprawdzić |
|---|---|
| `env_file` w Compose | `$` w wartości jest zastępowany: ujmij wartość w pojedynczy cudzysłów |
| Plik dla `docker run --env-file` | Cudzysłowy stają się częścią wartości: pomiń je |
| `Secret` Kubernetes utworzony z pliku lub przez `base64` | Znak końca wiersza na końcu jest częścią wartości: użyj `--from-literal` albo `printf '%s'` zamiast `echo` |
| Gdziekolwiek, po zmianie | Serwer nadal ma starą wartość: [uruchom go ponownie](changing-a-secret.html#restarting-the-server) |
