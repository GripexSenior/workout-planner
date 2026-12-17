# Workout Planner — planer treningu hybrydowego

> **Status projektu:** faza projektowania architektury (przed implementacją). Repozytorium zawiera wyłącznie dokumentację Markdown — kod aplikacji nie został jeszcze utworzony.

## Wizja i problem

Osoby trenujące hybrydowo (np. bieganie + kalistenika) zwykle rozpraszają plan i wyniki między kilka aplikacji, notatki i arkusze. Utrudnia to planowanie tygodnia, prowadzenie treningu bez przełączania się między narzędziami i późniejszy przegląd postępów.

Workout Planner to aplikacja mobilna (Android jako platforma główna, Windows jako dodatkowy cel do wygodnego planowania na komputerze), która obsługuje pełny cykl jednostki treningowej:

| Etap | Rola aplikacji |
|---|---|
| **Przed treningiem** | Planer: dni treningowe, ćwiczenia, serie, jednostki biegowe. |
| **W trakcie treningu** | Podgląd planu, odhaczanie serii, prosty stoper przerw. |
| **Po treningu** | Ręczny zapis wyników, podgląd wykonanych aktywności w kalendarzu. |

Model danych jest projektowany tak, aby dodanie kolejnej dyscypliny (rower, pływanie, siłownia) nie wymagało przebudowy schematu bazy — patrz [ADR-004](ADR/records/004_hybrydowy-model-danych-treningowych.md).

## Zakres

### MVP (Core)

- **Planer treningowy** — tworzenie i edycja planu: dni, ćwiczenia, serie/powtórzenia (kalistenika), jednostki biegowe (dystans, czas, tempo docelowe).
- **Tryb aktywnego treningu** — podgląd planu na dany dzień, odhaczanie wykonanych serii, prosty stoper przerw.
- **Ręczny zapis wyników** — wprowadzenie rezultatów po biegu/treningu (np. dystans, czas, faktyczna liczba powtórzeń, notatki).
- **Prosty kalendarz aktywności** — widok miesięczny/tygodniowy z oznaczeniem wykonanych i zaplanowanych treningów.
- **Offline-first** — wszystkie dane lokalnie na urządzeniu, bez kont użytkowników i bez serwera.
- **Dyscypliny w MVP:** bieganie, kalistenika.

### Funkcje odroczone (Post-MVP / v2+)

- Import danych z zegarka / platform zdrowotnych (np. Google Health Connect).
- Śledzenie trasy biegu przez GPS w trakcie aktywności.
- „Streak” treningowy.
- Cele treningowe (tygodniowe/miesięczne).
- Synchronizacja danych w chmurze (wymaga kont i backendu).
- Kolejne dyscypliny (rower, pływanie, siłownia).

Uzasadnienie podziału: [ADR-001](ADR/records/001_zakres-mvp-i-odroczenie-funkcji.md).

## Stack technologiczny

| Obszar | Wybór | Decyzja |
|---|---|---|
| Język | C# (.NET) | [ADR-002](ADR/records/002_wybor-frameworka-dotnet-maui.md) |
| Framework UI / platformy | .NET MAUI — Android (główny cel), Windows (dodatkowy) | [ADR-002](ADR/records/002_wybor-frameworka-dotnet-maui.md) |
| Baza danych | SQLite (lokalnie, offline-first) | [ADR-003](ADR/records/003_lokalna-baza-sqlite-z-ef-core.md) |
| Dostęp do danych | Entity Framework Core (migracje, LINQ) | [ADR-003](ADR/records/003_lokalna-baza-sqlite-z-ef-core.md) |
| Model danych | Hybrydowy: relacyjny nagłówek treningu + szczegóły dyscypliny w kolumnie JSON | [ADR-004](ADR/records/004_hybrydowy-model-danych-treningowych.md) |
| Architektura aplikacji | MVVM + interfejsy + wbudowane DI .NET MAUI | [ADR-005](ADR/records/005_architektura-mvvm-i-przygotowanie-pod-rozszerzenia.md) |

## Dokumentacja architektury (ADR)

Wszystkie istotne decyzje architektoniczne są zapisywane jako Architecture Decision Records.

- Indeks i instrukcja dodawania nowych decyzji: **[ADR/overview.md](ADR/overview.md)**
- Szablon ADR: [ADR/template.md](ADR/template.md)
- Zasady dla agentów AI (Continuous ADR Generation): [agents.md](agents.md)
