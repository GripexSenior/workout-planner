# [ADR-007] Katalog ćwiczeń

## Status

Zaakceptowany

## Data

2026-12-22

## Autor

Dymitr Pryputniewicz / GripexSenior

## Kontekst

**Ten ADR doprecyzowuje i rozszerza zakres MVP z [ADR-001](001_zakres-mvp-i-odroczenie-funkcji.md).** ADR-001 wymienia w planerze „ćwiczenia”, ale nie określa, czy są one wolnym tekstem, czy elementem zarządzanego katalogu. Ta decyzja dodaje do MVP zarządzany katalog ćwiczeń (dodawanie, zmiana nazwy, archiwizacja). Treść ADR-001 pozostaje bez zmian.

Przegląd architektury (`REVIEW.md`, uwaga do ADR-003 L21) wskazał, że jeśli nazwy ćwiczeń będą tylko tekstem w szczegółach sesji, literówki i zmiany nazw rozbiją historię, a przegląd postępów w danym ćwiczeniu stanie się niemożliwy. Katalog był częścią pierwotnej propozycji [ADR-006](006_relacyjny-model-danych-tph.md) i został wydzielony jako osobna decyzja.

Problem unikalności: SQLite domyślnie porównuje tekst z uwzględnieniem wielkości liter, a kolacja `NOCASE` i funkcja `lower()` obsługują wyłącznie znaki ASCII. „Podciąganie” i „PODCIĄGANIE” nie zostałyby uznane za duplikat przez samą bazę.

**Rozważane alternatywy:**

- **Nazwy ćwiczeń jako tekst w `SessionExercise`** — odrzucone: rozbija historię przy literówkach i zmianach nazw.
- **Unikalność przez kolację `NOCASE`** — odrzucone: nie obsługuje polskich znaków diakrytycznych.
- **Unikalność wyłącznie w kodzie C#** — odrzucone: brak gwarancji na poziomie bazy (np. przy imporcie lub błędzie w kodzie).
- **Katalog wstępnie wypełniony (seed) typowymi ćwiczeniami** — odrzucone: użytkownik i tak dostosowuje nazwy i warianty do własnej praktyki, a seed wymaga utrzymania listy, tłumaczeń i migracji danych przy jej zmianach.

## Decyzja

1. **Encja `Exercise`** (tabela katalogu):
   - `Id` — `Guid` (v7, [ADR-008](008_konwencje-danych-i-identyfikatorow.md)),
   - `Name` — nazwa wyświetlana, przycięta z białych znaków na brzegach, wymagana, maks. 100 znaków,
   - `NormalizedName` — `Name` po `Trim()` i `ToLowerInvariant()` w C#, z **indeksem UNIQUE**,
   - `MeasureType` — `Reps` (powtórzenia) lub `Time` (czas),
   - `IsArchived` — `bool`.
2. **Normalizacja wyłącznie w C#** (warstwa serwisu przy każdym zapisie), nie przez funkcje SQLite. Znaki diakrytyczne nie są usuwane — „pompki” i „pómpki” to różne nazwy.
3. **Katalog jest pusty przy pierwszym uruchomieniu.** UI pokazuje stan pusty z akcją dodania ćwiczenia; ćwiczenie można też utworzyć bezpośrednio podczas układania planu.
4. **Zmiana nazwy** aktualizuje `Name` i `NormalizedName`; historia pozostaje spójna dzięki kluczowi obcemu z `SessionExercise`.
5. **Usuwanie:** ćwiczenie używane w jakiejkolwiek sesji nie może zostać usunięte — można je zarchiwizować (FK z `SessionExercise` bez kaskady, `DeleteBehavior.Restrict`). Zarchiwizowane ćwiczenia są ukryte w listach wyboru, ale widoczne w historii; archiwizację można cofnąć. Ćwiczenie nieużywane można usunąć trwale.
6. **Zmiana `MeasureType`** jest zablokowana dla ćwiczeń używanych w historii (zmieniłaby znaczenie zapisanych serii).

## Konsekwencje

- **Łatwiejsze:** spójna historia i przegląd postępów per ćwiczenie, niezależnie od zmian nazwy.
- **Łatwiejsze:** baza gwarantuje brak duplikatów różniących się wielkością liter, także dla polskich znaków.
- **Łatwiejsze:** brak listy seed do utrzymywania i migrowania.
- **Trudniejsze:** pierwsze uruchomienie wymaga od użytkownika ręcznego zbudowania katalogu — dłuższy czas do pierwszego planu.
- **Trudniejsze:** dodatkowy ekran zarządzania katalogiem i logika archiwizacji w MVP.
- **Ryzyko (akceptowane):** `ToLowerInvariant()` nie łączy wariantów zapisu (np. „pull-up” vs „pull up”). Mitygacja: podpowiadanie istniejących nazw podczas wpisywania.
