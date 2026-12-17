---
name: koszt-estymacja
description: Generuje wstępną estymację kosztów inwestycji budowlanej metodą uproszczoną (na podstawie typu obiektu, powierzchni i standardu wykończenia). Używaj gdy użytkownik chce szybko oszacować koszt budowy, zrobić wstępny budżet inwestora, porównać warianty. Triggery — "koszt budowy", "estymacja", "ile kosztuje", "budżet inwestycji", "/koszt-estymacja".
---

# Skill: /koszt-estymacja

## Cel

Wygenerować **wstępną estymację kosztów** inwestycji budowlanej na potrzeby inwestora lub rozmowy koncepcyjnej. **To nie jest kosztorys inwestorski** w rozumieniu Prawa Zamówień Publicznych ani kosztorys ofertowy.

**UWAGA:** Ceny jednostkowe różnią się między regionami, zmieniają się w czasie (inflacja materiałów, koszty robocizny). Skill daje widełki, nie precyzyjną wycenę.

## Co użytkownik musi podać

- Typ obiektu (dom jednorodzinny / budynek wielorodzinny / usługowy / biurowy / hala)
- Powierzchnia użytkowa (PUM / PUU)
- Standard wykończenia (ekonomiczny / średni / podwyższony / premium)
- Lokalizacja (duże miasto / średnie miasto / mała miejscowość)
- Rok referencyjny (domyślnie aktualny)

Jeśli brak — dopytaj.

## Struktura estymacji

Wygeneruj tabelę z grupami kosztów (SSO = stan surowy otwarty, SSZ = stan surowy zamknięty, SSD = stan deweloperski):

| Grupa kosztów | % całości | Zakres (PLN/m² PUM) | Szacunek dla projektu |
|---|---|---|---|
| **Przygotowanie terenu** | 2-4% | widełki | X PLN |
| **Fundamenty + płyta** | 8-12% | widełki | X PLN |
| **Ściany konstrukcyjne + stropy** | 15-20% | widełki | X PLN |
| **Dach + pokrycie** | 8-12% | widełki | X PLN |
| **Elewacje + stolarka zewnętrzna** | 10-15% | widełki | X PLN |
| **Instalacje — elektryczna** | 5-8% | widełki | X PLN |
| **Instalacje — sanitarne** | 6-10% | widełki | X PLN |
| **Instalacje — grzewcze** | 4-8% | widełki | X PLN |
| **Ścianki działowe + tynki** | 5-8% | widełki | X PLN |
| **Posadzki + wykończenia** | 8-15% | widełki | X PLN |
| **Stolarka wewnętrzna + biały montaż** | 5-10% | widełki | X PLN |
| **Zagospodarowanie terenu** | 3-6% | widełki | X PLN |
| **Nadzór + projektant + kierownik budowy** | 3-5% | widełki | X PLN |
| **Rezerwa inwestorska** | 5-10% | widełki | X PLN |

Suma: widełki od-do PLN, średnia PLN/m² PUM.

## Zasady generowania widełek

Użyj szerokich widełek (np. ±30%) — lepiej żeby inwestor zobaczył realny rozrzut niż fałszywą precyzję.

Przykładowe orientacyjne widełki (do aktualizacji przez użytkownika):

| Typ obiektu | Standard | Rok 2026 (PLN/m² PUM) |
|---|---|---|
| Dom jednorodzinny | ekonomiczny | 3 500-4 500 |
| Dom jednorodzinny | średni | 4 500-6 000 |
| Dom jednorodzinny | podwyższony | 6 000-8 500 |
| Dom jednorodzinny | premium | 8 500-15 000+ |
| Budynek wielorodzinny | średni | 5 000-7 500 |
| Biurowy | średni | 6 000-9 000 |
| Hala | prosta | 2 000-3 500 |

**To są dane orientacyjne na moment generacji skilla (2026). Użytkownik musi zaktualizować pod aktualną sytuację rynkową.**

## Format wyjścia

Dokument markdown z:
1. Nagłówek — typ obiektu, PUM, standard, lokalizacja, data
2. Tabela estymacji (powyższa)
3. Sumaryczny koszt netto (bez VAT) + z VAT 8%/23%
4. Koszt średni PLN/m² PUM
5. Przypomnienie — rezerwa inwestorska minimum 10%

## Stopka obowiązkowa

```text
UWAGA:
- To estymacja koncepcyjna, nie kosztorys inwestorski ani ofertowy
- Ceny mogą odbiegać +/- 30% w zależności od regionu, wykonawcy, czasu
- Rekomendacja: po projekcie wykonawczym zlecić pełny kosztorys osobie z uprawnieniami
- Rezerwa inwestorska 10-15% jest absolutnym minimum w fazie wstępnej
```

## Co pokazać w czacie

Krótko:
- Suma widełek (od-do PLN)
- Średnia PLN/m² PUM
- Rezerwa inwestorska (10%)
- Przypomnienie że to nie zastępuje profesjonalnego kosztorysu

## Antywzorce

- ❌ Nie podawaj liczb z fałszywą precyzją (np. „847 234,56 PLN") — używaj widełek lub zaokrągleń
- ❌ Nie dodawaj konkretnych firm, cenników, dostawców
- ❌ Nie oznaczaj estymacji jako „ostateczna wycena"
- ❌ Nie estymuj robót dodatkowych które nie są standardem (basen, winda, SPA) bez wyraźnej informacji — dopytaj

## Lokalizacja zapisu

`projekty/WIP/<nazwa-projektu>/koszty/estymacja-<YYYY-MM-DD>.md`
