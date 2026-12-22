# [ADR-010] Struktura solucji i migracje EF Core

## Status

Zaakceptowany

## Data

2026-12-22

## Autor

Dymitr Pryputniewicz / GripexSenior

## Kontekst

[ADR-003](003_lokalna-baza-sqlite-z-ef-core.md) ustala, że schemat bazy jest zarządzany wyłącznie migracjami EF Core stosowanymi przy starcie aplikacji. Przegląd architektury (`REVIEW.md`, uwaga do ADR-003 L40) wskazał praktyczne ograniczenie: narzędzie `dotnet ef migrations add` nie działa bezpośrednio na projekcie MAUI z wieloma platformami docelowymi (`net10.0-android`, `net10.0-windows…`) — wymaga projektu z jednym, zwykłym frameworkiem docelowym i możliwości utworzenia `DbContext` w czasie projektowania.

Dodatkowo logika danych i serwisy aplikacyjne ([ADR-013](013_architektura-mvvm-z-serwisami-aplikacyjnymi.md)) powinny być testowalne zwykłym projektem testowym `net10.0`, bez emulatora i bez workloadu MAUI.

**Rozważane alternatywy:**

- **Jeden projekt MAUI ze wszystkim** — odrzucone: brak obsługi `dotnet ef` i utrudnione testy jednostkowe.
- **Dodatkowy target `net10.0` w projekcie MAUI tylko na potrzeby narzędzi** — odrzucone jako obejście, które komplikuje warunkową kompilację i nie rozdziela odpowiedzialności.
- **Wiele bibliotek (Domain / Application / Infrastructure)** — odrzucone jako nadmiarowe dla rozmiaru MVP; podział można wprowadzić później nowym ADR.

## Decyzja

1. **Solucja składa się z trzech projektów:**
   - `WorkoutPlanner.App` — aplikacja .NET MAUI (`net10.0-android`, `net10.0-windows10.0.19041.0`): widoki, ViewModele, rejestracja DI, implementacje usług platformowych (powiadomienia, udostępnianie plików),
   - `WorkoutPlanner.Core` — biblioteka `net10.0`: encje, `WorkoutDbContext`, konfiguracja mapowania, **migracje**, serwisy aplikacyjne i interfejsy usług systemowych,
   - `WorkoutPlanner.Tests` — projekt testowy `net10.0`: testy serwisów (SQLite in-memory) i logiki domenowej.
2. **Migracje:** generowane poleceniem `dotnet ef migrations add <Nazwa> --project WorkoutPlanner.Core`. `WorkoutPlanner.Core` zawiera implementację `IDesignTimeDbContextFactory<WorkoutDbContext>` tworzącą kontekst z tymczasową ścieżką bazy, wyłącznie na potrzeby narzędzi.
3. **Stosowanie migracji:** przy starcie aplikacji, poza wątkiem UI, z ekranem ładowania; przed `Database.Migrate()` wykonywana jest kopia bazy zgodnie z [ADR-011](011_kopie-zapasowe-eksport-i-import-bazy.md). Każda wygenerowana migracja jest przeglądana przed commitem (SQLite może wymagać przebudowy tabeli).
4. **Testy ViewModeli:** jeśli okażą się potrzebne, `WorkoutPlanner.App` może otrzymać dodatkowy target `net10.0` wyłącznie dla projektu testowego — decyzja przy pierwszej takiej potrzebie, bez nowego ADR, o ile nie zmienia podziału projektów.

## Konsekwencje

- **Łatwiejsze:** standardowy przepływ `dotnet ef` bez obejść.
- **Łatwiejsze:** szybkie testy logiki i danych bez emulatora ani workloadu MAUI.
- **Łatwiejsze:** wyraźna granica — `WorkoutPlanner.Core` nie zależy od MAUI, więc nie może przypadkiem użyć API platformy.
- **Trudniejsze:** usługi zależne od platformy (powiadomienia, pliki, preferencje) muszą mieć interfejs w `Core` i implementację w `App`.
- **Ryzyko (akceptowane):** `IDesignTimeDbContextFactory` używa innej ścieżki bazy niż aplikacja — błędna konfiguracja może dać migrację niezgodną z rzeczywistą bazą. Mitygacja: jedna wspólna metoda konfiguracji `DbContextOptions` używana przez fabrykę i aplikację.
