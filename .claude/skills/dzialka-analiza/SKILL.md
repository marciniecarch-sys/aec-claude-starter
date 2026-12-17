---
name: dzialka-analiza
description: Generuje checklist przed zakupem działki pod inwestycję budowlaną — stan prawny, MPZP/WZ, uzbrojenie, warunki gruntowe, dojazd, sąsiedztwo, obciążenia. Używaj gdy użytkownik rozważa zakup działki i chce listę rzeczy do sprawdzenia. Triggery — "analiza działki", "sprawdzenie działki", "czy warto kupić działkę", "due diligence działka", "/dzialka-analiza".
---

# Skill: /dzialka-analiza

## Cel

Wygenerować systematyczną listę kontrolną do analizy działki pod kątem zakupu i realizacji inwestycji budowlanej. Działka to inwestycja na dekady — jeden przeoczony punkt (np. brak zjazdu, strefa archeologiczna) może zablokować budowę.

## Co użytkownik musi podać

- Numer działki + obręb + gmina
- Planowany typ inwestycji (dom jednorodzinny / wielorodzinny / usługowy / inwestycja mieszana)
- Czy już zna cenę ofertową

## Struktura checklistu

Wygeneruj tabelę: **Kategoria | Punkt do sprawdzenia | Jak sprawdzić | Status (☐ / ✓ / ✗) | Uwagi**.

### A. Stan prawny

- Właściciel aktualny (sprawdzić KW w EKW)
- Obciążenia hipoteczne
- Służebności (przejścia, przejazdu, przesyłu)
- Współwłasność / wspólnota
- Umowa przedwstępna wymagana przy zadatku
- Status prawny gruntu (grunt orny — wymaga odrolnienia, leśny — wyłączenia z produkcji leśnej)

### B. Planistyczny

- Czy jest MPZP? Jeśli tak:
  - Nazwa planu
  - Przeznaczenie w planie (MN, MW, U, P, ZL, R, …)
  - Parametry zabudowy (wysokość, intensywność, % zieleni)
  - Linie zabudowy
  - Ograniczenia w kolorystyce / materiałach
- Jeśli brak MPZP:
  - Potrzebna decyzja WZ
  - Zasada „dobrego sąsiedztwa" — analiza sąsiedztwa (co jest wokoło)
  - Czas uzyskania WZ (2-6 miesięcy)
- Czy w Studium uwarunkowań (jeśli brak MPZP i WZ)

### C. Geoportal / dokumenty publiczne

- Mapa zasadnicza (uzbrojenie, granice)
- Mapa ewidencyjna (wymiary dokładne)
- Ewidencja gruntów (klasa gruntu, powierzchnia)
- Sieci podziemne (gaz, woda, kanalizacja, prąd, teletechnika)

### D. Dojazd

- Działka ma bezpośredni dostęp do drogi publicznej?
- Jeśli nie — czy jest służebność przejazdu (zapisana w KW)
- Kategoria drogi dojazdowej (gminna / powiatowa / wojewódzka)
- Zjazd — czy istnieje, czy wymaga uzgodnienia (szczególnie przy drogach powiatowych/wojewódzkich)
- Szerokość drogi dojazdowej

### E. Uzbrojenie techniczne

- Woda — gdzie jest przyłącze, odległość, warunki od wodociągów
- Kanalizacja sanitarna — jak wyżej, lub zbiornik szczelny/oczyszczalnia
- Prąd — gdzie słup, odległość, moc dostępna (wystarczy 11 kW, pompa ciepła 22 kW)
- Gaz — czy jest w drodze, czy warunki przyłącza
- Teletechnika / światłowód

### F. Warunki gruntowe

- Badania gruntu (jeśli brak — koszt 2-5 tys. zł, zlecić geologowi)
- Poziom wód gruntowych (ważne dla fundamentów i piwnic)
- Nośność gruntu
- Nasypy, torfy, gruzy (podnoszą koszt fundamentów)

### G. Ograniczenia terenowe

- Strefa ochrony konserwatorskiej (archeologicznej, zabytkowej)
- Strefa ochrony przyrody (Natura 2000, obszar chroniony)
- Strefa uciążliwości (kolej, droga szybkiego ruchu, zakład przemysłowy, lotnisko, maszt)
- Linie wysokiego napięcia (pasy ochronne)
- Rurociągi, gazociągi (strefa bezpieczeństwa)
- Teren zalewowy (sprawdzić mapy zagrożenia powodziowego)
- Obszary wysokiego poziomu wód gruntowych
- Osuwiska (mapy SOPO)

### H. Sąsiedztwo

- Charakter zabudowy (zabudowa jednorodzinna / wielorodzinna / rolna)
- Działki sąsiednie — status, czy plany budowy?
- Kierunki świata (jakie wschód/zachód/południe — nasłonecznienie)
- Przewiewy, hałas, zapachy (fermy, oczyszczalnie w pobliżu)

### I. Ekonomia

- Cena oferowana vs ceny transakcyjne w okolicy (sprawdzić w rejestrze cen i wartości nieruchomości w starostwie)
- Koszt doprowadzenia uzbrojenia (jeśli brak)
- Koszt fundamentów przy słabych gruntach (dodatkowo +20-50%)
- Podatek od czynności cywilnoprawnych (PCC) 2% (zwykle)
- Taksa notarialna + opłaty sądowe za KW

### J. Czas

- Jak długo potrwa WZ (jeśli potrzebne)
- Jak długo projekt + pozwolenie na budowę
- Szacowany start budowy (od zakupu)

## Format wyjścia

Dokument markdown z tabelą checklistu + sekcja na końcu z „CZERWONE FLAGI" — gdzie wpisać problemy wymagające decyzji przed zakupem.

## Co pokazać w czacie

Krótko:
- Liczba punktów w checkliście
- Top 5 punktów które są DEALBREAKERAMI jeśli wyjdą negatywnie (np. brak zjazdu, teren zalewowy)
- Przypomnienie: niektóre dane dostępne publicznie (Geoportal, EKW, BIP gminy), inne wymagają wizyty w urzędzie lub badań

## Antywzorce

- ❌ Nie oceniaj „czy warto kupić" — to subiektywne, tylko generuj listę do sprawdzenia
- ❌ Nie wymyślaj parametrów MPZP — wskaż użytkownikowi gdzie sprawdzić
- ❌ Nie szacuj kosztu uzbrojenia bez konkretnych warunków przyłącza

## Lokalizacja zapisu

`projekty/<nazwa-projektu>/analiza-dzialki-<YYYY-MM-DD>.md`
