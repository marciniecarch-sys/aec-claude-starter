---
name: pismo-urzad
description: Generuje szkielet pisma do organu administracji publicznej (urząd gminy, starostwo, nadzór budowlany, konserwator) — pismo przewodnie, odwołanie, zażalenie, uzupełnienie wniosku, pismo o wyjaśnienia. Używaj gdy użytkownik chce napisać pismo do urzędu w sprawie projektu budowlanego, decyzji, postanowienia. Triggery — "pismo do urzędu", "odwołanie od decyzji", "uzupełnienie wniosku", "pismo przewodnie", "/pismo-urzad".
---

# Skill: /pismo-urzad

## Cel

Wygenerować profesjonalny szkielet pisma urzędowego w sprawie projektu budowlanego. Użytkownik uzupełnia dane sprawy, podpisuje i wysyła. Skill dba o strukturę, nagłówki, tytuł, rygor pisma.

## Co użytkownik musi podać

- Typ pisma:
  - `przewodnie` — pismo przewodnie do wniosku o pozwolenie na budowę / zgłoszenia
  - `odwołanie` — odwołanie od decyzji administracyjnej do organu II instancji
  - `zażalenie` — zażalenie na postanowienie
  - `uzupełnienie` — uzupełnienie wniosku na wezwanie urzędu
  - `wyjaśnienie` — pismo z wyjaśnieniami do uwag urzędu
  - `interwencyjne` — pismo interwencyjne / przyspieszające
- Dane sprawy:
  - Nazwa i adres organu
  - Numer sprawy (znak)
  - Data decyzji/wezwania/postanowienia (jeśli dotyczy)
  - Dane wnioskodawcy (DO UZUPEŁNIENIA)
  - Dane inwestora (DO UZUPEŁNIENIA jeśli inne niż wnioskodawca)
  - Adres inwestycji
  - Krótki opis sprawy

## Szablon pisma — struktura

```markdown
                                                                   [Miejscowość, DD.MM.YYYY]

[Imię i nazwisko / nazwa wnioskodawcy]
[Adres korespondencyjny]
[Telefon, e-mail]

                                                    [Nazwa organu]
                                                    [Adres organu]

Znak sprawy: [NUMER SPRAWY]
Dotyczy: [przedmiot sprawy — krótko]

# [TYTUŁ PISMA zależny od typu]

(treść pisma)

Z poważaniem,

                                                    [podpis]
                                                    [Imię i nazwisko]
                                                    [Tytuł zawodowy jeśli dotyczy]

Załączniki:
1. ...
2. ...
```

## Zawartość merytoryczna per typ pisma

### Pismo przewodnie do wniosku

- Przedstawienie się
- Informacja o składanym wniosku (co, data, znak)
- Lista załączników
- Prośba o rozpatrzenie

### Odwołanie

- Powołanie się na konkretną decyzję (znak, data, organ)
- Wskazanie strony odwołującej się (interes prawny)
- Zarzuty do decyzji (naruszenie przepisu / błąd w ustaleniach / błąd proceduralny)
- Uzasadnienie zarzutów
- Żądanie (uchylenie decyzji / zmiana decyzji / przekazanie do ponownego rozpatrzenia)
- Powołanie się na art. 127-128 KPA
- Termin na odwołanie — 14 dni od doręczenia decyzji

### Zażalenie

- Powołanie się na konkretne postanowienie
- Zarzuty
- Uzasadnienie
- Żądanie
- Powołanie się na art. 141-142 KPA
- Termin — 7 dni od doręczenia

### Uzupełnienie wniosku

- Nawiązanie do wezwania (data, znak)
- Lista uzupełnionych dokumentów (po kolei, zgodnie z wezwaniem)
- Deklaracja kompletności wniosku po uzupełnieniu

### Wyjaśnienie

- Nawiązanie do uwag urzędu (konkretny punkt wezwania)
- Dla każdej uwagi: wyjaśnienie merytoryczne + odniesienie do odpowiedniego miejsca w projekcie

### Pismo interwencyjne / przyspieszające

- Przypomnienie o złożonym wniosku (data, znak)
- Wskazanie terminu ustawowego (art. 35 KPA — 1 miesiąc / 2 miesiące sprawy skomplikowane)
- Uprzejma prośba o przyspieszenie / informację o stanie sprawy
- Powołanie się na art. 36-37 KPA (przewlekłość / bezczynność)

## Format wyjścia

Dokument markdown gotowy do kopiowania do Worda / konwersji do PDF. Polskie znaki, standardowe marginesy (2,5 cm), font Arial/Calibri 11 pt, interlinia 1,15.

## Co pokazać w czacie

Krótko:
- Typ wygenerowanego pisma
- Lista pól do uzupełnienia (DO UZUPEŁNIENIA)
- Termin na wniesienie (jeśli dotyczy — odwołanie 14 dni, zażalenie 7 dni)
- Przypomnienie: wysyłka listem poleconym za zwrotnym potwierdzeniem odbioru lub przez ePUAP

## Antywzorce

- ❌ Nie wymyślaj treści zarzutów do decyzji — zapytaj użytkownika na jakie konkretnie przepisy / błędy się powołuje
- ❌ Nie dodawaj gróźb („zgłoszę do prokuratury", „pozwę"), chyba że użytkownik wyraźnie tego chce
- ❌ Nie podpisuj pisma — zostaw puste pole + sugestię tytułu zawodowego
- ❌ Nie opuszczaj znaku sprawy — to kluczowe dla urzędu

## Ważne terminy KPA

| Pismo | Termin |
|---|---|
| Odwołanie od decyzji | 14 dni od doręczenia |
| Zażalenie na postanowienie | 7 dni od doręczenia |
| Uzupełnienie wniosku | zgodnie z wezwaniem (zwykle 7-14 dni) |
| Milcząca zgoda (zgłoszenie) | 21 dni od złożenia (budowa) |
| Decyzja pozwolenia na budowę | 65 dni od złożenia kompletnego wniosku |

## Lokalizacja zapisu

`projekty/<nazwa-projektu>/korespondencja/pismo-<typ>-<YYYY-MM-DD>.md`
