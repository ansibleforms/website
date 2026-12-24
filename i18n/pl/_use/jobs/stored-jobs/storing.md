---
layout: default
title: "Zapisywanie i wczytywanie"
parent: "Zapisane zadania"
nav_order: 1
translated_from: 049750d9dab6cd6030f2bb7b0fb8c74a5d5522b0
---

# Zapisywanie i wczytywanie
{: .no_toc }

Zapisz wartości formularza i wypełnij go nimi ponownie
{: .fs-6 .fw-300 }

---

Dla każdego, czyja rola ma `allowStoredJobs`: zapisywanie wartości formularza i ich wczytywanie.

Zapisane zadania przechowują wartości formularza, abyś mógł wczytać je ponownie zamiast za każdym razem wypełniać te same pola.

Aby zapisać, wypełnij formularz, otwórz listę rozwijaną obok **Wyślij** i wybierz **Zapisz**. W panelu, który się otworzy, zatytułowanym **Zapisz** z nazwą formularza, wypełnij **Nazwa** i opcjonalnie **Opis**, określ w **Usuwany**, kiedy zostanie usunięte (zobacz [Kiedy jest usuwane](removal.html)), a następnie kliknij **Zapisz**. Pola haseł i stałych nigdy nie są zapisywane. Okno podformularza, na przykład wiersza listy, ma własne **Wczytaj z zapisanych** i **Zapisz w zapisanych** i przechowuje niedokończone wartości bez ich walidacji.

Aby wczytać, wybierz **Wczytaj z zapisanych** na górze formularza. Panel wyświetla twoje zapisane zadania dla tego formularza, z datami ich utworzenia i wygaśnięcia; wybierz jedno, aby wypełnić formularz jego wartościami. Nic się nie uruchamia, dopóki nie wyślesz formularza.

Od wersji 7.5.0 zapisane zadanie można udostępnić. Pozostaje twoje: inni mogą je wczytać, a zmienić lub usunąć je możesz tylko ty lub użytkownik z `showSettings`. Obie strony potrzebują opcji roli:

| Opcja roli | Na co pozwala |
|---|---|
| `allowStoredJobsShare` | Włączanie **Udostępnij innym użytkownikom** podczas zapisywania lub na stronie zapisanego zadania |
| `allowStoredJobsViewAll` | Wyświetlanie zadań udostępnionych przez innych użytkowników w **Wczytaj z zapisanych**, każde z nazwą właściciela |

Domyślnie mają je tylko administratorzy. Inni widzą tylko zapisane zadanie formularza, który mogą otworzyć, bez wartości jego haseł, a formularz z `allowStoredJobSharing: false` wyłącza udostępnianie swoich zapisanych zadań.

Zapisane zadania są przechowywane w bazie danych AnsibleForms (tabela `stored_jobs`), z nazwą formularza, twoim użytkownikiem jako `<type>/<username>` (na przykład `local/admin`) i wartościami jako JSON. Nazwa musi być unikalna dla użytkownika i formularza; zapisanie drugiego z tą samą nazwą kończy się błędem „Zapisany formularz o tej nazwie już istnieje.”
