# [ADR-009] Wersja .NET 10 LTS

## Status

Zaakceptowany

## Data

2026-12-22

## Autor

Dymitr Pryputniewicz / GripexSenior

## Kontekst

[ADR-002](002_wybor-frameworka-dotnet-maui.md) wybiera .NET MAUI, ale nie określa wersji platformy .NET. Przegląd architektury (`REVIEW.md`, uwaga do `agents.md`) wskazał to jako brak: wsparcie .NET MAUI, EF Core i narzędzi Android jest powiązane z konkretną wersją .NET, a część decyzji zależy od minimalnej wersji API (np. `Guid.CreateVersion7()` z [ADR-008](008_konwencje-danych-i-identyfikatorow.md) wymaga .NET 9+).

.NET 10 jest wydaniem LTS (Long Term Support, 3 lata wsparcia od listopada 2025). Projekt rozwija jedna osoba — częste podnoszenie wersji platformy to koszt bez wartości funkcjonalnej.

**Rozważane alternatywy:**

- **Wersje STS (np. .NET 11)** — odrzucone: 2 lata wsparcia (od .NET 9 — wcześniej 18 miesięcy) wymuszają częstsze migracje, bez funkcji potrzebnych w MVP.
- **.NET 8 LTS** — odrzucone: koniec wsparcia w listopadzie 2026, brak `Guid.CreateVersion7()`.

## Decyzja

1. Platforma docelowa: **.NET 10 LTS**.
2. Projekty:
   - aplikacja MAUI: `net10.0-android` (platforma główna) i `net10.0-windows10.0.19041.0` (platforma dodatkowa),
   - biblioteki i testy: `net10.0` ([ADR-010](010_struktura-solucji-i-migracje-ef-core.md)).
3. Pakiety infrastrukturalne (EF Core, `Microsoft.Data.Sqlite`) w głównej wersji 10.x, zgodnej z platformą.
4. Minimalna wersja Androida: domyślna dla szablonu .NET MAUI 10; ewentualne podniesienie wymaga nowego ADR.
5. **Podnoszenie wersji:** aktualizacje poprawek (10.0.x) na bieżąco; przejście na kolejną wersję główną planowane przy następnym wydaniu LTS lub wcześniej, jeśli wymusi to koniec wsparcia workloadu .NET MAUI albo wymagania Google Play (docelowe API Androida). Każda zmiana wersji głównej = nowy ADR.

## Konsekwencje

- **Łatwiejsze:** najdłuższe dostępne okno wsparcia platformy przy jednej migracji.
- **Łatwiejsze:** dostęp do API wymaganych przez inne decyzje (`Guid.CreateVersion7()`, `DateOnly`/`TimeOnly`, `TimeProvider`).
- **Łatwiejsze:** spójna wersja EF Core 10 i narzędzi `dotnet ef`.
- **Trudniejsze:** funkcje i poprawki wprowadzane w wersjach STS są dostępne dopiero po przejściu na kolejne LTS.
- **Ryzyko (akceptowane):** polityka wsparcia workloadu .NET MAUI jest publikowana odrębnie od .NET i może oznaczać krótsze okno niż LTS samego .NET; dodatkowo Google Play okresowo podnosi wymagane docelowe API Androida. Mitygacja: przed każdym wydaniem sprawdzać daty końca wsparcia MAUI i wymagania Google Play.
