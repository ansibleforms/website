---
layout: default
title: "Rozwiązywanie problemów"
parent: "Builder AnsibleForms"
nav_order: 6
translated_from: 9d17a2672db9f0bc5f2d01b436c45924c206af56
---

# Rozwiązywanie problemów
{: .no_toc }

Co znaczą komunikaty buildera i co sprawdzić
{: .fs-6 .fw-300 }

---

Dla administratorów, których builder nie startuje, nie dołącza lub nie wypycha obrazów.

Log buildera mówi, dlaczego nie może wystartować ani dołączyć; własne błędy budowania są w logu jego zadania.

| Co widzisz | Co sprawdzić |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Uruchom go z dwiema opcjami bezpieczeństwa albo ustaw `BUILDKIT_HOST`. Pod Podmanem bez roota dodaj `--user 0 --privileged` |
| `violates PodSecurity`, żaden pod nie startuje | Jego przestrzeń nazw nie jest na poziomie **privileged**: oznacz ją etykietą albo ustaw `builder.buildkitHost` |
| Połączenie odrzucone z 401 | Jego `RTE_NAME` lub `RTE_TOKEN` to nie nazwa buildera i token jego poświadczenia, albo token dołączenia jest zużyty, wygasł lub został unieważniony |
| Połączenie odrzucone z 409 | Jego nazwę ma runner, a nie builder: ustaw inne `RTE_NAME` |
| `waiting for an admin to approve it` | Zatwierdź go w **Ustawienia > Połączenia > Buildery** |
| **Zbuduj** mówi `No builder is online` | Uruchom builder, zatwierdź go i włącz w **Ustawienia > Połączenia > Buildery** |
| `cannot build linux/arm64` lub `linux/amd64` | Host nie ma QEMU dla drugiej architektury: zobacz [amd64 i arm64](architectures.html) |
| Budowanie czeka z `Waiting for a free slot` | Builder wykonuje tyle budowań, ile może: zwiększ **Maks. równoczesnych buildów** na jego karcie **Ustawienia** albo dodaj builder |
| Wypychanie mówi `unauthorized` | Użytkownik, hasło lub token poświadczenia rejestru: sprawdza je **Testuj połączenie** na rejestrze |
| Wypychanie mówi `x509: certificate signed by unknown authority` | Rejestr ma certyfikat z podpisem własnym: wyłącz jego **Kontrolę TLS** |
| `server gave HTTP response to HTTPS client` | Rejestr odpowiada przez zwykłe http: z rejestrem łączy się tylko przez https |
| **Zbuduj** mówi `The registry '<name>' is disabled` | Rejestr jest wyłączony: włącz go w **Połączenia > Rejestry** |
| `the signing key does not open with its password` | Hasło poświadczenia klucza podpisu nie jest hasłem klucza; obraz jest wypchnięty, bez podpisu |
