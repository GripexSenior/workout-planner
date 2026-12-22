# [ADR-014] Wymagania trybu aktywnego treningu

## Status

Zaakceptowany

## Data

2026-12-22

## Autor

Dymitr Pryputniewicz / GripexSenior

## Kontekst

Tryb aktywnego treningu (podgląd planu, odhaczanie serii, stoper przerw — [ADR-001](001_zakres-mvp-i-odroczenie-funkcji.md)) jest technicznie najtrudniejszą częścią MVP, a dotychczas nie miał wymagań niefunkcjonalnych (`REVIEW.md`, uwaga do ADR-005 L43). Ograniczenia Androida:

- przy wygaszonym ekranie i w trybie Doze system wstrzymuje lub opóźnia timery aplikacji — stoper oparty na „tickach” traci czas,
- aplikacja w tle może zostać w każdej chwili zakończona przez system (brak pamięci, ograniczenia baterii) — stan trzymany tylko w pamięci przepada,
- sygnał końca przerwy musi dotrzeć do użytkownika przy zablokowanym ekranie (telefon leży obok, użytkownik odpoczywa),
- od Androida 13 wyświetlanie powiadomień wymaga zgody użytkownika (`POST_NOTIFICATIONS`), a od Androida 12 dokładne alarmy (`AlarmManager`) wymagają osobnego uprawnienia, które od Androida 14 nie jest domyślnie przyznawane.

**Rozważane alternatywy:**

- **Stoper liczony przez timer w pamięci** — odrzucone: traci czas przy wygaszonym ekranie i po ubiciu procesu.
- **Usługa pierwszoplanowa (foreground service) przez cały trening** — odrzucone dla MVP: stała ikona powiadomienia, dodatkowe uprawnienia i typy usług wymagane przez nowsze wersje Androida; nieproporcjonalne do potrzeby jednego sygnału końca przerwy. Do ponownego rozważenia przy śledzeniu GPS (v2+).
- **Stoper bez powiadomień** — odrzucone: użytkownik nie dowie się o końcu przerwy przy zablokowanym ekranie.
- **Zapis wyników dopiero po zakończeniu treningu** — odrzucone: ubicie procesu w trakcie oznacza utratę całego treningu.

## Decyzja

1. **Czas liczony od zapisanych znaczników, nie od ticków:**
   - start treningu i koniec bieżącej przerwy zapisywane jako chwile UTC ([ADR-008](008_konwencje-danych-i-identyfikatorow.md)),
   - wyświetlany czas = różnica między bieżącą chwilą (`TimeProvider`) a znacznikiem; timer UI służy wyłącznie do odświeżania widoku i jest zatrzymywany, gdy ekran nie jest widoczny.
2. **Natychmiastowy zapis:** każde odhaczenie serii, wpisanie wartości faktycznej i zmiana statusu sesji (`Planned` → `InProgress` → `Completed`) jest od razu zapisywane do bazy (krótko żyjący kontekst, [ADR-013](013_architektura-mvvm-z-serwisami-aplikacyjnymi.md)).
3. **Stan przejściowy treningu** (identyfikator aktywnej sesji, chwila startu, chwila końca przerwy) zapisywany w preferencjach aplikacji (magazyn klucz–wartość), nie w schemacie bazy. Przy starcie aplikacji: jeśli istnieje zapisany stan, a sesja ma status `InProgress`, użytkownik dostaje propozycję wznowienia treningu.
4. **Zakończenie treningu:** `DurationSeconds` = czas od startu do zakończenia, z możliwością ręcznej korekty przed zapisem (MVP nie obsługuje pauzowania całej sesji); `StartTime` = lokalna godzina startu.
5. **Sygnał końca przerwy:**
   - przy rozpoczęciu przerwy planowane jest lokalne powiadomienie na chwilę jej końca; pominięcie lub skrócenie przerwy anuluje/przestawia powiadomienie,
   - na Androidzie: dokładny alarm, jeśli użytkownik przyznał uprawnienie; w przeciwnym razie alarm niedokładny z akceptowanym opóźnieniem i komunikatem w ustawieniach o możliwości włączenia dokładnych alarmów,
   - zgoda na powiadomienia pytana przy pierwszym uruchomieniu trybu treningu, nie przy starcie aplikacji,
   - na Windowsie (platforma do planowania): sygnał wyłącznie w aplikacji,
   - implementacja za interfejsem w `WorkoutPlanner.Core`, kod platformowy w `WorkoutPlanner.App` ([ADR-010](010_struktura-solucji-i-migracje-ef-core.md)); ewentualne użycie zewnętrznej biblioteki powiadomień wymaga osobnego ADR.
6. **Import bazy ([ADR-011](011_kopie-zapasowe-eksport-i-import-bazy.md)) jest zablokowany**, gdy istnieje aktywny trening.

## Konsekwencje

- **Łatwiejsze:** poprawny czas niezależnie od wygaszenia ekranu, Doze i ubicia procesu.
- **Łatwiejsze:** brak utraty postępu treningu — w najgorszym razie traci się ostatnią niezatwierdzoną akcję.
- **Łatwiejsze:** schemat bazy bez dodatkowych kolumn na stan przejściowy.
- **Trudniejsze:** obsługa uprawnień powiadomień i dokładnych alarmów, różniąca się między wersjami Androida — wymaga testów na kilku wersjach systemu.
- **Trudniejsze:** częste zapisy do bazy przy każdej akcji (niewielki koszt przy SQLite w trybie WAL).
- **Trudniejsze:** logika wznawiania treningu i spójności stanu preferencji z bazą (np. sesja usunięta, a stan pozostał).
- **Ryzyko (akceptowane):** bez uprawnienia do dokładnych alarmów sygnał końca przerwy może przyjść z opóźnieniem. Mitygacja: komunikat dla użytkownika i wyświetlanie czasu w aplikacji liczonego od znacznika.
