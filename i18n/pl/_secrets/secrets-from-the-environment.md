---
layout: default
title: "Sekrety ze środowiska"
nav_order: 3
has_children: true
has_toc: false
translated_from: 7cabf1f4c40242061cf8395bfe9d30b452ad600b
---

# Sekrety ze środowiska
{: .no_toc }

Przekaż hasło lub token do config seeda albo repozytorium git, nie zapisując go tam
{: .fs-6 .fw-300 }

---

Dla administratorów, którzy trzymają konfigurację AnsibleForms w pliku: skąd `${VARIABLE}` bierze w nim swoją wartość, na każdej platformie.

---

## Jak to działa

[Config seed](seed/) i pliki [repozytorium git](repositories/config-as-code.html) wskazują sekret, zamiast go zawierać. Wartość pochodzi ze zmiennej środowiskowej serwera:

```yaml
controller_credentials:
  - name: ldap-bind
    credential_type: ldap
    user: cn=ansibleforms,ou=services,dc=example,dc=com
    password: ${LDAP_BIND_PASSWORD}
```

Tak zaczyna się plik repozytorium; w config seedzie te same wpisy znajdują się pod `credentials:` i jego `items:`, zobacz [Przykład](seed/example.html).

Sekret wymaga więc dwóch kroków:

1. Wpisz w pliku `${LDAP_BIND_PASSWORD}` zamiast hasła.
2. Ustaw `LDAP_BIND_PASSWORD` w środowisku serwera, jak pokazują strony poniżej.

Zmienne ustawia się tam, gdzie działa **aplikacja**, na każdym węźle aplikacji, gdy jest ich kilka. Runner ich nie potrzebuje.

---

## W tej sekcji

Zacznij od strony swojej platformy:

| Strona | Czego dotyczy |
|---|---|
| [Zmienne w pliku](secrets-from-the-environment/variables-in-files.html) | Jak zapisać zmienną i czym różnią się seed i repozytorium |
| [Kubernetes](secrets-from-the-environment/kubernetes.html) | `Secret`, External Secrets, Sealed Secrets, SOPS i injector Vault |
| [Docker i Podman](secrets-from-the-environment/docker-and-podman.html) | Compose, `docker run`, sekrety Podmana i Swarm albo skrypt |
| [Bez kontenera](secrets-from-the-environment/without-a-container.html) | Instalacja natywna, własna usługa lub powłoka |
| [Zmiana sekretu](secrets-from-the-environment/changing-a-secret.html) | Nowa wartość, na każdej platformie |
| [Rozwiązywanie problemów](secrets-from-the-environment/troubleshooting.html) | Komunikaty i sprawdzanie, czy zmienna dotarła |

---

## Bez zmiennych środowiskowych

[Magazyn sekretów](secret-stores/) pozwala uniknąć zmiennych: AnsibleForms odczytuje sekret z HashiCorp Vault lub CyberArk, gdy go potrzebuje.

```yaml
controller_credentials:
  - name: production-db
    credential_type: database
    db_type: mysql
    host: db.example.com
    port: 3306
    secret_store: vault
    secret_ref: secret/forms/production-db
```

Plik wskazuje wtedy, gdzie jest sekret, a nie zmienną. Zmieniony sekret działa bez restartu, gdy minie czas pamięci podręcznej magazynu (60 sekund, jeśli go nie zmieniono). Tylko login samego magazynu nadal wymaga zmiennej albo jest wpisywany w aplikacji.
