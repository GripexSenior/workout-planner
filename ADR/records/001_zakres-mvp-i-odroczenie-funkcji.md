# [ADR-001] Zakres MVP i odroczenie funkcji

## Status

Zaakceptowany

## Data

2026-12-17

## Autor

Dymitr Pryputniewicz / GripexSenior

## Kontekst

Aplikacja ma wspierać trening hybrydowy (w MVP: bieganie + kalistenika) na trzech etapach: przed treningiem (planowanie), w trakcie (prowadzenie treningu) i po nim (zapis wyników). Projekt rozwija jedna osoba, więc zakres pierwszej wersji musi być na tyle wąski, aby dało się go zrealizować i realnie używać, a jednocześnie nie może blokować późniejszej rozbudowy.

Część pożądanych funkcji niesie wysoki koszt implementacyjny lub infrastrukturalny:

- integracja z zegarkiem (np. Google Health Connect) — uprawnienia, mapowanie formatów danych, deduplikacja,
- śledzenie GPS w trakcie biegu — usługi pierwszoplanowe (foreground service) na Androidzie, zużycie baterii, obsługa utraty sygnału,
- synchronizacja w chmurze — konta użytkowników, backend, rozwiązywanie konfliktów, koszty utrzymania, ochrona danych,
- streak i cele treningowe — wymagają stabilnego, zweryfikowanego w praktyce modelu historii aktywności.

**Rozważane alternatywy:**

- **Szeroki MVP z integracją zegarka i GPS** — odrzucone: wielokrotnie wydłuża czas do pierwszej używalnej wersji, a główną wartość (plan + prowadzenie treningu) można dostarczyć bez tych funkcji.
- **MVP z kontami i synchronizacją w chmurze** — odrzucone: wymaga backendu, uwierzytelniania i obsługi konfliktów, czyli infrastruktury nieproporcjonalnej do potrzeb pojedynczego użytkownika na etapie MVP.
- **Minimalny MVP — tylko dziennik wyników** — odrzucone: nie rozwiązuje problemu planowania i prowadzenia treningu, który jest rdzeniem produktu.

## Decyzja

MVP obejmuje wyłącznie zakres **Core**:

1. **Planer treningowy** — dni treningowe, ćwiczenia, serie (kalistenika) oraz jednostki biegowe.
2. **Tryb aktywnego treningu** — podgląd planu, odhaczanie serii, prosty stoper przerw, ręczny zapis wyników po biegu/treningu.
3. **Prosty kalendarz aktywności** — widok zaplanowanych i wykonanych treningów.

Aplikacja działa **lokalnie (offline-first)**: bez kont użytkowników i bez serwera. Wszystkie dane są przechowywane na urządzeniu.

Świadomie **odroczone do v2+**:

- zbieranie danych z zegarka (np. Google Health Connect),
- śledzenie trasy po GPS w trakcie biegu,
- „streak” treningowy,
- cele treningowe,
- synchronizacja w chmurze.

Odroczenie nie oznacza ignorowania tych funkcji w projekcie — model danych ([ADR-004](004_hybrydowy-model-danych-treningowych.md)) i architektura ([ADR-005](005_architektura-mvvm-i-przygotowanie-pod-rozszerzenia.md)) mają przewidziane dla nich punkty rozszerzeń.

## Konsekwencje

- **Łatwiejsze:** szybkie dostarczenie używalnej wersji i weryfikacja koncepcji na realnych treningach.
- **Łatwiejsze:** brak backendu oznacza zerowe koszty infrastruktury, brak uwierzytelniania i brak przetwarzania danych osobowych na serwerze.
- **Łatwiejsze:** aplikacja działa bez dostępu do sieci (np. w parku, na stadionie, w terenie).
- **Trudniejsze:** użytkownik ręcznie wprowadza wyniki biegu (dystans, czas), co zwiększa ryzyko błędów i rezygnacji z zapisu.
- **Trudniejsze:** brak synchronizacji — dane z Androida i Windowsa nie są współdzielone; utrata urządzenia oznacza utratę danych.
- **Ryzyko (akceptowane):** utrata danych przy utracie urządzenia. Mitygacja do rozważenia w osobnym ADR: lokalny eksport/import pliku bazy lub JSON.
- **Ryzyko (akceptowane):** dodanie synchronizacji w v2 może wymagać uzupełnienia encji o pola techniczne (np. globalne identyfikatory, znaczniki czasu modyfikacji). Mitygacja: identyfikatory encji projektowane od początku jako globalnie unikalne (GUID).
