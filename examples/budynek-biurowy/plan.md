# Plan projektu: Budynek biurowy ANONIM-002

## Milestones

| M# | Milestone | Deadline | Status | Zależności |
|----|-----------|----------|--------|------------|
| M0 | Umowa + EIR od klienta | T+0 | ☐ | — |
| M1 | BEP (BIM Execution Plan) zatwierdzony | T+2 tyg | ☐ | M0 |
| M2 | Analiza działki + warunki przyłączeniowe | T+3 tyg | ☐ | M0 |
| M3 | Koncepcja 2 warianty | T+6 tyg | ☐ | M2 |
| M4 | Akceptacja koncepcji | T+7 tyg | ☐ | M3 |
| M5 | Model BIM LOD 200 (koncepcyjny) | T+9 tyg | ☐ | M4 |
| M6 | Projekty branżowe start (kontrakty) | T+10 tyg | ☐ | M5 |
| M7 | Koordynacja międzybranżowa — clash #1 | T+12 tyg | ☐ | M6 |
| M8 | Koordynacja międzybranżowa — clash #2 | T+14 tyg | ☐ | M7 |
| M9 | Rysunki PB + opisy | T+16 tyg | ☐ | M8 |
| M10 | Operaty towarzyszące (ppoż, akustyka) | T+17 tyg | ☐ | M8 |
| M11 | Uzgodnienia (rzeczoznawcy, gestorzy, WUOZ) | T+18 tyg | ☐ | M9+M10 |
| M12 | Kompletacja + złożenie wniosku PnB | T+20 tyg | ☐ | M11 |
| M13 | Pozwolenie prawomocne | T+28 tyg | ☐ | M12 + 65 dni |
| M14 | Dokumentacja przetargowa | T+32 tyg | ☐ | M13 |

## Zadania bieżącego tygodnia (przykład T+1 tyg)

- [ ] Analiza EIR od klienta — wymagania informacyjne
- [ ] Draft BEP — struktura CDE (`/iso19650-cde`)
- [ ] Walidacja nazewnictwa z poprzedniego projektu (`/bim-nazewnictwo`) do adaptacji
- [ ] Spotkanie startowe zespołu projektowego — ustalenie TIDP
- [ ] Pobranie wypisu z MPZP + mapy do celów projektowych
- [ ] Wysłanie zapytań do gestorów sieci:
  - [ ] Wodociągi (zapotrzebowanie ~ 15 m³/dobę)
  - [ ] Kanalizacja sanitarna
  - [ ] Energia elektryczna (moc 150-250 kW)
  - [ ] Teletechnika / światłowód

## Backlog

- Model architektury LOD 200 → 300 (po koordynacji)
- Modele branżowe (konstrukcja, sanitarna, elektryczna, wentylacja)
- Operat ppoż. (zlecenie u rzeczoznawcy)
- Operat akustyczny (szczególnie dla stref biurowych)
- Raport o oddziaływaniu na środowisko (sprawdzić czy wymagany — art. 59 ustawy OOŚ)
- Projekt zieleni (jeśli dachy zielone / zieleń urbanistyczna)
- Pismo przewodnie do wniosku (`/pismo-urzad`)
- Uzgodnienie z WUOZ (jeśli strefa ochrony konserwatorskiej)
- Uzgodnienie zjazdu (jeśli droga powiatowa/wojewódzka)

## Blokery (przykładowe, dla rzeczywistego projektu)

- EIR od klienta — brak odpowiedzi od tygodnia → eskalacja do PM klienta
- Decyzja o źródle ciepła (sieć ciepłownicza vs pompy ciepła) — czeka na analizę LCC

## Zespół i odpowiedzialności

| Rola | Osoba | Biuro | Uprawnienia |
|------|-------|-------|-------------|
| Lead designer (architekt) | [DO UZUPEŁNIENIA] | [DO UZUPEŁNIENIA] | [NR UPRAWNIEŃ] |
| BIM Manager | [DO UZUPEŁNIENIA] | [DO UZUPEŁNIENIA] | — |
| Konstruktor | [DO UZUPEŁNIENIA] | [DO UZUPEŁNIENIA] | [NR UPRAWNIEŃ] |
| Instalacje sanitarne | [DO UZUPEŁNIENIA] | [DO UZUPEŁNIENIA] | [NR UPRAWNIEŃ] |
| Instalacje elektryczne | [DO UZUPEŁNIENIA] | [DO UZUPEŁNIENIA] | [NR UPRAWNIEŃ] |
| Wentylacja / klimatyzacja | [DO UZUPEŁNIENIA] | [DO UZUPEŁNIENIA] | [NR UPRAWNIEŃ] |
| Teletechnika | [DO UZUPEŁNIENIA] | [DO UZUPEŁNIENIA] | [NR UPRAWNIEŃ] |
| Rzeczoznawca ppoż. | [DO UZUPEŁNIENIA] | — | — |

## Wersje historyczne

- v1 (2026-12-18) — plan początkowy
