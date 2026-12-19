# Architecture Decision Records (ADR)

## Czym są ADR-y i po co ich używamy

ADR (Architecture Decision Record) to krótki dokument opisujący jedną istotną decyzję architektoniczną: jej kontekst, wybrane rozwiązanie, odrzucone alternatywy oraz konsekwencje.

W tym projekcie ADR-y służą do:

- utrwalenia **powodów** decyzji, a nie tylko ich wyniku — kod pokazuje „co”, ADR wyjaśnia „dlaczego”,
- zapewnienia agentom AI i przyszłym współtwórcom wiążącego kontekstu przed wprowadzeniem zmian,
- świadomego zarządzania długiem technicznym — każda decyzja ma jawnie zapisane koszty i ryzyka,
- śledzenia ewolucji architektury od MVP do kolejnych wersji (decyzje nie są nadpisywane, lecz zastępowane nowymi ADR-ami).

Zasady pracy agentów AI z ADR-ami: [../agents.md](../agents.md).

## Jak dodać nowy ADR (dla ludzi i agentów AI)

1. **Ustal numer** — weź najwyższy numer z tabeli `Indeks ADR` poniżej i dodaj 1. Zapisz go trzycyfrowo (np. `006`).
2. **Skopiuj szablon** — skopiuj [template.md](template.md).
3. **Zapisz plik** w katalogu [records/](records/) pod nazwą `NNN_tytul-decyzji.md`:
   - małe litery, bez polskich znaków diakrytycznych,
   - słowa oddzielone myślnikami, numer oddzielony od tytułu podkreślnikiem,
   - przykład: `006_integracja-z-google-health-connect.md`.
4. **Uzupełnij sekcje** — `Status`, `Data`, `Autor`, `Kontekst` (z rozważanymi alternatywami), `Decyzja`, `Konsekwencje` (lista: co łatwiejsze, co trudniejsze, akceptowane ryzyka). Nowy ADR ma status `Proponowany` do czasu zatwierdzenia.
5. **Dodaj wiersz do tabeli** `Indeks ADR` z linkiem względnym `records/NNN_tytul-decyzji.md`, statusem i datą.
6. **Zweryfikuj link** — kliknij go lub porównaj z nazwą pliku znak po znaku.
7. **Zastępowanie decyzji** — jeśli nowy ADR zmienia wcześniejszą decyzję, w starym ADR ustaw status `Zastąpiony przez ADR-NNN` i zaktualizuj jego wiersz w tabeli. Treści zaakceptowanych ADR-ów nie edytuje się merytorycznie.

## Indeks ADR

| # | Tytuł | Status | Data |
|---|---|---|---|
| 001 | [Zakres MVP i odroczenie funkcji](records/001_zakres-mvp-i-odroczenie-funkcji.md) | Zaakceptowany | 2026-12-17 |
| 002 | [Wybór frameworka .NET MAUI](records/002_wybor-frameworka-dotnet-maui.md) | Zaakceptowany | 2026-12-17 |
| 003 | [Lokalna baza SQLite z EF Core](records/003_lokalna-baza-sqlite-z-ef-core.md) | Zaakceptowany | 2026-12-17 |
| 004 | [Hybrydowy model danych treningowych](records/004_hybrydowy-model-danych-treningowych.md) | Zaakceptowany | 2026-12-17 |
| 005 | [Architektura MVVM i przygotowanie pod rozszerzenia](records/005_architektura-mvvm-i-przygotowanie-pod-rozszerzenia.md) | Zaakceptowany | 2026-12-17 |
| 006 | [Relacyjny model danych treningowych (TPH)](records/006_relacyjny-model-danych-tph.md) | Proponowany | 2026-12-19 |
