# [ADR-006] Relacyjny model danych treningowych (TPH)

## Status

Proponowany

## Data

2026-12-19

## Autor

Szymon Łuczak

## Kontekst

ADR zastępuje [ADR-004](004_hybrydowy-model-danych-treningowych.md) (hybrydowy model: relacyjny nagłówek `WorkoutSession` + szczegóły dyscypliny w kolumnie JSON).

Głównym argumentem ADR-004 było uniknięcie zmian schematu przy dodawaniu kolejnych dyscyplin. Analiza przed implementacją wykazała, że koszt tego rozwiązania jest ponoszony stale, a zysk — rzadko:

- **Dodanie dyscypliny to rzadkie zdarzenie** (v2+: rower, pływanie, siłownia). Migracje EF Core są generowane automatycznie ([ADR-003](003_lokalna-baza-sqlite-z-ef-core.md)), więc „zmiana schematu” oznacza jedną wygenerowaną migrację, a nie ręczną przebudowę.
- **Kolumna JSON wymaga stałego utrzymania**: `ValueConverter` + `ValueComparer` (bez komparatora EF Core nie wykrywa zmian wewnątrz mutowalnego obiektu, np. odhaczenia serii), pole `SchemaVersion`, kod upcastingu i testy dla każdej historycznej wersji.
- **Dyskryminator nie trafia do konwertera**: `ValueConverter` widzi tylko swoją kolumnę, więc rozróżnienie typu na podstawie `TypSportu` (ADR-004, pkt 2) wymaga duplikowania dyskryminatora w JSON lub ręcznej deserializacji w repozytorium.
- **Brak zapytań o szczegóły**: postęp w ćwiczeniu, suma kilometrów w miesiącu czy historia serii wymagają `json_extract` lub ładowania wszystkiego do pamięci. Przegląd postępów jest częścią wizji produktu (README).
- **Kalistenika jest z natury relacyjna**: sesja → ćwiczenie → serie. Bez katalogu ćwiczeń nazwy są tekstem w JSON — literówki i zmiany nazw rozbijają historię.
- **Trimming na Androidzie**: polimorficzna deserializacja `System.Text.Json` wymaga dodatkowo source generatora, by nie zawodziła w buildach Release.

Implementacja jeszcze nie istnieje — brak danych użytkowników do migracji, więc zmiana modelu jest teraz najtańsza.

**Rozważane alternatywy:**

- **Pozostawienie ADR-004 (nagłówek + JSON)** — odrzucone z powodów opisanych wyżej.
- **TPT (tabela na typ, złączenia z tabelą bazową)** — odrzucone: każde zapytanie o podtyp wymaga JOIN, a przy dwóch–pięciu dyscyplinach z kilkoma polami każda nie daje przewagi nad TPH.
- **TPC (osobna, pełna tabela na każdą dyscyplinę)** — odrzucone: kalendarz wymagałby `UNION` po wszystkich tabelach, czyli dokładnie tego, czego ADR-004 słusznie chciał uniknąć.
- **Ręczna płaska tabela z kolumnami NULL** — odrzucone w ADR-004 jako trudna w walidacji; TPH daje ten sam układ fizyczny, ale z typowanymi podklasami C# zarządzanymi przez EF Core.

## Decyzja

Dane treningowe są modelowane **relacyjnie**, z dziedziczeniem **TPH (Table-per-Hierarchy)** EF Core dla sesji.

1. **`WorkoutSession`** (abstrakcyjna klasa bazowa, jedna tabela):
   - `Id` — `Guid`, generowany przez `Guid.CreateVersion7()`,
   - `Date` — `DateOnly`, dzień treningu w czasie lokalnym użytkownika (kalendarz grupuje po dniu, niezależnie od strefy czasowej),
   - `StartTime` — `TimeOnly?`, opcjonalna godzina,
   - `SportType` — dyskryminator TPH (`Running`, `Calisthenics`),
   - `Status` — enum (`Planned`, `InProgress`, `Completed`, `Skipped`),
   - `DurationSeconds` — `int?`,
   - `Notes` — `string?`.

   Indeksy: `Date` oraz `(Date, SportType)`.

2. **`RunningSession : WorkoutSession`** — kolumny w tej samej tabeli, wartości planowane i faktyczne obok siebie:
   - `PlannedDistanceMeters`, `PlannedDurationSeconds`, `TargetPaceSecondsPerKm` (`int?`),
   - `ActualDistanceMeters`, `ActualDurationSeconds` (`int?`).

3. **`CalisthenicsSession : WorkoutSession`** — szczegóły w tabelach podrzędnych:
   - **`SessionExercise`**: `Id`, `SessionId` (FK, kaskadowe usuwanie), `ExerciseId` (FK), `Order`, `RestSeconds`,
   - **`SetEntry`**: `Id`, `SessionExerciseId` (FK, kaskadowe usuwanie), `Order`, `PlannedReps?`, `PlannedDurationSeconds?`, `ActualReps?`, `ActualDurationSeconds?`, `AddedWeightGrams?`, `IsCompleted`.

4. **`Exercise`** — katalog ćwiczeń: `Id`, `Name` (unikalny), `MeasureType` (`Reps` / `Time`), `IsArchived`. Ćwiczeń używanych w historii nie usuwa się — archiwizuje się je (FK z `SessionExercise` bez kaskady).

5. **Zasady wspólne:**
   - identyfikatory w kodzie i schemacie bazy wyłącznie po angielsku,
   - jednostki jako liczby całkowite w jednostkach podstawowych (metry, sekundy, gramy) — bez liczb zmiennoprzecinkowych w danych pomiarowych; formatowanie (km, min/km, kg) wyłącznie w warstwie prezentacji,
   - zaplanowany trening to sesja o statusie `Planned`; wartości faktyczne uzupełniane są podczas lub po treningu.

6. **Dodanie nowej dyscypliny** = nowa podklasa `WorkoutSession` (+ ewentualne tabele podrzędne) + migracja wygenerowana przez EF Core.

**Poza zakresem tej decyzji:** szablony planów (np. tydzień treningowy powtarzany cyklicznie, generujący sesje `Planned`) oraz odcinki/interwały biegowe — wymagają osobnych ADR-ów. Model nie blokuje żadnego z nich: szablony to nowe tabele z FK do `Exercise`, interwały — tabela `RunSegment` podrzędna do `RunningSession`.

## Konsekwencje

- **Łatwiejsze:** zapytania o postępy i statystyki (historia serii danego ćwiczenia, kilometry w miesiącu) w czystym LINQ, tłumaczone na SQL i wykonywane w bazie.
- **Łatwiejsze:** kalendarz nadal czyta jedną zindeksowaną tabelę `WorkoutSession`, bez złączeń i bez odczytu szczegółów.
- **Łatwiejsze:** integralność wymuszana przez bazę (klucze obce, unikalność nazw ćwiczeń, kaskadowe usuwanie) zamiast wyłącznie w kodzie aplikacji.
- **Łatwiejsze:** brak `ValueConverter`/`ValueComparer`, `SchemaVersion`, kodu upcastingu i source generatora JSON — śledzenie zmian EF Core działa standardowo (odhaczenie serii = zmiana jednego wiersza `SetEntry`).
- **Łatwiejsze:** katalog ćwiczeń porządkuje historię i umożliwia jej przegląd mimo zmiany nazwy ćwiczenia.
- **Trudniejsze:** każda nowa dyscyplina wymaga migracji schematu; tabela `WorkoutSession` rośnie o kolumny podklas, puste (`NULL`) dla pozostałych dyscyplin.
- **Trudniejsze:** kolumny podklas muszą być w bazie nullowalne — wymagalność pól konkretnej dyscypliny jest walidowana w C#, nie przez `NOT NULL`.
- **Trudniejsze:** ładowanie sesji kalistenicznej wymaga `Include` dla `SessionExercise` i `SetEntry`.
- **Ryzyko (akceptowane):** przy wielu dyscyplinach z wieloma polami tabela TPH staje się szeroka. Mitygacja: dyscypliny z rozbudowanymi szczegółami mogą trzymać je w tabelach podrzędnych (jak kalistenika), a przy realnym problemie możliwa zmiana strategii mapowania dla wybranej podklasy — w osobnym ADR.
- **Ryzyko (akceptowane):** migracje SQLite zmieniające istniejące kolumny wymagają przebudowy tabeli. Mitygacja: przegląd każdej wygenerowanej migracji oraz kopia pliku bazy przed `Database.Migrate()`.
