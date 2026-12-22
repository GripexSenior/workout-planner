# [ADR-012] Model planu treningowego

## Status

Zaakceptowany

## Data

2026-12-22

## Autor

Dymitr Pryputniewicz / GripexSenior

## Kontekst

**Ten ADR doprecyzowuje zakres MVP z [ADR-001](001_zakres-mvp-i-odroczenie-funkcji.md)** w obszarze „planera treningowego”: określa, czym jest plan w MVP, dodaje do MVP funkcję kopiowania dnia/tygodnia oraz wprost przesuwa szablony cykliczne i interwały biegowe do v2+. Treść ADR-001 pozostaje bez zmian.

Przegląd architektury (`REVIEW.md`, uwaga blokująca do ADR-003 L21) wskazał, że łańcuch „plan → dni → pozycje planu → sesje treningowe” nie jest nigdzie zdefiniowany. Otwarte pytania:

- czy plan to szablon (np. tydzień powtarzany cyklicznie), z którego generowane są sesje, czy po prostu sesje ze statusem „zaplanowany”,
- jak przechowywane jest „planowane” vs „wykonane”.

Drugie pytanie rozstrzyga [ADR-006](006_relacyjny-model-danych-tph.md): wartości planowane i faktyczne leżą w tych samych wierszach. Pozostaje decyzja o samym planie.

**Rozważane alternatywy:**

- **Szablony tygodnia powtarzane cyklicznie, generujące sesje `Planned`, już w MVP** — odrzucone: wymaga dodatkowych encji (szablon, dzień szablonu, pozycje), reguł generowania (horyzont, edycja szablonu a już wygenerowane sesje, wyjątki) — znaczny koszt przed weryfikacją, jak plan jest używany w praktyce.
- **Wyłącznie sesje `Planned` bez kopiowania** — odrzucone: ręczne układanie każdego tygodnia od zera jest uciążliwe przy powtarzalnym planie.

## Decyzja

1. **Plan w MVP = zbiór sesji o statusie `Planned`** (model z ADR-006). Nie istnieje osobna encja planu ani szablonu.
2. **Kopiowanie dnia:** wszystkie sesje z wybranego dnia są kopiowane na wskazany dzień docelowy.
3. **Kopiowanie tygodnia:** wszystkie sesje z tygodnia źródłowego (poniedziałek–niedziela) są kopiowane do wskazanego tygodnia docelowego z zachowaniem dnia tygodnia.
4. **Zasady kopii:**
   - nowe identyfikatory (`Guid.CreateVersion7()`), status `Planned`, data docelowa, `StartTime` i `Notes` kopiowane,
   - kopiowane są wyłącznie wartości planowane (bieg: `Planned*`/`TargetPace*`; kalistenika: `SessionExercise` z kolejnością i przerwą oraz `SetEntry` z wartościami `Planned*`); wartości faktyczne, `DurationSeconds` i `IsCompleted` pozostają puste,
   - jeżeli sesja źródłowa nie ma wartości planowanych, a ma faktyczne (np. trening wpisany bez planu), wartości faktyczne stają się planowanymi w kopii — umożliwia to „powtórz ten trening”,
   - ćwiczenia zarchiwizowane ([ADR-007](007_katalog-cwiczen.md)) są kopiowane (zachowanie FK), a UI informuje o ich obecności,
   - sesje w dniu docelowym nie są nadpisywane — kopie są dodawane obok istniejących.
5. **Sesje `Planned` z przeszłości** nie zmieniają statusu automatycznie; UI prezentuje je jako zaległe, a użytkownik może je oznaczyć jako `Skipped`, uzupełnić wyniki lub usunąć.
6. **Odroczone do v2+:** szablony cykliczne (nowe tabele z FK do `Exercise`, generujące sesje `Planned`) oraz odcinki/interwały biegowe (`RunSegment`). W MVP bieganie obejmuje wyłącznie bieg ciągły (dystans, czas, tempo docelowe).

## Konsekwencje

- **Łatwiejsze:** brak dodatkowych encji i reguł generowania — kalendarz, tryb treningu i zapis wyników operują na jednym typie danych.
- **Łatwiejsze:** edycja jednej zaplanowanej sesji nie wpływa na inne (brak powiązania z szablonem).
- **Łatwiejsze:** „powtórz trening” i powtarzalny tydzień dostępne jedną akcją.
- **Trudniejsze:** zmiana powtarzalnego planu wymaga edycji przyszłych sesji osobno lub ponownego kopiowania tygodnia.
- **Trudniejsze:** brak interwałów biegowych w MVP — treningi interwałowe opisywane w notatkach.
- **Ryzyko (akceptowane):** wprowadzenie szablonów w v2 wymaga decyzji, jak traktować sesje utworzone wcześniej przez kopiowanie (pozostają niezależnymi sesjami). Mitygacja: osobny ADR przy wprowadzaniu szablonów.
