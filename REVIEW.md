# Review: dokumentacja architektury (commit 4e8935f)

## Komentarz ogólny

Solidna baza: ADR-y mają uczciwie spisane konsekwencje i ryzyka, zakres MVP jest wąski, a `SchemaVersion` + testy deserializacji historycznych wersji to dojrzałe podejście. Poniżej uwagi, które warto rozstrzygnąć przed pierwszą linią kodu — dwie pierwsze (Windows bez synchronizacji, brak modelu planu) blokują resztę.

---

## README.md

### L9 — 🔴 blokujące
> Windows jako dodatkowy cel do wygodnego planowania na komputerze

To się kłóci z ADR-001 (L58): dane Androida i Windowsa nie są współdzielone. Plan utworzony na PC nigdy nie trafi na telefon, na którym odbywa się trening — więc główny use-case Windowsa w MVP nie działa.

Propozycja (jedna z dwóch):
- usunąć Windows z MVP (przy okazji odpada koszt adaptacyjnych layoutów z ADR-002 L46), albo
- dodać do MVP ręczny eksport/import (JSON lub kopia pliku `.db`) — to jednocześnie mityguje ryzyko utraty danych z ADR-001 L59.

W obu przypadkach: nowy ADR.

---

## ADR/records/001_zakres-mvp-i-odroczenie-funkcji.md

### L59 — 🟡
> Mitygacja do rozważenia w osobnym ADR: lokalny eksport/import

Przy aplikacji bez backendu to jedyna ochrona przed utratą całej historii (reset telefonu, zmiana urządzenia, nieudana migracja). Sugeruję przenieść do MVP — koszt jest niski (kopia pliku SQLite przez share sheet), a powiązanie z komentarzem do README L9 jest bezpośrednie.

---

## ADR/records/003_lokalna-baza-sqlite-z-ef-core.md

### L21 — 🔴 blokujące
> relacje między encjami (plan → dni → pozycje planu → sesje treningowe)

Ten łańcuch nie jest nigdzie zdefiniowany — ADR-004 opisuje wyłącznie `WorkoutSession`. Brakuje decyzji:
- Czy plan to szablon (np. tydzień powtarzany cyklicznie), z którego generowane są sesje, czy po prostu sesje ze statusem „zaplanowany”?
- Jak przechowywane jest „planowane” vs „wykonane” (3×10 planowane, 3×8 zrobione)?
- Czy istnieje katalog ćwiczeń? Jeśli nazwy ćwiczeń będą tylko stringami w JSON, literówki i zmiany nazw rozbiją historię, a przegląd postępów (README, sekcja „Wizja”) stanie się niemożliwy.

Proponuję osobny ADR „Model planu treningowego i katalog ćwiczeń”.

### L40 — 🟡
> schemat zarządzany wyłącznie migracjami EF Core, stosowanymi przy starcie aplikacji

Dwie praktyczne uwagi:
1. `dotnet ef migrations add` nie działa bezpośrednio na multi-targetowanym projekcie MAUI. Typowy układ: `DbContext` i migracje w osobnej bibliotece `net10.0` + `IDesignTimeDbContextFactory`. Warto to zapisać w decyzji, bo wpływa na strukturę solucji.
2. Przed `Database.Migrate()` kopia pliku bazy (np. `app.db.bak`). Bez serwera nieudana migracja = nieodwracalna utrata danych użytkownika.

### L52 — 🟡
> problemy z trimmingiem/AOT na Androidzie przy refleksji EF Core

Ten sam problem dotyczy `System.Text.Json` z ADR-004 — polimorficzna deserializacja po trimmingu potrafi wywalić się dopiero w buildzie Release. Proponuję dopisać do decyzji: serializacja szczegółów przez source generator (`JsonSerializerContext`).

### (brak) — 🟡 daty
SQLite nie ma natywnego typu daty, a provider EF Core nie tłumaczy porównań/sortowania `DateTimeOffset` — a kalendarz opiera się właśnie na zapytaniach zakresowych po dacie. Warto rozstrzygnąć tu albo w ADR-004:
- dzień treningu jako `DateOnly` (kalendarz grupuje po dniu lokalnym, niezależnie od strefy) + ewentualnie godzina,
- albo `DateTime` w UTC z jawną konwersją do lokalnego w UI.

---

## ADR/records/004_hybrydowy-model-danych-treningowych.md

### L40–L45 — 🟢 nit
> `Data`, `TypSportu`, `CzasTrwania`, `Notatki`, `Szczegoly`

Mieszanie nazw polskich i angielskich (`WorkoutSession` + `TypSportu`, `Running` + `DystansMetry`). Proponuję ustalić teraz angielskie identyfikatory w kodzie i w schemacie JSON — po wydaniu zmiana nazw w JSON to podbicie `SchemaVersion` i upcasting. Dodatkowo `Data` w kodzie jest mylące (ang. *data*).

### L39 — 🟢 nit
> `Id` (GUID)

Warto doprecyzować `Guid.CreateVersion7()` (.NET 9+) — rosnące identyfikatory pomagają przy sortowaniu i przyszłej synchronizacji (ADR-001 L60).

### L48 — 🔴 blokujące
> Serializacja przez `System.Text.Json` z rozróżnieniem typu na podstawie `TypSportu` (mapowanie przez konwerter wartości EF Core …)

W tej formie się nie da: `ValueConverter` widzi wyłącznie swoją kolumnę, nie ma dostępu do `TypSportu`. Opcje:
- dyskryminator wewnątrz JSON (`[JsonPolymorphic]` / `[JsonDerivedType]`, pole `$type`), a `TypSportu` jako zdenormalizowana kopia do zapytań — wtedy potrzebna walidacja zgodności obu,
- deserializacja w warstwie repozytorium (kolumna jako `string`, mapowanie ręczne).

Druga pułapka: przy konwerterze na mutowalnym obiekcie trzeba dodać `ValueComparer`. Bez niego EF nie wykryje zmiany wewnątrz obiektu (np. odhaczenia serii) i `SaveChanges()` po cichu nic nie zapisze.

`ToJson()` (owned/complex types) nie jest alternatywą — nie wspiera polimorfizmu.

---

## ADR/records/005_architektura-mvvm-i-przygotowanie-pod-rozszerzenia.md

### L41 — 🟢 sugestia
> dostęp do danych: interfejsy repozytoriów/serwisów

`DbContext` już jest repozytorium + unit of work. Generyczne repozytoria nad nim to warstwa, która tylko przepisuje wywołania. Sugeruję serwisy aplikacyjne (np. `IWorkoutService`) korzystające z `IDbContextFactory` — testowalność zostaje (fake serwisu w testach ViewModeli, SQLite in-memory w testach serwisów).

### L42 — 🟢 sugestia
> abstrakcja rejestracji/importu treningu — wspólny kontrakt źródła aktywności

Interfejs z jedną implementacją projektowany pod integracje, których jeszcze nie znamy — ADR sam to nazywa ryzykiem. Proponuję nie tworzyć go w MVP i wydzielić przy pierwszej realnej integracji (Health Connect), kiedy będzie wiadomo, jak wygląda kontrakt.

### L43 — 🟡
> usługi systemowe (czas/stoper, nawigacja, powiadomienia)

Tryb aktywnego treningu to technicznie najtrudniejsza część MVP, a nie ma dla niej wymagań:
- stoper liczony od zapisanego znacznika startu, nie przez ticki timera (wygaszony ekran / Doze zatrzymują ticki),
- sygnał końca przerwy przy zablokowanym ekranie → lokalne powiadomienie / `AlarmManager`,
- każde odhaczenie serii zapisywane od razu do bazy — Android może ubić proces w tle.

Warto dopisać jako wymagania niefunkcjonalne (tu albo w osobnym ADR).

---

## ADR/overview.md

### L16 — 🟢 nit
> Jak dodać nowy ADR (dla ludzi i agentów AI)

Ta sama procedura jest w `agents.md` (sekcja 3) — dwa źródła prawdy się rozjadą. Proponuję zostawić ją w jednym miejscu i linkować.

---

## agents.md

### L1 — 🟢 nit
Konwencja dla narzędzi to `AGENTS.md` (wielkie litery); Claude Code czyta `CLAUDE.md`. W obecnej formie agenci mogą nie wczytać pliku automatycznie. Rename na `AGENTS.md` + `CLAUDE.md` z jedną linią `@AGENTS.md`.

### (brak) — 🟢 nit
Brak decyzji o wersji .NET. MAUI ma wsparcie powiązane z wersją .NET — proponuję zapisać .NET 10 LTS.
