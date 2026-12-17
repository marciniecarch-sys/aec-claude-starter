---
name: protokol-odbioru
description: Generuje szablon protokołu odbioru robót budowlanych — częściowego, końcowego, pogwarancyjnego. Używaj gdy użytkownik przygotowuje odbiór etapu, kończy roboty, lub robi odbiór po usterkach. Triggery — "protokół odbioru", "odbiór robót", "odbiór końcowy", "odbiór częściowy", "/protokol-odbioru".
---

# Skill: /protokol-odbioru

## Cel

Wygenerować profesjonalny protokół odbioru robót zgodny z praktyką budowlaną. Protokół to dokument, który jest podstawą do rozliczenia wykonawcy i rozpoczęcia biegu okresów gwarancyjnych.

## Co użytkownik musi podać

- Typ odbioru:
  - `częściowy` — odbiór etapu robót w trakcie realizacji
  - `końcowy` — odbiór po zakończeniu umowy / wszystkich robót
  - `usterek` — odbiór po usunięciu usterek
  - `pogwarancyjny` — odbiór po upływie okresu gwarancji (dla uwolnienia zabezpieczenia)
- Nazwa inwestycji + adres
- Strony:
  - Inwestor (nazwa, przedstawiciel)
  - Wykonawca (nazwa, kierownik budowy)
  - Inspektor nadzoru (jeśli jest)
  - Projektant (jeśli uczestniczy w odbiorze)
- Zakres odbieranych robót
- Numer umowy / datę umowy
- Data odbioru

## Struktura protokołu

### Strona 1 — Nagłówek

```markdown
                        PROTOKÓŁ ODBIORU [TYP] ROBÓT BUDOWLANYCH

Numer protokołu: [NUMER]
Data sporządzenia: [DD.MM.YYYY]
Miejsce odbioru: [adres inwestycji]

INWESTYCJA: [pełna nazwa]
NUMER UMOWY: [numer] z dnia [data]
```

### Sekcja 1 — Strony odbioru

```markdown
ZAMAWIAJĄCY / INWESTOR:
[Nazwa, adres, NIP]
Reprezentowany przez: [Imię Nazwisko, funkcja]

WYKONAWCA:
[Nazwa, adres, NIP]
Reprezentowany przez: [Imię Nazwisko, funkcja]
Kierownik budowy: [Imię Nazwisko, nr uprawnień]

INSPEKTOR NADZORU INWESTORSKIEGO:
[Imię Nazwisko, nr uprawnień]

PROJEKTANT (jeśli uczestniczy):
[Imię Nazwisko, nr uprawnień, rodzaj]
```

### Sekcja 2 — Przedmiot odbioru

```markdown
Przedmiot odbioru:
[Szczegółowy opis zakresu robót — zgodnie z umową / harmonogramem]

Podstawa prawna:
- Umowa nr [numer] z dnia [data]
- Protokół wprowadzenia na teren budowy z dnia [data]
- Pozwolenie na budowę nr [numer] z dnia [data]
- Dokumentacja projektowa: [wykaz rysunków z rewizjami]

Zakres zrealizowanych robót:
1. [pozycja z kosztorysu / etapu]
2. [pozycja]
3. [pozycja]
```

### Sekcja 3 — Dokumenty złożone przez wykonawcę

```markdown
Wykonawca przedstawił:
☐ Dziennik budowy (wpisy do dnia odbioru)
☐ Dokumentację powykonawczą (dla odbioru końcowego)
☐ Protokoły odbiorów robót zanikających
☐ Certyfikaty i atesty wbudowanych materiałów (lista w załączniku)
☐ Protokoły prób i badań (szczelność instalacji, pomiary elektryczne itp.)
☐ Instrukcje obsługi i konserwacji (dla odbioru końcowego)
☐ Oświadczenie kierownika budowy o zgodności z projektem
☐ Deklaracje zgodności / etykiety CE wbudowanych wyrobów
☐ Rysunki powykonawcze z naniesionymi zmianami
☐ Protokoły odbiorów branżowych (elektryka, sanitarne, teletechniczne)

Uwagi do dokumentów: [___________________________]
```

### Sekcja 4 — Ocena jakości wykonania

```markdown
Komisja stwierdza, że roboty objęte protokołem:

☐ zostały wykonane zgodnie z:
  - dokumentacją projektową
  - warunkami umowy
  - obowiązującymi normami i przepisami
  - zasadami wiedzy technicznej

☐ zostały wykonane z następującymi odstępstwami (załącznik nr X):
  [opis odstępstw + decyzja — akceptacja / wymagają usunięcia]

Jakość wykonania robót oceniona jako:
☐ bardzo dobra  ☐ dobra  ☐ dostateczna  ☐ niedostateczna (wymaga poprawek)
```

### Sekcja 5 — Wady i usterki

```markdown
Stwierdzono następujące wady i usterki:

| Nr | Opis usterki | Lokalizacja | Termin usunięcia | Osoba odpowiedzialna |
|----|--------------|-------------|------------------|----------------------|
| 1  |              |             |                  |                      |
| 2  |              |             |                  |                      |

(jeśli brak — wpisać „Nie stwierdzono")
```

### Sekcja 6 — Wnioski komisji

```markdown
Na podstawie przeprowadzonych oględzin i analizy dokumentów komisja:

☐ dokonuje odbioru robót BEZ UWAG
☐ dokonuje odbioru robót Z UWAGAMI (lista usterek do usunięcia w terminie)
☐ ODMAWIA odbioru robót do czasu usunięcia wad istotnych

Okres gwarancji: [X] lat / miesięcy, licząc od dnia podpisania niniejszego protokołu.
Okres rękojmi: zgodnie z umową / kodeksem cywilnym.

Zabezpieczenie należytego wykonania umowy:
- Kwota zabezpieczenia: [X] PLN
- Zwolnienie: [warunki zwolnienia / termin]
```

### Sekcja 7 — Podpisy

```markdown
INWESTOR                   WYKONAWCA              INSPEKTOR NADZORU
________________           ________________       ________________
[Imię Nazwisko]           [Imię Nazwisko]        [Imię Nazwisko]
[Funkcja]                 [Kierownik budowy]     [Uprawnienia nr]
```

## Załączniki (standardowe)

1. Wykaz dokumentów złożonych przez wykonawcę
2. Lista stwierdzonych wad i usterek (jeśli są)
3. Protokół rozliczenia robót (jeśli odbiór końcowy)
4. Dokumentacja fotograficzna
5. Wykaz urządzeń i gwarancji producenckich

## Co pokazać w czacie

Krótko:
- Typ wygenerowanego protokołu
- Lista pól DO UZUPEŁNIENIA
- Przypomnienie o załącznikach
- Podkreślić że bez wyraźnej decyzji („odbiór" lub „odmowa") protokół nie jest skuteczny

## Antywzorce

- ❌ Nie oznaczaj robót jako „odebrane" bez wyraźnej decyzji komisji
- ❌ Nie dodawaj „akceptuję" bez wymienienia odstępstw — każde odstępstwo wymaga świadomej decyzji inwestora
- ❌ Nie pomijaj listy dokumentów wykonawcy — ich brak to częsta pułapka

## Lokalizacja zapisu

`projekty/<nazwa-projektu>/odbiory/protokol-<typ>-<YYYY-MM-DD>.md`
