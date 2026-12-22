# [ADR-011] Kopie zapasowe: eksport i import bazy

## Status

Zaakceptowany

## Data

2026-12-22

## Autor

Dymitr Pryputniewicz / GripexSenior

## Kontekst

**Ten ADR rozszerza zakres MVP z [ADR-001](001_zakres-mvp-i-odroczenie-funkcji.md)** o ręczny eksport i import bazy danych oraz automatyczną kopię przed migracją. ADR-001 wskazał lokalny eksport/import jako mitygację „do rozważenia w osobnym ADR” — niniejsza decyzja ją realizuje i przenosi do MVP. Treść ADR-001 pozostaje bez zmian.

Przegląd architektury (`REVIEW.md`) wskazał dwa problemy:

1. **Windows bez wymiany danych (uwaga blokująca do README L9):** README przewiduje Windows jako platformę do wygodnego planowania, ale ADR-001 wyklucza synchronizację — plan utworzony na PC nigdy nie trafi na telefon, na którym odbywa się trening.
2. **Brak ochrony przed utratą danych:** bez serwera reset telefonu, zmiana urządzenia lub nieudana migracja schematu ([ADR-010](010_struktura-solucji-i-migracje-ef-core.md)) oznacza nieodwracalną utratę całej historii.

Ograniczenia techniczne:

- EF Core tworzy bazę SQLite w trybie **WAL** (Write-Ahead Logging). Zatwierdzone transakcje mogą znajdować się jeszcze w pliku `-wal`, a nie w głównym pliku `.db` — zwykłe skopiowanie samego pliku `.db` może dać kopię niekompletną lub niespójną.
- `Microsoft.Data.Sqlite` domyślnie utrzymuje **pulę połączeń**. Połączenia z puli trzymają otwarte uchwyty do pliku bazy nawet po zwolnieniu `DbContext` — na Windowsie blokuje to podmianę pliku, a na Androidzie może prowadzić do zapisu do usuniętego pliku.

**Rozważane alternatywy:**

- **Usunięcie Windows z MVP** — odrzucone: wygodne planowanie na komputerze jest częścią wartości produktu, a eksport i tak jest potrzebny jako ochrona danych.
- **Eksport/import w formacie JSON** — odrzucone dla MVP: wymaga własnego formatu, serializacji wszystkich encji i jego wersjonowania; kopia pliku SQLite jest pełna z definicji i wykorzystuje istniejące migracje.
- **Synchronizacja w chmurze** — odroczona do v2+ zgodnie z ADR-001.
- **Kopiowanie pliku `.db` bez obsługi WAL** — odrzucone: ryzyko niespójnej kopii.

## Decyzja

### 1. Eksport (kopia zapasowa)

1. Spójna kopia bazy jest tworzona poleceniem **`VACUUM INTO '<ścieżka>'`** do pliku tymczasowego w `FileSystem.CacheDirectory`. Polecenie tworzy spójną migawkę bazy z uwzględnieniem zawartości pliku WAL i może być wykonane przy otwartych połączeniach.
2. Rozwiązanie zapasowe (gdyby `VACUUM INTO` było niedostępne): `PRAGMA wal_checkpoint(TRUNCATE)` przy braku trwających zapisów, a następnie kopia pliku `.db`.
3. Plik (nazwa `workout-planner-RRRRMMDD-GGmm.db`) jest przekazywany systemowemu arkuszowi udostępniania (`Share`/share sheet) — użytkownik zapisuje go na dysku, w chmurze lub przesyła na drugie urządzenie. Plik tymczasowy jest usuwany po zakończeniu.

### 2. Import (przywrócenie / przeniesienie danych)

Import **zastępuje całą bazę** (bez scalania). Procedura:

1. Wybór pliku (`FilePicker`) i skopiowanie go do pliku tymczasowego w katalogu danych aplikacji (ten sam wolumin co baza).
2. Walidacja pliku tymczasowego, otwartego w trybie tylko do odczytu:
   - nagłówek pliku SQLite i `PRAGMA integrity_check` zwracające `ok`,
   - tabela `__EFMigrationsHistory`: jeśli zawiera migrację nieznaną aplikacji (baza z nowszej wersji), import jest **odrzucany**; jeśli zawiera podzbiór znanych migracji, import jest akceptowany, a brakujące migracje zostaną zastosowane po podmianie.
3. Kopia bieżącej bazy przez `VACUUM INTO` do `app.db.before-import.bak`.
4. Import jest niedostępny podczas aktywnego treningu ([ADR-014](014_wymagania-trybu-aktywnego-treningu.md)); przed podmianą zatrzymywane są operacje na danych, a wszystkie instancje `DbContext` są zwolnione (krótko żyjące konteksty, [ADR-013](013_architektura-mvvm-z-serwisami-aplikacyjnymi.md)).
5. **Zamknięcie i wyczyszczenie puli połączeń: `SqliteConnection.ClearAllPools()`** — obowiązkowe przed jakąkolwiek operacją na pliku bazy.
6. Usunięcie `app.db`, `app.db-wal`, `app.db-shm` i przeniesienie pliku tymczasowego na miejsce `app.db`.
7. Zastosowanie brakujących migracji (zgodnie z sekcją 3 „Kopia przed migracją”), wyczyszczenie stanu aplikacji (nawigacja do ekranu głównego, usunięcie zapisanego stanu aktywnego treningu).
8. W razie błędu w krokach 5–7: `ClearAllPools()` i przywrócenie bazy z `app.db.before-import.bak`, komunikat dla użytkownika.

### 3. Kopia przed migracją

1. Przy starcie, jeśli `GetPendingMigrations()` zwraca niepuste wyniki, przed `Database.Migrate()` wykonywana jest kopia `VACUUM INTO` do `app.db.bak` (nadpisywana — przechowywana jest jedna, ostatnia kopia).
2. Nieudana migracja: `ClearAllPools()`, przywrócenie `app.db` z `app.db.bak`, komunikat o błędzie z możliwością eksportu kopii; aplikacja nie kontynuuje pracy na częściowo zmigrowanej bazie.

### 4. Wymiana danych Android ↔ Windows

Przeniesienie planu między urządzeniami = eksport na jednym i import na drugim. Ponieważ import zastępuje całą bazę, UI przed importem wyświetla ostrzeżenie z datą ostatniej sesji w importowanym pliku i w bieżącej bazie.

## Konsekwencje

- **Łatwiejsze:** realny scenariusz „planuję na PC, trenuję z telefonem” w MVP, bez backendu.
- **Łatwiejsze:** ochrona przed utratą danych przy zmianie urządzenia, resecie i nieudanej migracji.
- **Łatwiejsze:** kopia jest pełna z definicji (cała baza) — brak własnego formatu eksportu do utrzymywania.
- **Trudniejsze:** wymiana danych jest ręczna i jednokierunkowa — zmiany wprowadzone równolegle na obu urządzeniach nie są scalane; nowszy import nadpisuje wszystko.
- **Trudniejsze:** procedura importu wymaga starannej koordynacji (zwolnienie kontekstów, czyszczenie puli, podmiana plików WAL/SHM) i testów na obu platformach.
- **Trudniejsze:** plik `.db` nie jest czytelny dla użytkownika (w przeciwieństwie do JSON).
- **Ryzyko (akceptowane):** użytkownik może nadpisać nowsze dane starszym plikiem. Mitygacja: ostrzeżenie z datami ostatnich sesji i automatyczna kopia `before-import.bak`.
- **Ryzyko (akceptowane):** importowany plik pochodzi spoza aplikacji. Mitygacja: walidacja integralności i historii migracji na kopii otwartej tylko do odczytu, przed podmianą bazy.
