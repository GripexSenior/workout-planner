# Architecture Decision Records (ADR)

## Czym są ADR-y i po co ich używamy

ADR (Architecture Decision Record) to krótki dokument opisujący jedną istotną decyzję architektoniczną: jej kontekst, wybrane rozwiązanie, odrzucone alternatywy oraz konsekwencje.

W tym projekcie ADR-y służą do:

- utrwalenia **powodów** decyzji, a nie tylko ich wyniku — kod pokazuje „co”, ADR wyjaśnia „dlaczego”,
- zapewnienia agentom AI i przyszłym współtwórcom wiążącego kontekstu przed wprowadzeniem zmian,
- świadomego zarządzania długiem technicznym — każda decyzja ma jawnie zapisane koszty i ryzyka,
- śledzenia ewolucji architektury od MVP do kolejnych wersji (decyzje nie są nadpisywane, lecz zastępowane nowymi ADR-ami).

## Jak dodać nowy ADR (dla ludzi i agentów AI)

Jedynym źródłem prawdy dla procedury jest [AGENTS.md](../AGENTS.md):

- kiedy ADR jest wymagany — [sekcja 2](../AGENTS.md#2-kiedy-należy-utworzyć-nowy-adr),
- tworzenie ADR krok po kroku i konwencja nazw plików — [sekcja 3](../AGENTS.md#3-procedura-tworzenia-adr),
- zastępowanie i wycofywanie decyzji — [sekcja 4](../AGENTS.md#4-zastępowanie-i-wycofywanie-decyzji).

W skrócie: skopiuj [template.md](template.md), zapisz w [records/](records/) jako `NNN_tytul-decyzji.md`, uzupełnij sekcje i dodaj wiersz do tabeli poniżej.

## Indeks ADR

| # | Tytuł | Status | Data |
|---|---|---|---|
| 001 | [Zakres MVP i odroczenie funkcji](records/001_zakres-mvp-i-odroczenie-funkcji.md) | Zaakceptowany | 2026-12-17 |
| 002 | [Wybór frameworka .NET MAUI](records/002_wybor-frameworka-dotnet-maui.md) | Zaakceptowany | 2026-12-17 |
| 003 | [Lokalna baza SQLite z EF Core](records/003_lokalna-baza-sqlite-z-ef-core.md) | Zaakceptowany | 2026-12-17 |
| 004 | [Hybrydowy model danych treningowych](records/004_hybrydowy-model-danych-treningowych.md) | Zastąpiony przez ADR-006 | 2026-12-17 |
| 005 | [Architektura MVVM i przygotowanie pod rozszerzenia](records/005_architektura-mvvm-i-przygotowanie-pod-rozszerzenia.md) | Zastąpiony przez ADR-013 | 2026-12-17 |
| 006 | [Relacyjny model danych treningowych (TPH)](records/006_relacyjny-model-danych-tph.md) | Zaakceptowany | 2026-12-22 |
| 007 | [Katalog ćwiczeń](records/007_katalog-cwiczen.md) | Zaakceptowany | 2026-12-22 |
| 008 | [Konwencje danych i identyfikatorów](records/008_konwencje-danych-i-identyfikatorow.md) | Zaakceptowany | 2026-12-22 |
| 009 | [Wersja .NET 10 LTS](records/009_wersja-dotnet-10-lts.md) | Zaakceptowany | 2026-12-22 |
| 010 | [Struktura solucji i migracje EF Core](records/010_struktura-solucji-i-migracje-ef-core.md) | Zaakceptowany | 2026-12-22 |
| 011 | [Kopie zapasowe: eksport i import bazy](records/011_kopie-zapasowe-eksport-i-import-bazy.md) | Zaakceptowany | 2026-12-22 |
| 012 | [Model planu treningowego](records/012_model-planu-treningowego.md) | Zaakceptowany | 2026-12-22 |
| 013 | [Architektura MVVM z serwisami aplikacyjnymi](records/013_architektura-mvvm-z-serwisami-aplikacyjnymi.md) | Zaakceptowany | 2026-12-22 |
| 014 | [Wymagania trybu aktywnego treningu](records/014_wymagania-trybu-aktywnego-treningu.md) | Zaakceptowany | 2026-12-22 |
