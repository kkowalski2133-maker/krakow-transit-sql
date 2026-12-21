# Jak dobrze skomunikowany jest Kraków?

Analiza rozkładów jazdy krakowskiej komunikacji miejskiej w PostgreSQL.

*Projekt w trakcie realizacji.*

## O projekcie

Zarząd Transportu Publicznego w Krakowie udostępnia rozkłady jazdy wszystkich linii
w otwartym formacie GTFS. Postanowiłem sprawdzić na tych danych, gdzie oferta komunikacji
jest dobra, a gdzie są luki: które przystanki są dobrze obsłużone, jak bardzo spada
liczba kursów w weekendy i w nocy, i czy linie jeżdżą tak regularnie, jak sugeruje rozkład.

Cała analiza jest zrobiona w SQL – od załadowania surowych plików, przez czyszczenie
i model danych, po zapytania odpowiadające na konkretne pytania.

## Dane

- Źródło: ZTP Kraków, rozkłady GTFS – osobno autobusy (`GTFS_KRK_A.zip`) i tramwaje (`GTFS_KRK_T.zip`)
- Licencja: CC BY 4.0
- Najważniejsze tabele: przystanki, linie, kursy, godziny odjazdów (`stop_times`, kilka milionów wierszy) i kalendarz kursowania

## Pytania

Podstawy:
1. Ile jest linii, przystanków i kursów dziennie? Jak to wygląda w podziale na tramwaje i autobusy?
2. Które linie są najdłuższe – pod względem liczby przystanków i czasu przejazdu?
3. Które linie mają najwięcej kursów w ciągu dnia?

Częstotliwość i dostępność:

4. Jak często odjeżdża cokolwiek z danego przystanku w porannym szczycie? Które przystanki są obsłużone najlepiej, a które najgorzej?
5. Jak zmienia się liczba odjazdów w ciągu doby, godzina po godzinie?
6. O ile spada oferta w soboty i niedziele w porównaniu z dniem roboczym i których linii dotyczy to najbardziej?
7. Które przystanki nie mają żadnego odjazdu między 23:00 a 5:00?
8. Gdzie najwcześniej kończy się i najpóźniej zaczyna kursowanie?

Sieć połączeń:

9. Które przystanki są największymi węzłami przesiadkowymi?
10. Na których odcinkach pokrywa się najwięcej linii?

Regularność:

11. Czy linia, która według rozkładu jeździ co 10 minut, faktycznie jeździ równo, czy np. co 4 i co 16 minut?

## Struktura repozytorium

```
krakow-transit-sql/
├── README.md
├── docs/            -- diagram bazy, notatki o jakości danych
├── sql/
│   ├── 01_raw/      -- tworzenie tabel i ładowanie plików
│   ├── 02_clean/    -- czyszczenie, łączenie danych autobusowych i tramwajowych
│   ├── 03_model/    -- model danych
│   ├── 04_analysis/ -- odpowiedzi na pytania, jeden plik na pytanie
│   ├── 05_reporting/-- widoki raportowe
│   └── 06_tests/    -- testy jakości danych
└── data/            -- surowe pliki GTFS (nie trafiają do repozytorium)
```

## Narzędzia

PostgreSQL, DBeaver, Git

## Wnioski

Uzupełnię po zakończeniu analizy.

## Decyzje projektowe

Uzupełnię w trakcie – tutaj opiszę m.in. jak obsłużyłem godziny po północy zapisane w GTFS
jako np. `25:15:00` i jak połączyłem dwa osobne zestawy danych.

## Co dalej

- zbieranie danych w czasie rzeczywistym (pozycje pojazdów, opóźnienia) i porównanie rozkładu z rzeczywistością
- dashboard z mapą przystanków
- przypisanie przystanków do dzielnic (PostGIS) i porównanie dzielnic
