---
name: wt-check
description: Generuje listę kontrolną zgodności projektu z Warunkami Technicznymi (Rozporządzenie Ministra Infrastruktury w sprawie warunków technicznych, jakim powinny odpowiadać budynki i ich usytuowanie). Używaj gdy użytkownik chce sprawdzić zgodność z WT, zweryfikować projekt pod kątem przepisów technicznych, lub potrzebuje listy wymagań WT dla konkretnego typu budynku. Triggery — "wt check", "warunki techniczne", "sprawdź WT", "zgodność z WT", "/wt-check".
---

# Skill: /wt-check

## Cel

Wygenerować listę kontrolną WT dla konkretnego typu projektu. Lista ma pomóc projektantowi szybko przejść przez najważniejsze paragrafy, które go dotyczą, i sprawdzić zgodność projektu.

**UWAGA:** Treść WT zmienia się — każde cytowanie musi być zweryfikowane w aktualnej wersji na isap.sejm.gov.pl. Skill generuje listę zagadnień do sprawdzenia, nie cytuje przepisów co do słowa.

## Co użytkownik musi podać

- Typ budynku (mieszkalny jednorodzinny / mieszkalny wielorodzinny / usługowy / biurowy / przemysłowy)
- Liczba kondygnacji
- Wysokość budynku
- Lokalizacja (strefa klimatyczna I-V dla parametrów energetycznych)

Jeśli brak — dopytaj.

## Struktura listy kontrolnej

Wygeneruj tabelę markdown z kolumnami: **Zagadnienie | Paragraf WT | Co sprawdzić | Status (☐ / ✓ / ✗ / N/A)**.

### Działy do uwzględnienia

**Dział II — Zabudowa i zagospodarowanie działki budowlanej**
- Usytuowanie budynku względem granic (odległości minimalne)
- Odległość między budynkami
- Dojścia i dojazdy
- Miejsca postojowe (liczba, wymiary)
- Ogrodzenia

**Dział III — Budynki i pomieszczenia**
- Wysokość pomieszczeń mieszkalnych (min 2,5 m)
- Oświetlenie światłem dziennym (stosunek powierzchni okien do powierzchni podłogi)
- Pomieszczenia higieniczno-sanitarne (wymiary minimalne)
- Schody (szerokość, wysokość i głębokość stopnic, nachylenie, poręcze)
- Balustrady (wysokość 1,1 m minimum)
- Pochylnie dla osób niepełnosprawnych

**Dział IV — Wyposażenie techniczne budynków**
- Instalacja wodociągowa
- Instalacja kanalizacyjna
- Wentylacja (naturalna / mechaniczna / rekuperacja)
- Ogrzewanie
- Instalacja elektryczna
- Instalacja gazowa (jeśli dotyczy)

**Dział V — Bezpieczeństwo pożarowe**
- Kategoria zagrożenia ludzi (ZL I-V) lub produkcyjno-magazynowa (PM)
- Klasa odporności pożarowej budynku
- Strefy pożarowe (powierzchnia maksymalna)
- Drogi ewakuacyjne (szerokość, długość dojścia do wyjścia)
- Oddzielenia przeciwpożarowe
- Oznakowanie ewakuacyjne

**Dział VI — Bezpieczeństwo użytkowania**
- Poręcze, balustrady, pochylnie
- Oznakowanie przeszkleń
- Oświetlenie ewakuacyjne i awaryjne

**Dział VII — Higiena i zdrowie**
- Izolacyjność akustyczna przegród
- Izolacyjność od dźwięków powietrznych i uderzeniowych

**Dział VIII — Oszczędność energii i izolacyjność cieplna**
- Współczynniki Uₘₐₓ dla przegród (ściany, dachy, stropy, okna)
- EP (wskaźnik rocznego zapotrzebowania na nieodnawialną energię pierwotną)
- Mostki termiczne

**Dział IX — Dostępność dla osób niepełnosprawnych** (ZL I-II, usługowe)
- Dojście do budynku bez barier
- Wejście (szerokość, pochylnia alternatywna)
- Winda (jeśli budynek ma więcej niż 2 kondygnacje nadziemne — zasady)
- Toalety dostępne

## Format wyjścia

Dokument markdown z:
1. **Nagłówek** — typ budynku, data wygenerowania, numer projektu (DO UZUPEŁNIENIA)
2. **Tabela kontrolna** (jak wyżej)
3. **Stopka** z przypomnieniem:

```text
UWAGA: Ten dokument to lista kontrolna. Każdy punkt wymaga weryfikacji
w aktualnej wersji Rozporządzenia WT na isap.sejm.gov.pl. Projektant
ponosi odpowiedzialność za zgodność projektu z aktualnymi przepisami.
```

## Co pokazać w czacie

Krótko (max 10 linii):

- Liczba punktów kontrolnych wygenerowanych
- Które działy były pominięte (jeśli nie dotyczą danego typu obiektu)
- Przypomnienie o konieczności weryfikacji aktualnego brzmienia

## Antywzorce

- ❌ Nie cytuj konkretnej treści § WT — przepisz zagadnienie własnymi słowami, z odniesieniem do §
- ❌ Nie wskazuj „spełnione / nie spełnione" — to decyzja projektanta
- ❌ Nie generuj listy jako „zatwierdzony przegląd zgodności" — to tylko checklist pomocniczy

## Lokalizacja zapisu

`projekty/WIP/<nazwa-projektu>/wt-check-<YYYY-MM-DD>.md`
