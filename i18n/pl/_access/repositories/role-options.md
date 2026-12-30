---
layout: default
title: "Opcje ról"
parent: "Role"
nav_order: 4
translated_from: 8bacc8464c010752d84613b4131b1f6b3129273c
---

# Opcje ról
{: .no_toc }

Na co rola pozwala swoim członkom i jak łączą się opcje kilku ról
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla adminów: każda opcja [roli](roles.html), na co pozwala i kto ją ma, gdy żadna rola nie mówi inaczej.

---

## Opcje

`options` roli włączają lub wyłączają funkcje dla jej członków. Strona roli pokazuje je w pięciu grupach, każdą opcję z (i), które mówi, co daje, tym samym tekstem, który pokazuje widok **Uprawnienia** w profilu:

| Opcja | Pozwala użytkownikowi | Domyślnie |
|---|---|---|
| **Ustawienia** | | |
| `showSettings` | Widzieć i zmieniać każdą stronę ustawień; dziennik serwera i kopie zapasowe mają własne opcje | Tylko admini |
| `showAppearanceSettings` | Zmieniać ustawienia wyglądu, bez pozostałych ustawień (od 7.3.0) | Wyłączona |
| `showAccessSettings` | Zarządzać użytkownikami, grupami, delegacjami i zastrzeżeniem, do własnych uprawnień, bez pozostałych ustawień (od 7.13.0) | Wyłączona |
| `showConnectionsSettings` | Zarządzać ustawieniami połączeń (poświadczenia, runnery i inne) oraz SSH, asystentem czatu i MCP, bez pozostałych ustawień (od 7.3.0) | Wyłączona |
| `allowBackupOps` | Tworzyć kopię zapasową bazy danych i ją przywracać | Tylko admini |
| **Obserwowalność** | | |
| `showObservability` | Widzieć każdą [stronę obserwowalności](../observability/) oprócz dwóch dzienników, bez ustawień (od 7.13.0) | Tylko admini |
| `showLogs` | Widzieć dziennik serwera | Tylko admini |
| `showAuditLog` | Widzieć dziennik audytu, bez pozostałych ustawień (od 7.3.0) | Tylko admini |
| **Projektant** | | |
| `showDesigner` | Widzieć projektanta i z niego korzystać | Tylko admini |
| `allowFormDesign` | Edytować formularze, kategorie i stałe w projektancie. Bez niej tylko do odczytu (od 7.3.0) | Włączona |
| `designAllForms` | Widzieć i edytować każdy formularz w projektancie. Bez niej tylko formularze ról użytkownika (od 7.5.0) | Włączona |
| `allowPlaybookDesign` | Edytować playbooki w projektancie: zapisywać, tworzyć, usuwać i wypychać je. Bez niej tylko do odczytu | Włączona |
| `designAllPlaybooks` | Widzieć i edytować każdy playbook w projektancie. Bez niej tylko te, których używają formularze użytkownika lub których nie używa jeszcze żaden formularz (od 7.5.0) | Włączona |
| `allowWorkflowDesign` | Edytować workflowy w projektancie: zapisywać, tworzyć, usuwać i wypychać je. Bez niej tylko do odczytu | Włączona |
| `designAllWorkflows` | Widzieć i edytować każdy workflow w projektancie. Bez niej tylko te, których używają formularze użytkownika lub których nie używa jeszcze żaden formularz (od 7.5.0) | Włączona |
| `allowInventoryDesign` | Edytować inwentarze w projektancie: zapisywać, tworzyć, usuwać i wypychać je. Bez niej tylko do odczytu | Włączona |
| `allowVarsFileDesign` | Edytować pliki zmiennych w projektancie: zapisywać, tworzyć, usuwać i wypychać je. Bez niej tylko do odczytu | Włączona |
| `allowRteDesign` | Edytować [środowiska wykonawcze](../rte/designer.html) w projektancie. Bez niej tylko do odczytu (od 7.8.0) | Włączona |
| `allowRteBuild` | Budować środowiska wykonawcze na [builderze](../rte/builder.html) (od 7.8.0) | Tylko admini |
| `manageBuilders` | Dodawanie, zmienianie, zatwierdzanie, odrzucanie i usuwanie builderów (od wersji 7.8.0). Przed 7.14.0 serwer przyjmował te działania tylko od admina | Tylko admini |
| **Zadania** | | |
| `showJobs` | Widzieć stronę zadań | Włączona |
| `showAllJobLogs` | Widzieć zadania każdego użytkownika, nie tylko własne | Tylko admini |
| `manageAllJobs` | Przerywać, usuwać i ponownie uruchamiać zadania każdego użytkownika; usuwanie i ponowne uruchamianie wymagają też dwóch opcji poniżej (od 7.3.0). Od 7.14.0 zadania formularza z `abortable: false` przerywa tylko admin | Tylko admini |
| `showExtravars` | Widzieć extravars formularza i zadania | Włączona |
| `showDebugButtons` | Widzieć przyciski debugowania w formularzu | Włączona |
| `showArtifacts` | Widzieć artefakty zadania: to, co zwraca zadanie AWX, lub to, co playbook zebrał przez `set_stats` | Włączona |
| `allowVerboseMode` | Uruchamiać zadania w trybie verbose | Włączona |
| `allowCheckMode` | Uruchamiać zadania w [trybie check](../jobs/actions.html#check-mode), czyli próbnie (od wersji 7.13.0) | Włączona |
| `allowJobRelaunch` | Ponownie uruchamiać zadanie z danymi formularza z wcześniejszego uruchomienia | Tylko admini |
| `allowJobDeletion` | Usuwać zadania: własne albo, z `manageAllJobs`, każdego użytkownika. Bez niej historia zadań pozostaje kompletna (od 7.3.0) | Włączona |
| `allowScheduledJobs` | Tworzyć harmonogramy cykliczne i jednorazowe oraz nimi zarządzać na stronie **Harmonogramy** (zobacz ostrzeżenie poniżej) | Tylko admini |
| `allowPlannedJobs` | Zaplanować jednorazowe uruchomienie zadania o ustalonej porze (**Uruchom później**) | Włączona |
| `allowStoredJobs` | Zapisywać dane formularza i wczytywać je później | Włączona |
| `allowStoredJobsShare` | Udostępniać [zapisane zadanie](../jobs/stored-jobs.html) innym użytkownikom, którzy wczytują je z formularza; pozostaje ono własnością autora (od 7.5.0) | Tylko admini |
| `allowStoredJobsViewAll` | Widzieć i wczytywać zapisane zadania udostępnione przez innych użytkowników (od 7.5.0) | Tylko admini |
| `allowFileUploads` | Przesyłać pliki przez pola plików formularza (od 7.3.0) | Włączona |
| `allowApprovalDelegation` | Przekazywać swoje zatwierdzenia innemu użytkownikowi na pewien czas, w [Profil > Zatwierdzenia](../profile/approvals/delegating.html) (od 7.12.0) | Włączona |
| **Dostęp i integracje** | | |
| `admin` | Być administratorem, jak członkowie roli `admin`: każdy formularz, projektant, ustawienia i użytkownicy (od 7.6.0) | Wyłączona; zawsze włączona dla `admin`, nigdy dla `default` |
| `allowLogin` | Logować się do AnsibleForms | Włączona |
| `allowChat` | Używać [asystenta czatu](../chat/), gdy jest włączony | Włączona |
| `allowMcp` | Używać [serwera MCP](../mcp/) z agenta AI, gdy jest włączony | `allowChat` danej roli |
| `allowApiTokens` | Tworzyć [tokeny API](../profile/api-token.html) dla skryptów, do najdłuższego czasu życia, na jaki pozwala instancja (od 7.3.0) | Tylko admini |
| `extendedTokenExpiration` | Tworzyć też tokeny API, które nigdy nie wygasają; wymaga `allowApiTokens` | Wyłączona |

---

## Opcje, które obejmują inne

Niektóre opcje obejmują inne, a strona roli pokazuje te objęte jako włączone i wyszarzone:

- **`showSettings`** daje też `showAppearanceSettings`, `showAccessSettings`, `showConnectionsSettings`, `showObservability` i `showAuditLog`.
- **`manageAllJobs`** daje też `showAllJobLogs`, bo działanie na zadaniach każdego użytkownika oznacza ich widzenie.
- **Opcje projektowania** mają znaczenie tylko z `showDesigner`, a `extendedTokenExpiration` tylko z `allowApiTokens`.
- **`allowStoredJobsShare`** i **`allowStoredJobsViewAll`** mają znaczenie tylko razem z `allowStoredJobs`.

Do wersji 7.2.0 `showAllJobLogs` pozwalało też przerywać i usuwać wyświetlane zadania; od 7.3.0 wymaga to `manageAllJobs`. Rola sprzed 7.3.0 z `extendedTokenExpiration` i bez `allowApiTokens` dostaje `allowApiTokens`, więc zachowuje swoje tokeny.

`designAllForms`, `designAllPlaybooks` i `designAllWorkflows` są zawsze włączone dla adminów, a to, co projektant pokazuje użytkownikowi bez nich, opisuje [Ograniczeni projektanci](../designer/#limited-designers).

`admin` czyni użytkowników roli administratorami niezależnie od nazwy roli: przy logowaniu dostają rolę `admin` z jej wartościami domyślnymi. Tylko administrator włącza ją dla roli, która ma członków, lub dodaje członków do takiej roli, a zapis ról, który odebrałby uprawnienia administratora zapisującemu je administratorowi, jest odrzucany.

---

## Jak łączy się kilka ról

**Tylko admini** oznacza włączoną dla użytkowników z rolą `admin` i wyłączoną dla wszystkich pozostałych. Gdy użytkownik pasuje do kilku ról, opcje łączą się następująco:

- **Między rolami użytkownika** opcja jest włączona tylko wtedy, gdy zgadza się każda rola, która ją ustawia: jawne `false` wygrywa. Wyjątkiem jest `admin`: wystarczy jedna rola, która ją daje.
- **Rola `default`** uzupełnia opcje, których nie ustawia żadna inna rola użytkownika, więc może zawierać wartości domyślne dla wszystkich.
- **Opcje nigdzie nieustawione** przyjmują wartość domyślną z tabeli.

`showExtraVars`, z wielkim V, jest akceptowane jako inna pisownia `showExtravars`; gdy którakolwiek pisownia ma wartość `false`, opcja jest wyłączona.

---

## Opcje, które należy przyznawać ostrożnie

Dwie opcje mogą zaszkodzić bardziej, niż sugerują ich nazwy: jedna tym, co daje, druga tym, co odbiera.

{: .warning }
> Traktuj `allowScheduledJobs` jak opcję na poziomie admina. Harmonogramy nie należą do użytkownika, który je utworzył: każdy użytkownik z tą opcją widzi i może zmieniać wszystkie harmonogramy. Harmonogram działa też z uprawnieniami admina, dla dowolnego formularza, niezależnie od uprawnień twórcy. Nadawaj ją tylko rolom, którym ufasz jak adminom.

{: .warning }
> `allowLogin: false` w roli `default` blokuje każdego użytkownika, którego pozostałe role nie ustawiają `allowLogin: true`, łącznie z adminami. Przed zapisem przywróć ją w rolach, które muszą się logować. Aplikacja odrzuca zapis, który odebrałby logowanie lub ustawienia zapisującemu go adminowi, ale nie pozostałym adminom, a zmiana wprowadzona w git nie jest pod tym kątem sprawdzana.
