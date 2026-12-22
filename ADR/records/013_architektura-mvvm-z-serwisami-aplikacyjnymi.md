# [ADR-013] Architektura MVVM z serwisami aplikacyjnymi

## Status

Zaakceptowany

## Data

2026-12-22

## Autor

Dymitr Pryputniewicz / GripexSenior

## Kontekst

ADR zastępuje [ADR-005](005_architektura-mvvm-i-przygotowanie-pod-rozszerzenia.md) (MVVM + interfejsy repozytoriów/serwisów + abstrakcja źródła aktywności). Kierunek MVVM z DI pozostaje aktualny; przegląd architektury (`REVIEW.md`) zakwestionował dwa elementy dostępu do danych i rozszerzeń:

1. **Repozytoria nad EF Core (ADR-005 L41):** `DbContext` już realizuje wzorce repozytorium i unit of work. Generyczne repozytoria nad nim tylko przepisują wywołania, ukrywają możliwości EF Core (projekcje, `Include`, zapytania złożone) i dodają kod bez wartości.
2. **Abstrakcja źródła aktywności (ADR-005 L42):** interfejs z jedną implementacją (ręczny wpis), projektowany pod integracje, których kontraktu jeszcze nie znamy (Health Connect, GPS). ADR-005 sam nazywa to ryzykiem przedwczesnej abstrakcji.

Testowalność, główny argument za repozytoriami, można zachować inaczej: fake'i serwisów w testach ViewModeli i SQLite in-memory w testach serwisów ([ADR-010](010_struktura-solucji-i-migracje-ef-core.md)).

**Rozważane alternatywy:**

- **Pozostawienie ADR-005 bez zmian** — odrzucone z powodów wyżej.
- **Bezpośrednie użycie `DbContext` w ViewModelach** — odrzucone: miesza logikę biznesową z prezentacją, utrudnia testy ViewModeli i zarządzanie czasem życia kontekstu.
- **CQRS z mediatorem** — odrzucone jako nadmiarowe dla rozmiaru MVP (jak w ADR-005).

## Decyzja

1. **Wzorzec MVVM:**
   - **View** (XAML) — prezentacja i data binding, bez logiki biznesowej,
   - **ViewModel** — stan ekranu, komendy, walidacja wejścia, wywołania serwisów aplikacyjnych,
   - **Model** — encje i reguły domenowe ([ADR-006](006_relacyjny-model-danych-tph.md), [ADR-007](007_katalog-cwiczen.md)).
2. **Serwisy aplikacyjne zamiast repozytoriów:** ViewModele zależą od interfejsów serwisów zorientowanych na przypadki użycia (np. `IWorkoutService`, `IExerciseService`, `IPlanService`, `IBackupService`). Implementacje w `WorkoutPlanner.Core` korzystają z **`IDbContextFactory<WorkoutDbContext>`** — jeden krótko żyjący kontekst na operację. Brak generycznych repozytoriów.
3. **Brak abstrakcji źródła aktywności w MVP.** Ręczny wpis jest realizowany bezpośrednio przez serwisy. Kontrakt wspólny dla źródeł aktywności zostanie wydzielony przy pierwszej realnej integracji (np. Google Health Connect), w osobnym ADR, gdy jego kształt będzie znany.
4. **Usługi systemowe za interfejsami:** czas (`TimeProvider` z .NET zamiast własnego interfejsu zegara), powiadomienia lokalne, nawigacja, udostępnianie/wybór plików, preferencje. Interfejsy w `WorkoutPlanner.Core`, implementacje platformowe w `WorkoutPlanner.App`.
5. **Dependency Injection** wbudowane w .NET MAUI (`MauiProgram`, `IServiceCollection`): rejestracja widoków, ViewModeli, serwisów i `AddDbContextFactory`.
6. **Testy:** ViewModele — z fake'ami interfejsów serwisów; serwisy — na SQLite in-memory (otwarte połączenie `DataSource=:memory:`), z rzeczywistymi migracjami/mapowaniem.

## Konsekwencje

- **Łatwiejsze:** mniej kodu w MVP — brak warstwy repozytoriów i nieużywanej abstrakcji źródeł aktywności.
- **Łatwiejsze:** pełny dostęp do możliwości EF Core w serwisach (projekcje dla kalendarza, `Include` dla sesji kalistenicznych).
- **Łatwiejsze:** krótko żyjące konteksty upraszczają współbieżność i są warunkiem bezpiecznego importu bazy ([ADR-011](011_kopie-zapasowe-eksport-i-import-bazy.md)).
- **Łatwiejsze:** testy serwisów weryfikują rzeczywiste mapowanie i zapytania SQL, a nie mocki.
- **Trudniejsze:** serwisy są związane z EF Core — wymiana technologii przechowywania wymagałaby przepisania implementacji serwisów (interfejsy dla ViewModeli pozostają).
- **Trudniejsze:** pierwsza integracja zewnętrzna (Health Connect, GPS) będzie wymagała refaktoryzacji serwisów zapisu i nowego ADR.
- **Ryzyko (akceptowane):** serwisy mogą rozrastać się w „boskie klasy”. Mitygacja: serwisy dzielone według przypadków użycia, nie według encji.
