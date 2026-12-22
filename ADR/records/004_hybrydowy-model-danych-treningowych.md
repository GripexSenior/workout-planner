# [ADR-004] Hybrydowy model danych treningowych

## Status

Zastąpiony przez [ADR-006](006_relacyjny-model-danych-tph.md)

## Data

2026-12-17

## Autor

Dymitr Pryputniewicz / GripexSenior

## Kontekst

Aplikacja obsługuje w MVP dwie dyscypliny o zupełnie różnej strukturze danych:

- **kalistenika** — lista ćwiczeń, każde z seriami (powtórzenia lub czas, opcjonalnie obciążenie/progresja, przerwa, status wykonania serii),
- **bieganie** — jednostka biegowa (dystans, czas, tempo, ewentualnie odcinki/interwały).

Docelowo mają dochodzić kolejne sporty (rower, pływanie, siłownia), każdy z własną strukturą szczegółów. Jednocześnie część funkcji potrzebuje wspólnego, szybkiego widoku wszystkich aktywności niezależnie od dyscypliny:

- kalendarz aktywności (MVP) — zapytania zakresowe po dacie, typ sportu, status,
- streak i cele treningowe (v2) — agregacje po dacie, liczbie i czasie trwania sesji.

Baza to SQLite z EF Core ([ADR-003](003_lokalna-baza-sqlite-z-ef-core.md)).

**Rozważane alternatywy:**

- **Osobne tabele relacyjne dla każdego sportu** (np. `RunningSessions`, `CalisthenicsSets`) — czystszy SQL i pełna walidacja na poziomie bazy; odrzucone, bo każda nowa dyscyplina wymusza przebudowę schematu, nowe migracje i zmiany w zapytaniach kalendarza (UNION lub dodatkowe złączenia).
- **Jedna płaska tabela z wieloma kolumnami NULL** — prosta w zapytaniach; odrzucona jako nieczytelna, trudna w walidacji (które kolumny są wymagane dla którego sportu) i rosnąca z każdą dyscypliną.

## Decyzja

Stosujemy **model hybrydowy**:

1. **Wspólna tabela relacyjna nagłówka treningu** `WorkoutSession` z kolumnami:
   - `Id` (GUID),
   - `Data` (data i godzina treningu),
   - `TypSportu` (dyskryminator, np. `Running`, `Calisthenics`),
   - `Status` (np. zaplanowany, w trakcie, ukończony, pominięty),
   - `CzasTrwania`,
   - `Notatki`.

   Tabela obsługuje szybkie renderowanie kalendarza i przyszły streak bez odczytu szczegółów. Indeks na `Data` (oraz ewentualnie `Data` + `TypSportu`).

2. **Kolumna JSON** w tej samej tabeli (np. `Szczegoly`) przechowująca **silnie typowany obiekt C#** ze szczegółami specyficznymi dla dyscypliny. W MVP dwa typy szczegółów: kalistenika i bieganie. Serializacja przez `System.Text.Json` z rozróżnieniem typu na podstawie `TypSportu` (mapowanie przez konwerter wartości EF Core lub dedykowaną warstwę serializacji).

3. **Wersjonowanie schematu JSON** — każdy obiekt szczegółów zawiera pole `SchemaVersion`. Przy odczycie starsza wersja jest migrowana w pamięci do bieżącej struktury (upcasting); zapis zawsze w najnowszej wersji.

4. **Dodanie nowej dyscypliny** = nowa wartość `TypSportu` + nowa klasa szczegółów + rejestracja jej w warstwie serializacji. Bez zmian w strukturze tabel.

Przykładowa zawartość kolumny JSON dla biegu (ilustracja struktury, nie kontrakt):

```json
{
  "SchemaVersion": 1,
  "DystansMetry": 8000,
  "CzasSekundy": 2640,
  "Odcinki": []
}
```

## Konsekwencje

- **Łatwiejsze:** dodawanie kolejnych sportów (rower, pływanie, siłownia) bez migracji tabel w bazie.
- **Łatwiejsze:** kalendarz, streak i cele operują na jednej, wąskiej, zindeksowanej tabeli — proste i szybkie zapytania.
- **Łatwiejsze:** szczegóły treningu są w kodzie silnie typowane, co daje walidację na poziomie C# i wsparcie IDE.
- **Trudniejsze:** konieczność wersjonowania schematu JSON (`SchemaVersion`) i utrzymywania kodu upcastingu, aby zachować kompatybilność wsteczną przy zmianach klas.
- **Trudniejsze:** bardziej złożone agregacje szczegółów (np. suma kilometrów w miesiącu, liczba powtórzeń danego ćwiczenia) wykonywane w pamięci w C# lub przez funkcje JSON SQLite (`json_extract`), z ograniczonym wsparciem tłumaczenia LINQ.
- **Trudniejsze:** baza nie wymusza integralności wewnątrz JSON — walidacja wyłącznie w warstwie aplikacji.
- **Ryzyko (akceptowane):** spadek wydajności statystyk przy dużej historii. Mitygacja: jeśli konkretna metryka okaże się krytyczna (np. dystans dla statystyk biegowych), może zostać wyniesiona do kolumny relacyjnej lub tabeli agregatów — decyzja w osobnym ADR.
- **Ryzyko (akceptowane):** błąd w migracji wersji JSON może uniemożliwić odczyt starych sesji. Mitygacja: testy jednostkowe deserializacji dla każdej historycznej wersji schematu.
