# [ADR-003] Lokalna baza SQLite z EF Core

## Status

Zaakceptowany

## Data

2026-12-17

## Autor

Dymitr Pryputniewicz / GripexSenior

## Kontekst

Zgodnie z [ADR-001](001_zakres-mvp-i-odroczenie-funkcji.md) aplikacja w MVP działa offline-first, bez kont i serwera. Wszystkie dane (plany, sesje treningowe, wyniki) muszą być trwale przechowywane na urządzeniu z Androidem oraz na Windowsie ([ADR-002](002_wybor-frameworka-dotnet-maui.md)).

Wymagania wobec warstwy danych:

- relacje między encjami (plan → dni → pozycje planu → sesje treningowe),
- wydajne zapytania zakresowe po dacie (kalendarz aktywności),
- obsługa kolumny JSON ze szczegółami dyscypliny ([ADR-004](004_hybrydowy-model-danych-treningowych.md)),
- bezpieczna ewolucja schematu między wersjami aplikacji bez utraty danych użytkownika,
- znajomość narzędzia przez autora.

**Rozważane alternatywy:**

- **`sqlite-net-pcl`** — lekki, popularny w Xamarin/MAUI mikro-ORM; odrzucony z powodu braku wbudowanego mechanizmu migracji (ręczne skrypty `ALTER TABLE`) i ograniczonej obsługi relacji.
- **`LiteDB`** — wbudowana baza dokumentowa .NET; odrzucona przez mniejszy ekosystem i mniejszą liczbę wdrożeń na Androidzie oraz słabszą pracę przy równoległych operacjach w tle (istotne w v2: import z zegarka, zapis punktów GPS).
- **Baza chmurowa (np. Firebase, Supabase)** — odrzucona: wymaga kont i sieci, wprowadza zbędną złożoność w MVP i jest sprzeczna z założeniem offline-first.

## Decyzja

Dane są przechowywane lokalnie w bazie **SQLite** z wykorzystaniem ORM **Entity Framework Core** (provider `Microsoft.EntityFrameworkCore.Sqlite`). W MVP nie istnieje zewnętrzny backend.

Zasady:

- plik bazy w katalogu danych aplikacji (`FileSystem.AppDataDirectory`),
- schemat zarządzany wyłącznie migracjami EF Core, stosowanymi przy starcie aplikacji,
- `DbContext` nie jest używany bezpośrednio w ViewModelach — dostęp przez interfejsy repozytoriów/serwisów ([ADR-005](005_architektura-mvvm-i-przygotowanie-pod-rozszerzenia.md)),
- krótko żyjące instancje `DbContext` (np. przez `IDbContextFactory`), aby uniknąć problemów ze współbieżnością i śledzeniem zmian w długo żyjących ekranach.

## Konsekwencje

- **Łatwiejsze:** wykorzystanie doświadczenia autora z EF Core; pełny LINQ zamiast ręcznego SQL.
- **Łatwiejsze:** czytelne mapowanie relacji i nawigacji między encjami.
- **Łatwiejsze:** automatyczne migracje schematu — bezpieczne aktualizacje aplikacji bez utraty danych w kolejnych wersjach.
- **Łatwiejsze:** SQLite jest dostępny na wszystkich platformach MAUI i działa bez sieci.
- **Trudniejsze:** nieco wolniejszy cold start (budowa modelu EF Core przy pierwszym użyciu) i większy rozmiar paczki APK niż przy `sqlite-net-pcl`.
- **Trudniejsze:** ograniczenia SQLite w migracjach (część operacji `ALTER` wymaga przebudowy tabeli — EF Core robi to automatycznie, ale migracje trzeba przeglądać).
- **Ryzyko (akceptowane):** problemy z trimmingiem/AOT na Androidzie przy refleksji EF Core. Mitygacja: testy buildów Release od wczesnej fazy, w razie potrzeby EF Core Compiled Models.
- **Ryzyko (akceptowane):** wydajność startu. Mitygacja: późniejsza optymalizacja przez **EF Core Compiled Models** oraz opóźnione stosowanie migracji poza wątkiem UI.
