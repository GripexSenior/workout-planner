# Instrukcje dla agentów AI — Continuous ADR Generation

Ten plik definiuje obowiązkowe zasady pracy dla agentów AI (i ludzi) wprowadzających zmiany w repozytorium. Celem jest utrzymanie dokumentacji decyzji architektonicznych (ADR) w stanie zgodnym z kodem przez cały cykl życia projektu.

## 1. Kontekst, który należy wczytać przed pracą

1. [README.md](README.md) — wizja, zakres MVP vs v2+, stack.
2. [ADR/overview.md](ADR/overview.md) — indeks obowiązujących decyzji.
3. Wszystkie ADR-y o statusie `Zaakceptowany` w [ADR/records/](ADR/records/) — są wiążące. Zmiana sprzeczna z zaakceptowanym ADR wymaga nowego ADR (patrz pkt 4).

## 2. Kiedy należy utworzyć nowy ADR

Nowy ADR jest wymagany, gdy zmiana:

- dodaje, usuwa lub wymienia framework, bibliotekę infrastrukturalną albo usługę zewnętrzną (np. nowy ORM, biblioteka GPS, SDK Health Connect, backend synchronizacji),
- zmienia model danych w sposób strukturalny (nowe encje/tabele, zmiana strategii przechowywania, nowa wersja schematu JSON z niekompatybilną zmianą),
- zmienia warstwy aplikacji, wzorzec architektoniczny, kontrakty interfejsów stanowiących punkty rozszerzeń,
- przesuwa funkcję między zakresem MVP a v2+,
- dodaje nową platformę docelową, nową dyscyplinę sportową wymagającą nowego typu szczegółów lub nowe źródło aktywności,
- wprowadza istotne wymaganie niefunkcjonalne (bezpieczeństwo, prywatność danych zdrowotnych, wydajność, rozmiar paczki).

ADR **nie** jest wymagany dla: poprawek błędów, refaktoryzacji bez zmiany kontraktów, zmian stylów UI, aktualizacji wersji pakietów w ramach tej samej wersji głównej, zmian w testach.

W razie wątpliwości: zaproponuj ADR użytkownikowi zamiast go pomijać.

## 3. Procedura tworzenia ADR

1. Ustal kolejny numer `NNN` — najwyższy numer w tabeli `Indeks ADR` w [ADR/overview.md](ADR/overview.md) + 1, zapisany trzycyfrowo (`006`, `007`, …).
2. Skopiuj [ADR/template.md](ADR/template.md) do `ADR/records/NNN_tytul-decyzji.md`.
3. Nazwa pliku — konwencja obowiązkowa:
   - wzorzec `NNN_tytul-decyzji.md`,
   - wyłącznie małe litery, bez polskich znaków diakrytycznych (`ą→a`, `ć→c`, `ę→e`, `ł→l`, `ń→n`, `ó→o`, `ś→s`, `ź→z`, `ż→z`),
   - słowa rozdzielone myślnikami, numer od tytułu oddzielony podkreślnikiem,
   - przykład: `006_integracja-z-google-health-connect.md`.
4. Uzupełnij wszystkie sekcje szablonu (bez usuwania i bez dodawania sekcji najwyższego poziomu):
   - `Status` — nowy ADR otrzymuje `Proponowany`, dopóki użytkownik go nie zatwierdzi; po zatwierdzeniu `Zaakceptowany`,
   - `Data` — data utworzenia w formacie `RRRR-MM-DD`,
   - `Autor` — autor decyzji (domyślnie właściciel projektu; agent nie wpisuje siebie jako autora decyzji),
   - `Kontekst` — problem, ograniczenia, rozważane alternatywy z powodem odrzucenia,
   - `Decyzja` — jednoznaczny opis tego, co wybrano,
   - `Konsekwencje` — lista wypunktowana: co staje się łatwiejsze, co trudniejsze, jakie ryzyka akceptujemy.
5. Dodaj wiersz do tabeli `Indeks ADR` w [ADR/overview.md](ADR/overview.md) z klikalnym linkiem względnym `records/NNN_tytul-decyzji.md`.
6. Zweryfikuj, że link w tabeli dokładnie odpowiada nazwie utworzonego pliku.
7. Jeśli decyzja zmienia stack lub zakres — zaktualizuj odpowiednią sekcję [README.md](README.md).

## 4. Zastępowanie i wycofywanie decyzji

- Zaakceptowanych ADR-ów **nie edytuje się merytorycznie**. Dopuszczalne są wyłącznie poprawki literówek i linków.
- Zmiana decyzji = nowy ADR. W starym ADR zmień status na `Zastąpiony przez [ADR-NNN](NNN_tytul-decyzji.md)`, a w nowym wskaż w `Kontekście`, który ADR zastępuje.
- Decyzja porzucona bez następcy otrzymuje status `Wycofany` z jednozdaniowym uzasadnieniem.
- Zaktualizuj kolumnę `Status` w tabeli `Indeks ADR`.

Dopuszczalne statusy: `Proponowany`, `Zaakceptowany`, `Odrzucony`, `Wycofany`, `Zastąpiony przez ADR-NNN`.

## 5. Zasady redakcyjne

- Język: polski, styl inżynierski, konkretny. Bez sloganów marketingowych.
- Jeden ADR = jedna decyzja. Złożone zmiany dziel na kilka ADR-ów.
- Uzasadnienia opieraj na faktach (ograniczenia platformy, koszty, doświadczenie zespołu), a nie na preferencjach bez argumentów.

## 6. Ograniczenia bieżącej fazy

Projekt jest w fazie projektowania architektury. Dopóki użytkownik wyraźnie nie zleci rozpoczęcia implementacji, repozytorium zawiera **wyłącznie dokumentację Markdown** — nie twórz plików `.cs`, `.csproj`, `.sln`, `.xaml` ani innych plików kodu.
