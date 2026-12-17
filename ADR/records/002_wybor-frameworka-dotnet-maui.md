# [ADR-002] Wybór frameworka .NET MAUI

## Status

Zaakceptowany

## Data

2026-12-17

## Autor

Dymitr Pryputniewicz / GripexSenior

## Kontekst

Aplikacja jest projektowana w podejściu mobile-first z głównym celem na platformę **Android** — telefon jest używany w trakcie treningu (podgląd planu, odhaczanie serii, stoper). Dodatkową wartością jest możliwość uruchomienia aplikacji natywnie na **Windowsie**, aby wygodnie planować treningi na komputerze (większy ekran, klawiatura).

Czynniki decyzyjne:

- autor ma doświadczenie w C# i ekosystemie .NET — minimalizacja kosztu nauki,
- w v2 planowane są natywne integracje mobilne: GPS, usługi działające w tle, Google Health Connect ([ADR-001](001_zakres-mvp-i-odroczenie-funkcji.md)),
- spójność z warstwą danych opartą o EF Core ([ADR-003](003_lokalna-baza-sqlite-z-ef-core.md)),
- jedna baza kodu dla Androida i Windowsa, z otwartą drogą do iOS.

**Rozważane alternatywy:**

- **Avalonia UI** — dojrzały framework XAML z dobrym wsparciem desktopu; odrzucony z uwagi na mniejszy ekosystem pod natywne integracje mobilne potrzebne w v2 (m.in. GPS, usługi w tle, dostęp do API platformy).
- **.NET for Android** (natywny Android w C#) — pełny dostęp do API Androida; odrzucony przez brak wsparcia dla desktopu/iOS oraz starszy model UI (widoki Androida bez współdzielonej warstwy XAML/MVVM).
- **Kotlin (natywny Android) / Flutter (Dart)** — najszerszy ekosystem mobilny; odrzucone przez koszt nauki nowego języka i narzędzi wobec doświadczenia autora w C#.

## Decyzja

Aplikacja zostanie zbudowana w **.NET MAUI (C#)**:

- platforma główna: **Android** (projektowanie UI i testy priorytetowo pod telefon),
- platforma dodatkowa: **Windows** (natywne uruchamianie, głównie do planowania),
- iOS/macOS: technicznie możliwe w przyszłości, poza zakresem MVP,
- kod specyficzny dla platformy (np. przyszłe GPS, Health Connect) izolowany za interfejsami zgodnie z [ADR-005](005_architektura-mvvm-i-przygotowanie-pod-rozszerzenia.md).

## Konsekwencje

- **Łatwiejsze:** wykorzystanie istniejącej wiedzy o C#, .NET, LINQ, EF Core i DI — szybszy start implementacji.
- **Łatwiejsze:** jedna baza kodu i jedna warstwa logiki/MVVM dla Androida i Windowsa.
- **Łatwiejsze:** bezpośredni dostęp do natywnych API Androida z C# (bindings), co ułatwia integracje GPS i Health Connect w v2.
- **Trudniejsze:** UI musi działać sensownie zarówno na małym ekranie dotykowym, jak i na desktopie — konieczne adaptacyjne layouty lub osobne widoki dla Windowsa.
- **Trudniejsze:** .NET MAUI ma historię błędów specyficznych dla platform i wolniejszego cyklu poprawek niż natywne SDK; część problemów trzeba obchodzić kodem platformowym.
- **Ryzyko (akceptowane):** większy rozmiar APK i dłuższy cold start niż w aplikacji natywnej w Kotlinie. Mitygacja: kompilacja AOT/trimming w buildach Release, pomiar czasu startu od pierwszych wersji.
- **Ryzyko (akceptowane):** zależność od tempa rozwoju MAUI przez Microsoft. Mitygacja: trzymanie logiki biznesowej poza warstwą UI (MVVM), co ogranicza koszt ewentualnej migracji frameworka UI.
