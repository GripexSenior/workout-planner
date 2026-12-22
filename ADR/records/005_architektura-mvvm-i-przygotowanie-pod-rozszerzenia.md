# [ADR-005] Architektura MVVM i przygotowanie pod rozszerzenia

## Status

Zastąpiony przez [ADR-013](013_architektura-mvvm-z-serwisami-aplikacyjnymi.md)

## Data

2026-12-17

## Autor

Dymitr Pryputniewicz / GripexSenior

## Kontekst

Aplikacja jest budowana w .NET MAUI ([ADR-002](002_wybor-frameworka-dotnet-maui.md)) z lokalną bazą SQLite/EF Core ([ADR-003](003_lokalna-baza-sqlite-z-ef-core.md)). Zakres v2+ ([ADR-001](001_zakres-mvp-i-odroczenie-funkcji.md)) przewiduje nowe źródła danych o aktywnościach: import z zegarka (Google Health Connect), rejestrację biegu przez GPS oraz synchronizację z serwerem.

W MVP jedynym źródłem danych jest ręczny wpis użytkownika. Jeśli logika zapisu treningu zostanie zaszyta w widokach lub bezpośrednio w kodzie EF Core, każda integracja w v2 będzie wymagała przepisywania ekranów i logiki MVP.

Wymagania:

- oddzielenie logiki biznesowej (planowanie, prowadzenie treningu, zapis wyników) od widoków XAML,
- możliwość testowania logiki jednostkowo, bez uruchamiania UI i bez prawdziwej bazy,
- stabilne punkty rozszerzeń dla przyszłych źródeł aktywności i mechanizmów przechowywania.

**Rozważane alternatywy:**

- **Logika w code-behind widoków** — najmniej kodu na start; odrzucone: brak testowalności i silne sprzężenie UI z danymi.
- **MVU (np. Comet / podejście funkcyjne)** — odrzucone: mniej dojrzałe wsparcie w MAUI i mniejsza znajomość wzorca przez autora.
- **Pełna Clean Architecture z CQRS/mediatorem już w MVP** — odrzucone jako nadmiarowe dla rozmiaru MVP; MVVM z interfejsami daje wystarczające rozdzielenie, a dalszy podział warstw można wprowadzić później.

## Decyzja

1. **Wzorzec MVVM**:
   - **View** (XAML) — wyłącznie prezentacja i data binding, bez logiki biznesowej,
   - **ViewModel** — stan ekranu, komendy, walidacja wejścia, wywołania serwisów,
   - **Model / domena** — encje i reguły (plan, sesja treningowa, szczegóły dyscyplin wg [ADR-004](004_hybrydowy-model-danych-treningowych.md)).

2. **Rozdzielenie przez interfejsy** — ViewModele zależą wyłącznie od abstrakcji:
   - dostęp do danych: interfejsy repozytoriów/serwisów (np. dla planów i sesji treningowych); implementacja na EF Core/SQLite,
   - **abstrakcja rejestracji/importu treningu** — wspólny kontrakt źródła aktywności; w MVP jedyna implementacja to ręczny wpis, w v2 kolejne implementacje (Health Connect, GPS) bez zmian w logice MVP,
   - usługi systemowe (czas/stoper, nawigacja, powiadomienia) za interfejsami, aby umożliwić testy i implementacje platformowe.

3. **Dependency Injection** wbudowane w .NET MAUI (`MauiProgram` / `IServiceCollection`) — rejestracja widoków, ViewModeli i serwisów w jednym miejscu; podmiana implementacji = zmiana rejestracji.

4. **Kod platformowy** (Android/Windows) wyłącznie w implementacjach interfejsów, nigdy w ViewModelach.

## Konsekwencje

- **Łatwiejsze:** testy jednostkowe ViewModeli i logiki biznesowej z atrapami (mock/fake) serwisów i repozytoriów.
- **Łatwiejsze:** dodanie w v2 integracji z zegarkiem (Google Health Connect), modułu GPS lub synchronizacji z serwerem jako nowych implementacji istniejących interfejsów, bez przepisywania logiki MVP.
- **Łatwiejsze:** wymiana warstwy przechowywania (np. dodanie zdalnego repozytorium przy synchronizacji) bez zmian w ViewModelach.
- **Łatwiejsze:** osobne widoki dla Androida i Windowsa mogą współdzielić te same ViewModele.
- **Trudniejsze:** więcej kodu początkowego (boilerplate) i plików w MVP — interfejsy, rejestracje DI, klasy ViewModeli.
- **Trudniejsze:** wymagana dyscyplina — łatwo „na skróty” wstrzyknąć `DbContext` do ViewModelu lub dodać logikę w code-behind.
- **Ryzyko (akceptowane):** przedwczesna abstrakcja — kontrakt źródła aktywności zaprojektowany bez realnej integracji może wymagać korekty w v2. Mitygacja: kontrakt minimalny w MVP, rozszerzany przy pierwszej rzeczywistej integracji (z nowym ADR).
