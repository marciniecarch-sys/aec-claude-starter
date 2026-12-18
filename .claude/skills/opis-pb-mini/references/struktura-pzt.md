# Referencja: Struktura opisu PZT (Projekt Zagospodarowania Terenu)

Pełna struktura opisu technicznego PZT zgodna z Rozporządzeniem Ministra Rozwoju z 11 września 2020 r. w sprawie szczegółowego zakresu i formy projektu budowlanego. **Zweryfikuj aktualne brzmienie na [isap.sejm.gov.pl](https://isap.sejm.gov.pl).**

> Ten plik to **referencja** dla skilla `/opis-pb-mini`. Claude wczytuje go przed generowaniem opisu i używa jako checklisty sekcji + treści modelowej. **Nie jest to gotowy opis** — każda sekcja wymaga uzupełnienia o dane konkretnego projektu.

---

## 1. Strona tytułowa

```text
PROJEKT BUDOWLANY — PROJEKT ZAGOSPODAROWANIA TERENU

Nazwa inwestycji: [PEŁNA NAZWA INWESTYCJI]
Adres: [MIEJSCOWOŚĆ, ULICA, NR DZIAŁKI/OBRĘB]
Kategoria obiektu budowlanego: [KAT. wg zał. do Prawa budowlanego]

Inwestor: [IMIĘ NAZWISKO / NAZWA FIRMY]
Adres inwestora: [ADRES]

Opracowanie:
mgr inż. arch. [IMIĘ NAZWISKO]
Uprawnienia budowlane do projektowania w specjalności architektonicznej
nr [NUMER UPRAWNIEŃ]
Członek [IZBA ARCHITEKTÓW RP], okręg [NAZWA], legitymacja nr [NR]

Data opracowania: [MIESIĄC ROK]
Numer egzemplarza: [X z Y]
```

## 2. Spis treści

Numerowany spis sekcji 1-10 (lub więcej, zależnie od projektu). Numery stron opcjonalne w wersji elektronicznej.

## 3. Podstawa opracowania

```text
1. Umowa z Inwestorem z dnia [DATA]
2. Mapa do celów projektowych nr [NUMER] z dnia [DATA],
   wykonana przez geodetę uprawnionego [IMIĘ NAZWISKO, nr upr.]
3. Wypis i wyrys z miejscowego planu zagospodarowania przestrzennego
   uchwalonego Uchwałą Rady Gminy [MIEJSCOWOŚĆ] nr [NR] z dnia [DATA]
   — ewentualnie: Decyzja o warunkach zabudowy nr [NR] z dnia [DATA]
4. Warunki techniczne przyłączenia do sieci:
   a) wodociągowej — pismo [GESTOR] z dnia [DATA], nr [NUMER]
   b) kanalizacji sanitarnej — pismo [GESTOR] z dnia [DATA], nr [NUMER]
   c) energetycznej — pismo [GESTOR] z dnia [DATA], nr [NUMER]
   d) gazowej — pismo [GESTOR] z dnia [DATA], nr [NUMER] (jeśli dot.)
5. Obowiązujące przepisy prawne:
   a) Ustawa z dnia 7 lipca 1994 r. — Prawo budowlane (z późn. zm.)
   b) Rozporządzenie Ministra Infrastruktury w sprawie warunków
      technicznych, jakim powinny odpowiadać budynki i ich usytuowanie
   c) Rozporządzenie Ministra Rozwoju z dnia 11 września 2020 r.
      w sprawie szczegółowego zakresu i formy projektu budowlanego
   d) obowiązujące normy PN-B / PN-EN
6. Wizja lokalna z dnia [DATA]
```

## 4. Przedmiot i cel opracowania

```text
Przedmiotem opracowania jest Projekt Zagospodarowania Terenu dla
inwestycji: [NAZWA INWESTYCJI] polegającej na:

- [KRÓTKI OPIS ZAKRESU INWESTYCJI, np. budowie budynku mieszkalnego
  jednorodzinnego z garażem wbudowanym, wraz z infrastrukturą
  techniczną]

Opracowanie stanowi integralną część projektu budowlanego i jest
podstawą do uzyskania decyzji o pozwoleniu na budowę.

Celem opracowania jest:
- określenie sposobu zagospodarowania działki pod zamierzoną inwestycję
- wykazanie zgodności zagospodarowania z MPZP / decyzją WZ
- określenie wpływu inwestycji na działki sąsiednie
- wyznaczenie obszaru oddziaływania obiektu
```

## 5. Stan istniejący

### 5.1. Lokalizacja

```text
Działka nr [NUMER], obręb [NUMER / NAZWA], gmina [NAZWA],
powiat [NAZWA], województwo [NAZWA].

Powierzchnia działki: [XXXX] m²
Powierzchnia ewidencyjna: [XXXX] m²
Numer księgi wieczystej: [NR KW]
Właściciel: [IMIĘ NAZWISKO / NAZWA FIRMY]

Kształt działki: [opisowy, np. prostokąt o wymiarach ok. 20 × 42,5 m]
Nachylenie terenu: [opis, np. teren płaski ze spadkiem w kierunku
południowym ok. 2%]
Rzędne terenu: od +[X,XX] m n.p.m. do +[X,XX] m n.p.m.
```

### 5.2. Dostępność komunikacyjna

```text
Dojazd do działki: z drogi publicznej [KATEGORIA DROGI] nr [NR] /
ul. [NAZWA].

Działka posiada bezpośredni dostęp do drogi publicznej? [TAK/NIE]
Jeśli NIE: dojazd przez działkę nr [NR] na podstawie służebności
przejazdu wpisanej w KW pod nr [NR].

Istniejący zjazd: [TAK/NIE]
Jeśli TAK: lokalizacja, wymiary. Jeśli NIE: wymaga nowego zjazdu.
```

### 5.3. Zabudowa istniejąca

```text
Na działce znajduje się / nie znajduje się zabudowa.

[Jeśli istnieje:]
- Budynek nr 1: [TYP] o powierzchni zabudowy [X] m², kubaturze [X] m³
- Stan techniczny: [DOBRY / ŚREDNI / ZŁY]
- Przeznaczenie: [DO ZACHOWANIA / DO ROZBIÓRKI]
- Numer decyzji o pozwoleniu (jeśli znany): [...]

[Jeśli rozbiórka:]
Zakres rozbiórki objęty osobnym opracowaniem / w ramach
niniejszego projektu.
```

### 5.4. Uzbrojenie istniejące

```text
Przez działkę / wzdłuż granic działki przebiegają następujące
sieci uzbrojenia terenu:

- Sieć wodociągowa: [LOKALIZACJA, ŚREDNICA, MATERIAŁ]
- Kanalizacja sanitarna: [LOKALIZACJA]
- Kanalizacja deszczowa: [LOKALIZACJA]
- Sieć gazowa średniego ciśnienia: [LOKALIZACJA, STREFA BEZPIECZ.]
- Sieć energetyczna napowietrzna/kablowa [X] kV: [LOKALIZACJA]
- Sieć teletechniczna: [LOKALIZACJA]

Służebności przesyłu wpisane w KW: [TAK/NIE — lista]
```

### 5.5. Zieleń i drzewostan

```text
Na działce znajduje się / nie znajduje się drzewostan wymagający
inwentaryzacji.

[Jeśli TAK:]
Inwentaryzacja dendrologiczna — osobne opracowanie.
Drzewa do wycinki: [LICZBA, GATUNKI] — wymaga zezwolenia / nie wymaga
Nasadzenia zastępcze: [wymóg wg decyzji / wymóg wg MPZP]
```

### 5.6. Ochrona konserwatorska / środowiskowa

```text
Działka [JEST / NIE JEST] położona w obszarze:
- strefy ochrony konserwatorskiej (zabytkowej / archeologicznej /
  ekspozycji) — [NAZWA STREFY, NR DECYZJI]
- parku krajobrazowego / obszaru Natura 2000 / obszaru chronionego
  krajobrazu — [NAZWA]
- obszaru szczególnego zagrożenia powodzią — [NAZWA, NR]
- obszaru osuwiskowego — [NAZWA, NR]

[W razie TAK — wymóg uzgodnienia z WUOZ / RDOŚ / ewentualne
zalecenia / ograniczenia]
```

## 6. Projektowane zagospodarowanie terenu

### 6.1. Lokalizacja projektowanego obiektu

```text
Projektowany budynek [TYP] usytuowany:
- w odległości [X] m od granicy północnej (minimum wg MPZP: [X] m)
- w odległości [X] m od granicy wschodniej
- w odległości [X] m od granicy południowej
- w odległości [X] m od granicy zachodniej
- w odległości [X] m od budynku na działce sąsiedniej nr [X]

Zgodnie z § [NR] Rozp. WT odległości od granicy:
- ściana z oknami: min. 3,0 m (zweryfikuj aktualne brzmienie)
- ściana bez okien / z otworami tylko od wschodu/zachodu: min. 4,0 m

Linia zabudowy wg MPZP: [NIEPRZEKRACZALNA / OBOWIĄZUJĄCA] —
zachowana.
```

### 6.2. Komunikacja wewnętrzna

```text
Dojazd do budynku:
- Zjazd z drogi publicznej — nowy / istniejący
- Nawierzchnia: [MATERIAŁ, np. kostka brukowa, asfalt]
- Szerokość drogi dojazdowej wewnętrznej: [X,X] m
- Promień łuku: [X,X] m

Miejsca postojowe:
- Liczba miejsc: [X] (wymagana wg MPZP: min. [X])
- Wymiary jednostkowe: 2,5 × 5,0 m (standard) / 3,6 × 5,0 m (MOP)
- Miejsce dla osób niepełnosprawnych: [X] (wymóg: min. [X])
- Lokalizacja: [opis]

Chodniki i ciągi piesze:
- Nawierzchnia: [MATERIAŁ]
- Szerokość minimalna: 1,5 m (chodnik / ciąg pieszy)
```

### 6.3. Zieleń projektowana

```text
Powierzchnia biologicznie czynna (BC): [X] m² = [X]% powierzchni
działki.
Wymóg MPZP: min. [X]%. Spełniono: [TAK/NIE]

Nasadzenia projektowane:
- Drzewa: [LICZBA, GATUNKI DOBRANE DO WARUNKÓW LOKALNYCH]
- Krzewy: [LICZBA, GATUNKI]
- Trawniki: [X] m²

Nasadzenia zastępcze za wycinane drzewa (jeśli dotyczy): [LICZBA
wg decyzji]
```

### 6.4. Ogrodzenie i mała architektura

```text
Ogrodzenie:
- Od strony drogi publicznej: [MATERIAŁ, WYSOKOŚĆ max 2,2 m
  wg § WT]
- Od strony sąsiadów: [MATERIAŁ, WYSOKOŚĆ]
- Brama wjazdowa: [LOKALIZACJA, SZEROKOŚĆ]
- Furtka: [LOKALIZACJA, SZEROKOŚĆ]

Mała architektura:
- Śmietnik (osłona): [MATERIAŁ, LOKALIZACJA, WYMIARY]
- Oświetlenie zewnętrzne: [LICZBA PUNKTÓW, TYP]
- Taras: [POWIERZCHNIA, MATERIAŁ, LOKALIZACJA]
```

## 7. Uzbrojenie techniczne

### 7.1. Woda

```text
Zaopatrzenie w wodę z sieci wodociągowej [GESTOR] przez przyłącze
wodociągowe [ŚREDNICA] mm, materiał [PE / PVC], długość [X] m.
Zasuwa zamykająca w pasie drogowym. Studnia wodomierzowa
w pasie zieleni w odległości [X] m od budynku.

Zapotrzebowanie na wodę (wg norm):
- bytowe: [X] m³/dobę
- przeciwpożarowe: [X] l/s (jeśli dotyczy)
```

### 7.2. Kanalizacja sanitarna

```text
Odprowadzenie ścieków sanitarnych:

[WARIANT A — sieć:]
Do zbiorczej sieci kanalizacji sanitarnej [GESTOR] przez przyłącze
[ŚREDNICA] mm, materiał [PVC], długość [X] m.

[WARIANT B — zbiornik:]
Zbiornik szczelny o pojemności [X] m³, materiał [BETON / POLIMERY],
usytuowany w odległości [X] m od budynku i [X] m od granicy.
Opróżnianie przez wyspecjalizowany podmiot.

[WARIANT C — oczyszczalnia:]
Przydomowa oczyszczalnia ścieków o wydajności [X] osób / [X] m³/dobę,
drenaż rozsączający na gruncie klasy [X].
```

### 7.3. Kanalizacja deszczowa

```text
Odprowadzenie wód opadowych z dachu i powierzchni utwardzonych:
- Z dachu: [RYNNY → RURY SPUSTOWE → SKRZYNKI ROZSĄCZAJĄCE /
  ZBIORNIK RETENCYJNY]
- Z powierzchni utwardzonych: [SPADEK NA TEREN BIOLOGICZNIE CZYNNY]

Powierzchnia utwardzona: [X] m²
Powierzchnia dachu: [X] m²
Objętość retencji: [X] m³ (wg obliczeń branżowych)
```

### 7.4. Energia elektryczna

```text
Zasilanie z sieci [GESTOR] przez przyłącze [KABLOWE / NAPOWIETRZNE]
[NN / SN]. Złącze kablowo-pomiarowe w linii ogrodzenia.

Moc przyłączeniowa: [X] kW
Napięcie: 230/400 V
Taryfa: [G11 / G12 / G12w — zgodnie z wyborem inwestora]
```

### 7.5. Gaz ziemny (jeśli dotyczy)

```text
Przyłącze gazu ziemnego [NC / NS] z sieci [GESTOR].
Szafka gazowa na granicy działki, reduktor [NC → NN].
Długość przyłącza: [X] m.

Moc instalacji gazowej: [X] kW (wg projektu instalacji sanitarnych)
```

### 7.6. Teletechnika

```text
Przyłącze telekomunikacyjne (światłowód) z sieci [OPERATOR]
w drodze publicznej. Rura ochronna PCV ø 40 mm od granicy działki
do budynku.
```

## 8. Bilans terenu

| Parametr | Wartość | % działki | Wymóg MPZP |
|---|---:|---:|---:|
| Powierzchnia działki | [X] m² | 100% | — |
| Powierzchnia zabudowy | [X] m² | [X]% | max [X]% |
| Powierzchnia utwardzona (dojścia, dojazdy, tarasy) | [X] m² | [X]% | — |
| Powierzchnia biologicznie czynna | [X] m² | [X]% | min [X]% |

**Intensywność zabudowy:**
- brutto (powierzchnia całkowita wszystkich kondygnacji / powierzchnia działki) = [X]
- netto (powierzchnia użytkowa / powierzchnia działki) = [X]
- wymóg MPZP: max [X]
- **spełniono: [TAK/NIE]**

## 9. Obszar oddziaływania obiektu

Zgodnie z art. 3 pkt 20 Prawa budowlanego, obszar oddziaływania obiektu obejmuje teren wyznaczony w otoczeniu obiektu, na którym będą mogły wystąpić oddziaływania projektowanego obiektu w zakresie jego:

- wpływu na środowisko (hałas, zacienienie, przesłanianie)
- wpływu na architekturę (gabaryt, forma)
- wpływu na infrastrukturę techniczną i społeczną

**Dla projektowanej inwestycji obszar oddziaływania obejmuje:**

- działkę nr [X] (działka inwestycji)
- działki sąsiednie nr [LISTA] — zacienienie, przesłanianie okien
- [LUB] obszar oddziaływania ogranicza się do działki inwestora

**Uzasadnienie:** [KONKRETNA ANALIZA — odległości, wysokości, dobór
otworów okiennych sąsiada]

## 10. Zgodność z MPZP / WZ

**Weryfikacja zgodności projektu z zapisami planu / decyzji:**

| Parametr | Wymóg MPZP / WZ | Projekt | Zgodność |
|---|---|---|---|
| Przeznaczenie terenu | [MN / MW / U / ...] | [...] | TAK/NIE |
| Linia zabudowy | [NIEPRZEKRACZALNA/OBOW.] | zachowana | TAK |
| Wysokość max | [X] m | [X,X] m | TAK |
| Intensywność zabudowy | max [X] | [X] | TAK |
| Pow. zabudowy | max [X]% | [X]% | TAK |
| Pow. biol. czynna | min [X]% | [X]% | TAK |
| Kąt dachu | [X-Y]° | [Z]° | TAK |
| Pokrycie dachu | [ograniczenia] | [...] | TAK |
| Kolorystyka | [ograniczenia] | [...] | TAK |
| Liczba miejsc postoj. | min [X] | [X] | TAK |
| Ogrodzenie | [ograniczenia] | [...] | TAK |

**Wniosek:** Projekt jest zgodny z zapisami [MPZP / Decyzji WZ nr ...].

## 11. Podpisy

```text
Opracował:

mgr inż. arch. [IMIĘ NAZWISKO]
Uprawnienia budowlane do projektowania w specjalności architektonicznej
nr [NUMER]
Członek [IZBA ARCHITEKTÓW RP], okręg [NAZWA], legitymacja nr [NR]

Podpis: _______________________        Data: [DATA]
```

## 12. Załączniki do PZT (lista)

1. Mapa do celów projektowych z naniesionym zagospodarowaniem terenu (skala 1:500)
2. Wypis i wyrys z MPZP / Decyzja WZ
3. Warunki przyłączeniowe od gestorów sieci (kopie)
4. Oświadczenie o posiadanym prawie do dysponowania nieruchomością na cele budowlane (PB-3)
5. Zaświadczenie z Izby Architektów / Inżynierów Budownictwa o aktualnym członkostwie
6. Dokumentacja fotograficzna stanu istniejącego (opcjonalnie)

---

**UWAGA:** Treść niniejszej referencji to **wzorzec do adaptacji**. Każdy projekt wymaga indywidualnej weryfikacji przez architekta z uprawnieniami. Brzmienie § WT, § KPA i Rozp. MR z 11.09.2020 należy zawsze zweryfikować na [isap.sejm.gov.pl](https://isap.sejm.gov.pl) w momencie pracy.
