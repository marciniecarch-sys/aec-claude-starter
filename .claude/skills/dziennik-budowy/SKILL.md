---
name: dziennik-budowy
description: Generuje szablon wpisu do dziennika budowy zgodnie z wymaganiami Prawa budowlanego — dla kierownika budowy, inspektora nadzoru, projektanta sprawującego nadzór autorski. Używaj gdy użytkownik chce udokumentować wpis do dziennika, standardowy wpis dzienny, odbiór etapu, zgłoszenie usterki. Triggery — "dziennik budowy", "wpis do dziennika", "/dziennik-budowy".
---

# Skill: /dziennik-budowy

## Cel

Pomóc kierownikowi budowy / inspektorowi nadzoru szybko sformułować wpis do dziennika budowy. Wpis musi być merytoryczny, konkretny, datowany, opisujący stan faktyczny.

**UWAGA:** Dziennik budowy od 2023 r. w wielu przypadkach prowadzony jest elektronicznie (EDB — Elektroniczny Dziennik Budowy). Format wpisu pozostaje taki sam. Papierowy dziennik stosowany dla inwestycji zgłoszonych przed wejściem w życie przepisów o EDB lub w sytuacjach, gdy EDB nie jest wymagany.

## Co użytkownik musi podać

- Typ wpisu:
  - `dzienny` — standardowy wpis dzienny o postępie robót
  - `rozpoczęcie-robót` — wpis o rozpoczęciu etapu
  - `zakończenie-etapu` — zakończenie etapu, gotowość do odbioru
  - `odbiór-robót-zanikających` — np. fundamenty, zbrojenie przed betonem
  - `usterka` — zgłoszenie usterki / niezgodności
  - `wstrzymanie` — wstrzymanie robót
  - `wznowienie` — wznowienie wstrzymanych robót
  - `polecenie` — polecenie inspektora / projektanta
- Data wpisu
- Rola wpisującego (kierownik budowy / inspektor nadzoru / projektant autorski)
- Przedmiot wpisu (krótko)

## Struktura wpisu

```markdown
Data: [DD.MM.YYYY]
Autor wpisu: [Rola] [Imię Nazwisko] [Nr uprawnień]

[TREŚĆ WPISU]

Podpis: __________________
```

### Standardy merytoryczne wpisu

Każdy wpis MUSI zawierać:

1. **Stan faktyczny** — co zostało zrobione (opisowo)
2. **Zgodność z projektem** — wskazać, czy zgodne z projektem (podać numer rysunku)
3. **Odchylenia** (jeśli są) — konkretny opis + uzasadnienie + zgoda projektanta jeśli wymagana
4. **Materiały** — jakie materiały wbudowane (certyfikaty, atesty)
5. **Pogoda / warunki** — jeśli ma znaczenie dla robót (betonowanie, ocieplenia, dach)
6. **Obecni** — kto brał udział (dla odbiorów)

## Szablony per typ wpisu

### Wpis dzienny

```text
Data: 15.06.2026
Wpisujący: kierownik budowy mgr inż. [nazwisko] upr. [nr]

W dniu dzisiejszym wykonywane roboty:
- Zbrojenie stropu nad parterem w osiach 1-3
- Montaż szalunków słupów S1-S4 w osi B
- Dostarczono: pręty ø12 (2 tony, cert. XYZ), beton C25/30 (6 m³, atest ABC)

Warunki pogodowe: +18°C, bezchmurnie, brak opadów.

Roboty zgodne z projektem, rysunek konstrukcyjny S-01 rew. 2.
```

### Wpis — odbiór robót zanikających

```text
Data: 18.06.2026
Wpisujący: kierownik budowy mgr inż. [nazwisko] upr. [nr]

Zgłaszam gotowość do odbioru robót zanikających:
- Zbrojenie stropu nad parterem w osiach 1-3 (rysunek S-01 rew. 2)
- Deskowanie przygotowane, zbrojenie wykonane zgodnie z projektem

Proszę inspektora nadzoru o potwierdzenie odbioru przed betonowaniem
planowanym na 19.06.2026 godz. 7:00.

Obecność na odbiorze:
- Kierownik budowy: [nazwisko]
- Zbrojarz: [nazwisko]
```

### Wpis — zgłoszenie usterki / niezgodności

```text
Data: 20.06.2026
Wpisujący: inspektor nadzoru inż. [nazwisko] upr. [nr]

Stwierdzono niezgodność z projektem:
- Rysunek A-04 rew. 1 przewiduje otwór okienny 120×150 cm w osi C/2
- Wykonano otwór 100×150 cm (różnica -20 cm w szerokości)

Polecenie:
1. Zatrzymać dalsze roboty w tym obszarze
2. Zwołać konsultację z projektantem w ciągu 2 dni roboczych
3. Zaproponować rozwiązanie (poszerzenie otworu LUB akceptacja projektanta zmiany)

Odpowiedzialny: kierownik budowy
Termin odpowiedzi: 22.06.2026
```

### Wpis — wstrzymanie robót

```text
Data: 22.06.2026
Wpisujący: inspektor nadzoru inż. [nazwisko] upr. [nr]

Z uwagi na:
- [konkretny powód: brak dokumentacji / wada materiału / zagrożenie BHP / warunki pogodowe]

Wstrzymuję roboty w zakresie: [jaki zakres]

Wznowienie robót możliwe po: [warunek do spełnienia]
```

## Format wyjścia

Markdown — gotowy do wpisania do EDB (copy-paste) lub spisania do papierowego dziennika.

## Co pokazać w czacie

Krótko:
- Typ wygenerowanego wpisu
- Przypomnienie: wpis musi być podpisany w dniu wykonania, nie można antydatować
- Jeśli EDB — przypomnieć że system blokuje wpisy antydatowane

## Antywzorce

- ❌ Nie generuj wpisu bez konkretów (nazwa materiału, numer rysunku, oś, kondygnacja)
- ❌ Nie używaj ogólników („wszystko wykonano zgodnie z projektem") — opisuj CO konkretnie
- ❌ Nie dodawaj danych które nie są prawdą (certyfikaty, atesty — tylko te rzeczywiste)
- ❌ Nie podpisuj wpisu — pole do uzupełnienia

## Lokalizacja zapisu

`projekty/<nazwa-projektu>/dziennik/wpis-<YYYY-MM-DD>-<typ>.md`
