# [ADR-008] Konwencje danych i identyfikatorów

## Status

Zaakceptowany

## Data

2026-12-22

## Autor

Dymitr Pryputniewicz / GripexSenior

## Kontekst

Przegląd architektury (`REVIEW.md`) wskazał kilka nierozstrzygniętych kwestii przekrojowych, które dotyczą wszystkich encji i są kosztowne do zmiany po wydaniu aplikacji (zmiana wymaga migracji danych użytkowników):

- mieszanie nazw polskich i angielskich w identyfikatorach (`WorkoutSession` + `TypSportu`, `Data` mylone z ang. *data*),
- brak decyzji o typie identyfikatorów — losowe GUID v4 nie są uporządkowane w czasie,
- SQLite nie ma natywnego typu daty, a provider EF Core nie tłumaczy porównań i sortowania `DateTimeOffset`, podczas gdy kalendarz opiera się na zapytaniach zakresowych po dacie,
- brak reguły dla jednostek — liczby zmiennoprzecinkowe w danych pomiarowych dają błędy zaokrągleń przy sumowaniu i porównaniach.

Konwencje były częścią pierwotnej propozycji [ADR-006](006_relacyjny-model-danych-tph.md) i zostały wydzielone jako osobna decyzja.

**Rozważane alternatywy:**

- **Polskie identyfikatory w kodzie i schemacie** — odrzucone: niespójne z API .NET i bibliotekami, problemy z diakrytyką.
- **Klucze `int` autoinkrementowane** — odrzucone: utrudniają przyszłą synchronizację i scalanie danych z wielu urządzeń.
- **`Guid.NewGuid()` (v4)** — odrzucone: brak uporządkowania w czasie.
- **`DateTimeOffset` dla dat treningów** — odrzucone: brak tłumaczenia porównań i `ORDER BY` w providerze SQLite; kalendarz i tak grupuje po dniu lokalnym.
- **`double`/`decimal` dla dystansu, czasu i obciążenia** — odrzucone: błędy zaokrągleń (`double`) lub brak natywnego wsparcia agregacji w SQLite (`decimal`).

## Decyzja

1. **Nazewnictwo:** identyfikatory w kodzie i w schemacie bazy (klasy, właściwości, tabele, kolumny, wartości enumów) wyłącznie po angielsku. Teksty interfejsu po polsku, w zasobach aplikacji — nie w danych.
2. **Klucze główne:** `Guid` generowany w aplikacji przez `Guid.CreateVersion7()` (wymaga .NET 9+, spełnione przez [ADR-009](009_wersja-dotnet-10-lts.md)). Baza nie generuje identyfikatorów.
3. **Daty i czas:**
   - dzień treningu: `DateOnly` w czasie lokalnym użytkownika (provider SQLite zapisuje go jako tekst ISO `yyyy-MM-dd`, co zachowuje porządek przy porównaniach),
   - godzina: `TimeOnly?`,
   - znaczniki chwil technicznych (np. start aktywnego treningu, [ADR-014](014_wymagania-trybu-aktywnego-treningu.md)): `DateTime` w UTC (`DateTimeKind.Utc`), konwersja do czasu lokalnego wyłącznie w UI,
   - `DateTimeOffset` nie jest używany w kolumnach biorących udział w filtrowaniu lub sortowaniu.
4. **Jednostki:** wartości pomiarowe jako liczby całkowite w jednostkach podstawowych — metry, sekundy, gramy; tempo w sekundach na kilometr. Formatowanie (km, min/km, kg, `mm:ss`) wyłącznie w warstwie prezentacji.
5. **Enumy** zapisywane w bazie jako tekst (konwersja EF Core na `string`), aby zmiana kolejności wartości w kodzie nie zmieniała znaczenia danych, a wyeksportowana baza ([ADR-011](011_kopie-zapasowe-eksport-i-import-bazy.md)) była czytelna.

## Konsekwencje

- **Łatwiejsze:** spójne nazwy w kodzie, bazie i zapytaniach; brak tłumaczeń przy czytaniu schematu.
- **Łatwiejsze:** identyfikatory unikalne globalnie i rosnące w czasie — gotowe pod przyszłą synchronizację (v2+) i scalanie danych.
- **Łatwiejsze:** zapytania zakresowe kalendarza (`Date >= od && Date <= do`) tłumaczone na SQL i obsługiwane indeksem.
- **Łatwiejsze:** dokładne sumy i porównania (kilometry w miesiącu, rekordy) bez błędów zaokrągleń.
- **Trudniejsze:** konwersje jednostek i stref czasowych muszą być konsekwentnie wykonywane w warstwie prezentacji (zalecane wspólne formatery).
- **Trudniejsze:** enumy jako tekst zajmują więcej miejsca niż liczby i wymagają ostrożności przy zmianie nazwy wartości (zmiana nazwy = migracja danych).
- **Ryzyko (akceptowane):** `DateOnly` w czasie lokalnym nie odtwarza dokładnej chwili przy zmianie strefy czasowej (np. podróż). Dla aplikacji treningowej grupującej po dniu jest to zachowanie pożądane.
