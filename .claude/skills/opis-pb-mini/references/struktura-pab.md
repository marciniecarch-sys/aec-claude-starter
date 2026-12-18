# Referencja: Struktura opisu PAB (Projekt Architektoniczno-Budowlany)

Pełna struktura opisu technicznego PAB zgodna z Rozporządzeniem Ministra Rozwoju z 11 września 2020 r. **Zweryfikuj aktualne brzmienie na [isap.sejm.gov.pl](https://isap.sejm.gov.pl).**

> Referencja dla skilla `/opis-pb-mini`. Claude używa jako checklisty sekcji + treści modelowej. Każda sekcja wymaga uzupełnienia o dane projektu.

---

## 1. Strona tytułowa

```text
PROJEKT BUDOWLANY — PROJEKT ARCHITEKTONICZNO-BUDOWLANY

Nazwa inwestycji: [PEŁNA NAZWA]
Adres: [MIEJSCOWOŚĆ, ULICA, NR DZIAŁKI/OBRĘB]
Kategoria obiektu budowlanego: [KAT.]
Klasa odporności pożarowej: [A / B / C / D / E]

Inwestor: [...]

Opracowanie:
mgr inż. arch. [IMIĘ NAZWISKO], upr. nr [...]
```

## 2. Spis treści

Sekcje 1-12 numerowane.

## 3. Podstawa opracowania

- Projekt Zagospodarowania Terenu (opracowanie poprzedzające)
- Dokumenty jak w PZT
- Projekty branżowe (lub ich założenia wstępne)

## 4. Przeznaczenie i program użytkowy

```text
Projektowany obiekt stanowi: [TYP OBIEKTU, np. budynek mieszkalny
jednorodzinny wolnostojący z garażem wbudowanym].

Program użytkowy:

PARTER:
- Pow. [X,XX] m² — [POMIESZCZENIE 1]
- Pow. [X,XX] m² — [POMIESZCZENIE 2]
- Pow. [X,XX] m² — [POMIESZCZENIE 3]
RAZEM PARTER: [XXX,XX] m²

PIĘTRO 1:
- Pow. [X,XX] m² — [POMIESZCZENIE 1]
- Pow. [X,XX] m² — [POMIESZCZENIE 2]
RAZEM PIĘTRO 1: [XXX,XX] m²

PODDASZE (jeśli dot.):
...
RAZEM PODDASZE: [XXX,XX] m²

GARAŻ:
- Pow. [X,XX] m²

Zestawienie powierzchni:
- Powierzchnia zabudowy: [XXX,XX] m²
- Powierzchnia użytkowa (PU): [XXX,XX] m²
  - w tym PUM (mieszkalna) / PUU (usługowa): [XXX,XX] m²
- Powierzchnia netto / brutto wszystkich kondygnacji: [XXX,XX] m²
- Kubatura brutto: [XXXX,XX] m³
```

## 5. Forma architektoniczna i funkcja

```text
Forma budynku stanowi: [OPIS BRYŁY, np. zwarta bryła prostopadłościenna
z dachem dwuspadowym o kątach nachylenia połaci 35°].

Kompozycja elewacji: [OPIS, np. symetryczna o stonowanym detalu,
nawiązująca do tradycyjnej zabudowy jednorodzinnej regionu].

Nawiązanie do kontekstu urbanistycznego:
- Bryła budynku o wysokości [X,XX] m do kalenicy — zgodna z wysokością
  budynków sąsiednich (średnio [X,XX] m)
- Materiały elewacyjne — [TYNK / KLINKIER / ...] — zgodne z charakterem
  zabudowy w okolicy
- Kolorystyka — [OPIS] — stonowana, zgodna z MPZP

Funkcja: [MIESZKALNA JEDNORODZINNA / INNA — zgodnie z MPZP]
```

## 6. Układ przestrzenny

```text
Budynek [LICZBA] kondygnacji nadziemnych + [LICZBA] podziemnych,
podpiwniczony / niepodpiwniczony.

PARTER:
Układ oparty na [DNIU STREFY DZIENNEJ przy [KIERUNEK] / KUCHNI
Z JADALNIĄ / ...]. Wejście główne od strony [KIERUNEK], przedsionek,
hall komunikacyjny.

Pomieszczenia:
- Wiatrołap [X,XX] m² — przestrzeń wejściowa
- Hall komunikacyjny [X,XX] m² — szerokość [X,XX] m, min. 1,20 m
- Salon z jadalnią [X,XX] m² — otwarty na kuchnię
- Kuchnia [X,XX] m²
- WC parter [X,XX] m² — zgodnie z § WT (dostępność)
- Pomieszczenie techniczne [X,XX] m² — źródło ciepła, przyłącza
- Garaż wbudowany [X,XX] m² — pojedyncze stanowisko / podwójne

PIĘTRO:
- Komunikacja — schody [SZEROKOŚĆ, LICZBA STOPNI]
- Pokój dzienny / sypialnia główna [X,XX] m² z łazienką przyległą
- Pokój 2 [X,XX] m²
- Pokój 3 [X,XX] m²
- Łazienka wspólna [X,XX] m²
- Pomieszczenie gospodarcze [X,XX] m²

SCHODY:
- Szerokość użytkowa biegu: min. [X,XX] m (wg § WT)
- Wysokość stopni: [XX] cm
- Głębokość stopni: [XX] cm
- Nachylenie: [XX]° (sprawdź § WT dla typu budynku)
- Materiał: [BETON / STAL / DREWNO]
- Balustrada: wysokość 1,10 m, pionowe sztabki co max 12 cm
```

## 7. Rozwiązania konstrukcyjne

```text
Opis konstrukcji opracowany jest w PROJEKCIE KONSTRUKCJI (osobne
opracowanie branżowe sporządzone przez konstruktora uprawnionego).

Główne założenia konstrukcyjne (do uszczegółowienia w projekcie
branżowym):

FUNDAMENTY:
- Typ: [ŁAWY FUNDAMENTOWE / PŁYTA FUNDAMENTOWA / FUNDAMENTY PUNKTOWE]
- Materiał: beton klasy [C25/30 / inne]
- Izolacja: pozioma + pionowa, dwuwarstwowa
- Warunki posadowienia: na bazie [BADAŃ GRUNTU / WIEDZY DOŚW.]

ŚCIANY NOŚNE ZEWNĘTRZNE:
- Technologia: [MUROWANE Z CERAMIKI / BETON KOMÓRKOWY / SILIKATY /
  PUSTAKI / SZKIELET DREWNIANY]
- Grubość warstwy konstrukcyjnej: [X] cm
- Izolacja termiczna: [STYROPIAN / WEŁNA], grubość [X] cm
- Elewacja: [TYNK CIENKOWARSTWOWY / KLINKIER / DREWNO]

ŚCIANY NOŚNE WEWNĘTRZNE:
- Materiał, grubość

ŚCIANKI DZIAŁOWE:
- Materiał (ceramika / gipskarton), grubość

STROPY:
- [TERIVA / MONOLITYCZNE ŻELBETOWE / PREFABRYKOWANE / DREWNIANE]
- Grubość

DACH:
- Konstrukcja: [WIĘŹBA DREWNIANA / STROPODACH PŁASKI]
- Pokrycie: [DACHÓWKA CERAMICZNA / BETONOWA / BLACHA NA RĄBEK]
- Warstwa paroizolacji, wentylacja połaci dachu

SCHODY, NADPROŻA, WYKOŃCZENIA KONSTRUKCYJNE: wg projektu konstruktora
```

## 8. Materiały wykończeniowe

```text
ELEWACJE:
- Elewacja główna: [MATERIAŁ, KOLOR]
- Cokół: [MATERIAŁ, KOLOR, WYSOKOŚĆ]
- Stolarka okienna: [PVC/DREWNO/ALUMINIUM], pakiet szybowy 3-szybowy,
  Uwmax = 0,9 W/m²K (zweryfikuj aktualny wymóg § WT)
- Stolarka drzwiowa zewnętrzna: [MATERIAŁ, Umax], parametry wg § WT

POKRYCIE DACHU:
- Materiał: [...]
- Kolor: [...]
- Obróbki blacharskie: [MATERIAŁ, np. blacha stalowa ocynkowana]
- Rynny i rury spustowe: [MATERIAŁ, np. tytan-cynk]

WYKOŃCZENIA WEWNĘTRZNE (standard DEWELOPERSKI / POD KLUCZ):
- Posadzki: [WYLEWKA / PŁYTKI / PANELE / parkiet]
- Ściany: [TYNK + MALOWANIE / PŁYTKI / INNE]
- Sufity: [TYNK + MALOWANIE / SUFIT PODWIESZANY]
- Stolarka wewnętrzna: [MATERIAŁ, STANDARD]
```

## 9. Instalacje — założenia

**UWAGA:** szczegółowe rozwiązania w projektach branżowych.

```text
INSTALACJE SANITARNE (projekt branżowy, inżynier sanitarny):
- Woda zimna i ciepła: rury [MATERIAŁ], izolacja, obieg CWU
- Kanalizacja sanitarna: rury PVC, spadki
- Ogrzewanie: [TYP: pompa ciepła powietrze-woda / kocioł gazowy /
  kocioł na biomasę], moc [X] kW
- System dystrybucji: [ogrzewanie podłogowe / grzejniki / mieszane]
- Ciepła woda użytkowa: [zasobnik przy pompie / junkers gazowy]
- Wentylacja: [NATURALNA / MECHANICZNA WYWIEWNA / NAWIEWNO-WYWIEWNA
  Z REKUPERACJĄ], sprawność [X]%
- Klimatyzacja (jeśli): [TYP, MOC]
- Instalacja gazowa (jeśli): [MATERIAŁ, ODBIORNIKI]

INSTALACJE ELEKTRYCZNE (projekt branżowy, inżynier elektryk):
- Zasilanie: wg warunków gestora sieci, moc [X] kW
- Rozdzielnica główna: lokalizacja, wyposażenie
- Oświetlenie wewnętrzne: wg § WT (natężenie, oświetlenie ewakuacyjne)
- Gniazda wtykowe: wg § WT (liczba gniazd w pomieszczeniach)
- Instalacja odgromowa: wg obliczeń, poziom ochrony [...]
- Przepięcia: ograniczniki klasy B+C w rozdzielnicy głównej

TELETECHNIKA (jeśli projekt branżowy):
- Przyłącze telekomunikacyjne (światłowód)
- Sieć LAN wewnętrzna, SSWiN (alarm), CCTV (opcjonalnie)
```

## 10. Charakterystyka energetyczna budynku

**UWAGA:** Pełne obliczenia w ŚWIADECTWIE CHARAKTERYSTYKI ENERGETYCZNEJ wykonanym przez audytora z uprawnieniami + certyfikowanym programem.

```text
Podstawowe parametry:
- Powierzchnia użytkowa ogrzewana (Af): [X] m²
- Kubatura ogrzewana (Vc): [X] m³

Współczynniki przenikania ciepła przegród:

| Przegroda | Umax (W/m²K) wg § WT | Projekt |
|---|---:|---:|
| Ściany zewnętrzne | 0,20 | [X] |
| Dach / stropodach | 0,15 | [X] |
| Stropy nad nieogrzewanymi | 0,25 | [X] |
| Podłoga na gruncie | 0,30 | [X] |
| Okna | 0,9 | [X] |
| Drzwi zewnętrzne | 1,3 | [X] |

(zweryfikuj aktualne Umax na podstawie aktualnego brzmienia § WT)

Wskaźnik EP (roczne zapotrzebowanie na nieodnawialną energię pierwotną):
- EPmax wg § WT: [X] kWh/m²·rok
- EP projektowane: [X] kWh/m²·rok — SPEŁNIA / NIE SPEŁNIA

Źródła energii:
- Źródło główne: [...]
- OZE (fotowoltaika / pompa ciepła / solar): [MOC, UDZIAŁ]
```

## 11. Dostępność i zrównoważone użytkowanie

```text
Budynek projektowany jako:
- [MIESZKALNY JEDNORODZINNY — wymogi dostępności dla osób ze
  szczególnymi potrzebami ograniczone, zgodnie z § WT]
- [USŁUGOWY / UŻYT. PUBLICZNEJ — pełna dostępność zgodnie z § WT
  Dział IX i ustawą o dostępności]

Dla obiektów wymagających dostępności:
- Wejście — pochylnia o nachyleniu max 6% / platforma
- Szerokość drzwi: min. 90 cm w świetle
- Toaleta dla osób niepełnosprawnych: wymiary min. 150×200 cm
- Winda (jeśli budynek > 2 kondygnacje): zgodnie z § WT
- Oznakowanie — zgodne z zasadami uniwersalnego projektowania
```

## 12. Warunki ochrony przeciwpożarowej

**UWAGA:** Szczegóły w OPERACIE PPOŻ. wykonanym przez rzeczoznawcę.

```text
Kategoria zagrożenia ludzi (ZL):
- ZL I — mieszkalne jednorodzinne, mieszkalne wielorodzinne
- ZL II — opieki medycznej, żłobki, przedszkola
- ZL III — biurowe, usługowe
- ZL IV — mieszkania w budynkach wysokich
- ZL V — budynki zamieszkania zbiorowego

Dla niniejszego projektu: ZL [...]

Klasa odporności pożarowej budynku: [A / B / C / D / E]
Wymagana klasa na podstawie:
- kategorii ZL
- wysokości budynku
- liczby kondygnacji
- powierzchni strefy pożarowej

Strefy pożarowe:
- Liczba stref: [...]
- Maksymalna powierzchnia strefy: [...] m²
- Elementy oddzielenia ppoż.: ściany, stropy, drzwi EI [NR]

Drogi ewakuacyjne:
- Szerokość komunikacji wewnętrznej: min. [X] cm
- Długość dojścia do wyjścia ewakuacyjnego: max [X] m
- Liczba wyjść ewakuacyjnych: [...]
- Oznakowanie ewakuacyjne — zgodne z PN-N-01256
- Oświetlenie ewakuacyjne i awaryjne (jeśli wymagane)

Hydranty wewnętrzne (jeśli wymagane): [LICZBA, LOKALIZACJA]
Instalacja sygnalizacji pożaru SAP (jeśli wymagana): [TYP]
Instalacja tryskaczowa (jeśli wymagana): [TYP]

Uzgodnienie przeciwpożarowe: wg rzeczoznawcy ds. zabezpieczeń ppoż.
[IMIĘ NAZWISKO, nr uprawnień], załącznik: uzgodnienie nr [NR]
z dnia [DATA].
```

## 13. Podpisy i załączniki

```text
Opracował:

mgr inż. arch. [IMIĘ NAZWISKO]
Uprawnienia budowlane do projektowania w specjalności architektonicznej
nr [NUMER]
Członek Izby Architektów RP, okręg [NAZWA], legitymacja nr [NR]

Podpis: _______________________        Data: [DATA]
```

**Załączniki:**

1. Rysunki architektoniczne (rzuty, przekroje, elewacje — skala 1:50 lub 1:100)
2. Opisy techniczne branżowe (konstrukcja, sanitarna, elektryczna)
3. Świadectwo charakterystyki energetycznej / Projektowana charakterystyka energetyczna
4. Uzgodnienie przeciwpożarowe (jeśli wymagane)
5. Oświadczenia projektantów branżowych
6. Dokumentacja fotograficzna (opcjonalnie)

---

**UWAGA KOŃCOWA:** Niniejsza referencja to **wzorzec do adaptacji**. Każdy projekt wymaga indywidualnej weryfikacji przez architekta z uprawnieniami. Brzmienie § WT, Rozp. MR z 11.09.2020 i Prawa budowlanego — zawsze zweryfikuj na [isap.sejm.gov.pl](https://isap.sejm.gov.pl).
