---
name: opis-pb-mini
description: Generuje szkielet opisu technicznego do Projektu Budowlanego (PZT + PAB) zgodnie z Rozporządzeniem Ministra Rozwoju z 11 września 2020 r. Używaj gdy użytkownik chce napisać opis techniczny do PB, opis PZT, opis PAB, lub poprosi o szablon opisu projektowego. Triggery — "opis PB", "opis techniczny", "opis PZT", "opis PAB", "/opis-pb-mini".
---

# Skill: /opis-pb-mini

## Cel

Wygenerować **szkielet** opisu technicznego do Projektu Budowlanego, który architekt musi uzupełnić i podpisać. Nie zastępuje pracy projektanta — oszczędza czas na pisaniu struktury od zera.

## Co użytkownik musi podać

- Typ obiektu (budynek mieszkalny jednorodzinny / wielorodzinny / usługowy / biurowy / przemysłowy / inny)
- Powierzchnia użytkowa (PUM / PUU)
- Liczba kondygnacji nadziemnych + podziemnych
- Lokalizacja (gmina, obręb, nr działki)
- Czy jest MPZP czy WZ

Jeśli brak którejś informacji — dopytaj przed generacją.

## Struktura opisu PZT (Projekt Zagospodarowania Terenu)

Wygeneruj dokument markdown z sekcjami:

1. **Dane ogólne**
   - Inwestor (DO UZUPEŁNIENIA)
   - Adres inwestycji
   - Numer działki, obręb
   - Podstawa opracowania (MPZP nr … / decyzja WZ nr …)

2. **Stan istniejący**
   - Granice działki, sąsiedztwo, dojazd
   - Istniejące budynki (do rozbiórki / do zachowania)
   - Istniejące uzbrojenie terenu

3. **Projektowane zagospodarowanie**
   - Lokalizacja projektowanego obiektu
   - Komunikacja wewnętrzna (drogi, chodniki, miejsca postojowe — liczba i wymiary)
   - Zieleń (procent zieleni biologicznie czynnej)
   - Ogrodzenie, małą architekturę

4. **Uzbrojenie**
   - Woda (przyłącze, licznik)
   - Kanalizacja sanitarna / deszczowa
   - Energia elektryczna
   - Gaz (jeśli dotyczy)
   - Teletechnika

5. **Bilans terenu**
   - Powierzchnia działki
   - Powierzchnia zabudowy (m² + % działki)
   - Powierzchnia utwardzona
   - Powierzchnia biologicznie czynna (m² + %, minimum wg MPZP)

6. **Ochrona konserwatorska** (jeśli dotyczy)

7. **Informacja o obszarze oddziaływania obiektu**

## Struktura opisu PAB (Projekt Architektoniczno-Budowlany)

1. **Przeznaczenie i program użytkowy**
2. **Forma architektoniczna i funkcja** (opis bryły, kompozycja, nawiązanie do kontekstu)
3. **Układ przestrzenny** (opis parteru, pięter, poddasza, piwnicy)
4. **Rozwiązania konstrukcyjne** (fundamenty, ściany, stropy, dach — UZUPEŁNIA KONSTRUKTOR)
5. **Materiały wykończeniowe** (elewacje, pokrycie dachu, stolarka)
6. **Instalacje** — odwołanie do branżowych opracowań
7. **Charakterystyka energetyczna** (klasa energetyczna, EP, Uₘₐₓ dla przegród)
8. **Dostępność dla osób niepełnosprawnych** (zgodność z § 61 WT / § 298 WT)
9. **Warunki ochrony przeciwpożarowej** (kategoria ZL, klasa odporności ogniowej, drogi ewakuacyjne)
10. **Rozwiązania techniczne zapewniające dostępność osobom ze szczególnymi potrzebami**

## Format wyjścia

Markdown, polskie znaki, sekcje numerowane. Na końcu dokumentu:

```text
Opracował:
mgr inż. arch. [DO UZUPEŁNIENIA]
Uprawnienia budowlane nr [DO UZUPEŁNIENIA]
Członek [IZBA] nr [NUMER]
```

## Co wygenerować w czacie

Po utworzeniu pliku pokaż krótko (max 10 linii):

- Liczbę sekcji PZT + liczbę sekcji PAB
- Listę pól do uzupełnienia przez użytkownika (DO UZUPEŁNIENIA)
- Przypomnienie: dokument wymaga podpisu osoby z uprawnieniami

## Antywzorce

- ❌ Nie wymyślaj konkretnych wartości (wymiary, parametry, nazwy materiałów) — zostaw `[DO UZUPEŁNIENIA]`
- ❌ Nie cytuj konkretnych paragrafów WT bez weryfikacji — brzmienie się zmienia, aktualna wersja na isap.sejm.gov.pl
- ❌ Nie oznaczaj dokumentu jako „gotowy" — zawsze „SZKIC do uzupełnienia"
- ❌ Nie dodawaj numerów uprawnień, firmy, pieczęci — to pola osobowe

## Lokalizacja zapisu

Domyślnie: `projekty/WIP/<nazwa-projektu>/opisy/opis-pb-<YYYY-MM-DD>.md`

Jeśli użytkownik nie wskazał projektu — zapytaj gdzie zapisać.
