# 5 konkretnych use-case'ów AI w codziennej pracy architekta

*Data: 2026-12-18*
*Autor: AEC Claude Starter contributors*

Branżowe dyskusje o AI zwykle kończą się na jednym z dwóch skrajności: „AI zastąpi architektów za 5 lat" albo „AI to zabawka dla studentów". Rzeczywistość jest nudniejsza i ciekawsza: AI oszczędza konkretne godziny na konkretnych zadaniach. Poniżej **5 use-case'ów, które działają dziś**, zweryfikowanych w praktyce biura architektonicznego.

## 1. Opisy techniczne do Projektu Budowlanego — oszczędność 3-4 godziny

**Problem:** Opis PB (PZT + PAB) to 30-50 stron tekstu. Pierwsza wersja — pisanie od zera — zajmuje architektowi 4-6 godzin. Nikt nie lubi tego robić, wszyscy odkładają na koniec, ostatecznie kompletacja wniosku się ślizga.

**Rozwiązanie:** Skill `/opis-pb-mini` generuje szkielet opisu z wszystkimi wymaganymi sekcjami zgodnie z Rozporządzeniem MR z 11 września 2020 r. — ty podajesz typ obiektu, powierzchnie i lokalizację, Claude uzupełnia strukturę. Potem **ty wypełniasz konkrety** (wymiary, materiały, parametry) — to miejsce, gdzie liczy się Twoja wiedza projektowa.

**Oszczędność:** z 4-6h do 1-1,5h. Opis gotowy w mniej czasu + lepiej ustrukturyzowany, bo skill pilnuje że nic nie zostało pominięte.

**Pułapka:** Claude napisze ładny opis także dla rzeczy, których nie zaprojektowałeś. Czytaj każdą sekcję — nie klikaj „akceptuję wszystko".

## 2. Lista kontrolna WT dla konkretnego typu budynku — oszczędność 1-2 godziny

**Problem:** Rozporządzenie o Warunkach Technicznych ma 300+ paragrafów. Tylko część dotyczy konkretnego Twojego projektu. Przejście przez wszystko to strata czasu, pominięcie czegoś to porażka.

**Rozwiązanie:** Skill `/wt-check` generuje listę kontrolną tylko tych paragrafów, które dotyczą Twojego typu obiektu (dom jednorodzinny ≠ hala przemysłowa ≠ biurowiec). Dostajesz tabelę: zagadnienie, §, co sprawdzić, miejsce na status (✓/✗/N/A).

**Oszczędność:** z 2-3h przeglądu WT do 30-45 minut.

**Ważne:** Skill generuje pytania, nie odpowiedzi. „Czy zachowano odległości od granicy?" — to Ty wiesz, bo zaprojektowałeś. Claude tylko przypomni że masz sprawdzić.

## 3. Pisma do urzędów — oszczędność 1-2 godziny na pismo

**Problem:** Odwołanie od decyzji, zażalenie na postanowienie, uzupełnienie wniosku na wezwanie. Każde z tych pism ma swoją formę, konkretne terminy KPA (14 dni / 7 dni / 21 dni), standardowe elementy. Pisanie od zera = szukanie w internecie, kopiowanie z wcześniejszych pism, strach że coś przeoczysz.

**Rozwiązanie:** Skill `/pismo-urzad` generuje szkielet pisma odpowiedni do typu (odwołanie, zażalenie, pismo przewodnie, wyjaśnienie, pismo interwencyjne) z prawidłowymi odwołaniami do artykułów KPA i miejscami do uzupełnienia treści merytorycznej.

**Oszczędność:** z 1,5-2h do 20-30 minut na pismo. Przy aktywnej korespondencji z urzędem (projekt duży, uzgodnienia skomplikowane) — tygodniowo oszczędza to 3-5 godzin.

**Pułapka:** Zarzuty w odwołaniu to Twoja robota. Claude nie wymyśli, które przepisy urząd naruszył — ale ułoży je potem w profesjonalny tekst.

## 4. Due diligence działki — zapobieganie kosztownym pomyłkom

**Problem:** Klient dzwoni: „kupujemy działkę, co o niej powiesz?". Masz 24 godziny na analizę. Jest MPZP, numer działki, cena. Żeby zrobić to porządnie trzeba sprawdzić 30+ punktów — z których połowę nowi architekci ignorują (strefa archeologiczna, mapy osuwisk, gazociąg przez działkę, służebność przesyłu).

**Rozwiązanie:** Skill `/dzialka-analiza` generuje systematyczną listę kontrolną w 10 kategoriach: stan prawny, planistyczny, Geoportal, dojazd, uzbrojenie, grunty, ograniczenia, sąsiedztwo, ekonomia, czas. Każdy punkt — co sprawdzić i gdzie.

**Oszczędność:** z 3-4h chaotycznego sprawdzania do 1,5h systematycznego przejścia przez listę.

**Dodatkowy benefit:** Klient widzi profesjonalny raport zamiast rozmowy przez telefon — szansa że zapłaci za pełne due diligence rośnie.

## 5. Estymacja kosztów inwestycji dla rozmów z klientem — oszczędność nerwów

**Problem:** Klient na pierwszym spotkaniu: „ile to będzie kosztować?". Jeśli powiesz dokładnie — i inflacja/wykonawca/standard zrobią swoje — klient wróci z pretensjami. Jeśli odpowiesz ogólnie — klient poszuka innego projektanta, który „coś mu wreszcie powie".

**Rozwiązanie:** Skill `/koszt-estymacja` daje tabelę z grupami kosztów (fundamenty 10%, SSO 20%, instalacje 15%, wykończenie 15% itp.) z szerokimi widełkami (±30%) na standard. Sumaryczne widełki + średnia PLN/m² PUM. Z zastrzeżeniem że to nie jest kosztorys inwestorski.

**Korzyść:** Klient dostaje konkret („dom 180 m² PUM standard średni to 1 100 - 1 400 tys. PLN"), ty masz asekurację widełkami, nikt nie jest zaskoczony.

**Pułapka:** Nie używaj tego do przetargów publicznych. Tam kosztorys inwestorski zrobiony jest po PT przez osobę z uprawnieniami, metodą obmiarów.

## Czego AI nie zrobi za architekta

- **Nie zaprojektuje budynku** — generatory layoutów to zabawki, nie narzędzia projektowe. Decyzje kompozycyjne, funkcjonalne, kontekstowe to Twoja praca.
- **Nie uzgodni z konserwatorem / rzeczoznawcą / gestorem** — to relacja ludzka, negocjacje, rozumienie lokalnej specyfiki
- **Nie podpisze projektu** — uprawnienia, odpowiedzialność, pieczątka — człowiek
- **Nie zdobędzie Ci klienta** — to inny obszar (marketing, networking), na który AI jest pomocnicze ale nie wystarczające

## Suma oszczędności w tygodniu

Przy założeniu typowego tygodnia projektanta:
- 1 projekt na etapie PB: oszczędność 4-5h (opisy + WT)
- 2-3 pisma urzędowe: oszczędność 3-4h
- 1 analiza działki dla potencjalnego klienta: 1-2h
- Estymacje dla rozmów: 1h

**Razem: 9-12 godzin tygodniowo.** To ponad dzień pracy. Co z nim zrobisz — Twoja decyzja. Więcej projektów, więcej czasu na koncepcje, mniej nadgodzin, wyższa marża.

## Jak zacząć

1. Zainstaluj Claude Code
2. Sklonuj [AEC Claude Starter](../..)
3. Przerób jeden real projekt z pomocą skilli
4. Policz oszczędność

Tydzień do tygodnia, miesiąc do miesiąca — to nie jest rewolucja, to jest kumulacja. Architekci, którzy wdrożą to pierwsi, będą mieli przewagę. Nie dlatego że „AI im pomaga" — dlatego że **spędzą czas na projektowaniu zamiast na dokumentacji**.
