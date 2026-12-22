# Workout Planner — planer treningu hybrydowego

> **Status projektu:** faza projektowania architektury (przed implementacją). Repozytorium zawiera wyłącznie dokumentację Markdown — kod aplikacji nie został jeszcze utworzony.

## Wizja i problem

Osoby trenujące hybrydowo (np. bieganie + kalistenika) zwykle rozpraszają plan i wyniki między kilka aplikacji, notatki i arkusze. Utrudnia to planowanie tygodnia, prowadzenie treningu bez przełączania się między narzędziami i późniejszy przegląd postępów.

Workout Planner to aplikacja mobilna (Android jako platforma główna, Windows jako dodatkowy cel do wygodnego planowania na komputerze — dane przenoszone ręcznym eksportem/importem bazy), która obsługuje pełny cykl jednostki treningowej:

| Etap | Rola aplikacji |
|---|---|
| **Przed treningiem** | Planer: dni treningowe, ćwiczenia, serie, jednostki biegowe. |
| **W trakcie treningu** | Podgląd planu, odhaczanie serii, prosty stoper przerw. |
| **Po treningu** | Ręczny zapis wyników, podgląd wykonanych aktywności w kalendarzu. |

Model danych jest relacyjny i umożliwia zapytania o postępy (historia serii ćwiczenia, kilometry w miesiącu). Dodanie kolejnej dyscypliny (rower, pływanie, siłownia) to nowa podklasa sesji i jedna wygenerowana migracja — patrz [ADR-006](ADR/records/006_relacyjny-model-danych-tph.md).

## Zakres

### MVP (Core)

- **Planer treningowy** — plan to sesje o statusie „zaplanowany”: dni, ćwiczenia, serie/powtórzenia (kalistenika), bieg ciągły (dystans, czas, tempo docelowe); kopiowanie dnia/tygodnia ([ADR-012](ADR/records/012_model-planu-treningowego.md)).
- **Katalog ćwiczeń** — tworzony przez użytkownika (pusty na start), z archiwizacją zamiast usuwania ćwiczeń z historią ([ADR-007](ADR/records/007_katalog-cwiczen.md)).
- **Tryb aktywnego treningu** — podgląd planu na dany dzień, odhaczanie wykonanych serii, prosty stoper przerw z powiadomieniem o końcu przerwy; natychmiastowy zapis i wznawianie po ubiciu aplikacji ([ADR-014](ADR/records/014_wymagania-trybu-aktywnego-treningu.md)).
- **Ręczny zapis wyników** — wprowadzenie rezultatów po biegu/treningu (np. dystans, czas, faktyczna liczba powtórzeń, notatki).
- **Prosty kalendarz aktywności** — widok miesięczny/tygodniowy z oznaczeniem wykonanych i zaplanowanych treningów.
- **Offline-first** — wszystkie dane lokalnie na urządzeniu, bez kont użytkowników i bez serwera.
- **Kopie zapasowe** — ręczny eksport/import pliku bazy (także do przenoszenia danych Android ↔ Windows) i automatyczna kopia przed migracją schematu ([ADR-011](ADR/records/011_kopie-zapasowe-eksport-i-import-bazy.md)).
- **Dyscypliny w MVP:** bieganie, kalistenika.

### Funkcje odroczone (Post-MVP / v2+)

- Import danych z zegarka / platform zdrowotnych (np. Google Health Connect).
- Śledzenie trasy biegu przez GPS w trakcie aktywności.
- „Streak” treningowy.
- Cele treningowe (tygodniowe/miesięczne).
- Synchronizacja danych w chmurze (wymaga kont i backendu).
- Kolejne dyscypliny (rower, pływanie, siłownia).
- Szablony planów powtarzanych cyklicznie.
- Odcinki/interwały biegowe.

Uzasadnienie podziału: [ADR-001](ADR/records/001_zakres-mvp-i-odroczenie-funkcji.md), doprecyzowane w [ADR-007](ADR/records/007_katalog-cwiczen.md), [ADR-011](ADR/records/011_kopie-zapasowe-eksport-i-import-bazy.md) i [ADR-012](ADR/records/012_model-planu-treningowego.md).

## Stack technologiczny

| Obszar | Wybór | Decyzja |
|---|---|---|
| Język i platforma | C#, .NET 10 LTS | [ADR-002](ADR/records/002_wybor-frameworka-dotnet-maui.md), [ADR-009](ADR/records/009_wersja-dotnet-10-lts.md) |
| Framework UI / platformy | .NET MAUI — Android (główny cel), Windows (dodatkowy) | [ADR-002](ADR/records/002_wybor-frameworka-dotnet-maui.md) |
| Baza danych | SQLite (lokalnie, offline-first) | [ADR-003](ADR/records/003_lokalna-baza-sqlite-z-ef-core.md) |
| Dostęp do danych | Entity Framework Core 10 (migracje, LINQ) | [ADR-003](ADR/records/003_lokalna-baza-sqlite-z-ef-core.md) |
| Struktura solucji | `App` (MAUI) + `Core` (`net10.0`: dane, migracje, serwisy) + `Tests` | [ADR-010](ADR/records/010_struktura-solucji-i-migracje-ef-core.md) |
| Model danych | Relacyjny, dziedziczenie TPH sesji + katalog ćwiczeń | [ADR-006](ADR/records/006_relacyjny-model-danych-tph.md), [ADR-007](ADR/records/007_katalog-cwiczen.md) |
| Konwencje danych | Angielskie identyfikatory, GUID v7, `DateOnly`, jednostki całkowite | [ADR-008](ADR/records/008_konwencje-danych-i-identyfikatorow.md) |
| Architektura aplikacji | MVVM + serwisy aplikacyjne na `IDbContextFactory` + wbudowane DI .NET MAUI | [ADR-013](ADR/records/013_architektura-mvvm-z-serwisami-aplikacyjnymi.md) |

## Dokumentacja architektury (ADR)

Wszystkie istotne decyzje architektoniczne są zapisywane jako Architecture Decision Records.

- Indeks decyzji: **[ADR/overview.md](ADR/overview.md)**
- Szablon ADR: [ADR/template.md](ADR/template.md)
- Zasady dla agentów AI i procedura dodawania ADR (Continuous ADR Generation): [AGENTS.md](AGENTS.md) (wczytywany przez Claude Code przez [CLAUDE.md](CLAUDE.md))
- Przegląd architektury, na podstawie którego powstały ADR-006–014: [REVIEW.md](REVIEW.md)
