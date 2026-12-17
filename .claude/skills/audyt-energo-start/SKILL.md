---
name: audyt-energo-start
description: Zbiera i strukturyzuje dane wejściowe potrzebne do audytu energetycznego budynku lub świadectwa charakterystyki energetycznej. Używaj gdy użytkownik zaczyna audyt energetyczny i chce listę danych do zebrania od inwestora. Triggery — "audyt energetyczny", "charakterystyka energetyczna", "dane do audytu", "/audyt-energo-start".
---

# Skill: /audyt-energo-start

## Cel

Wygenerować strukturę danych wejściowych dla audytu energetycznego budynku istniejącego lub świadectwa charakterystyki energetycznej budynku projektowanego. Lista służy do zebrania informacji od inwestora/właściciela w sposób uporządkowany.

**UWAGA:** Audyt energetyczny wykonuje osoba z uprawnieniami audytora. Ten skill nie wykonuje obliczeń — pomaga zebrać dane wejściowe.

## Co użytkownik musi podać

- Typ obiektu (dom jednorodzinny / wielorodzinny / usługowy / biurowy)
- Czy budynek istniejący (audyt) czy projektowany (świadectwo)
- Czy audyt pod termomodernizację (potrzeba wariantów)

## Struktura danych do zebrania

### A. Dane ogólne budynku

- Adres
- Rok budowy (projektowy)
- Ostatnia modernizacja termiczna (rok, zakres)
- Liczba kondygnacji
- Powierzchnia użytkowa ogrzewana
- Kubatura ogrzewana
- Typ konstrukcji (murowana / szkieletowa / mieszana)
- Dokumentacja techniczna dostępna (TAK/NIE — jeśli TAK, załącznik)

### B. Przegrody budowlane (dla każdej)

Dla ścian zewnętrznych, dachu, stropu nad piwnicą/nad gruntem, podłogi na gruncie:

- Materiały warstwowo (od wewnątrz)
- Grubość warstw
- Współczynnik przewodzenia cieplnego λ (jeśli znany)
- Rok wykonania warstwy ociepleniowej (jeśli dociepliony)
- Stan techniczny (dobry / średni / zły / wymaga wymiany)

### C. Stolarka okienna i drzwiowa

- Liczba okien
- Rodzaj (drewniane / PVC / aluminiowe)
- Pakiet szybowy (pojedyncze / zespolone / 2-szybowe / 3-szybowe)
- Współczynnik U (jeśli znany, lub szacowany po roku produkcji)
- Powierzchnia sumaryczna (m²)
- Drzwi zewnętrzne — U, powierzchnia, rodzaj

### D. System ogrzewania

- Źródło ciepła (kocioł gazowy / olejowy / węglowy / biomasa / pompa ciepła / sieć ciepłownicza / elektryczne)
- Moc źródła (kW)
- Rok produkcji źródła
- Sprawność znamionowa (% lub COP)
- Rodzaj instalacji (grzejniki / ogrzewanie podłogowe / mieszane)
- Regulacja (termostaty pomieszczeniowe, zawory termostatyczne)
- Kominek / piec dodatkowy

### E. Ciepła woda użytkowa (CWU)

- Źródło (ten sam kocioł / osobny podgrzewacz / zasobnik / solar / pompa ciepła powietrze-woda)
- Pojemność zasobnika
- Instalacja cyrkulacyjna (TAK/NIE — jeśli TAK, czas pracy)

### F. Wentylacja

- Grawitacyjna / mechaniczna wywiewna / mechaniczna nawiewno-wywiewna z rekuperacją
- Sprawność rekuperatora (%)
- Krotność wymiany powietrza (1/h)

### G. Chłodzenie

- Klimatyzacja (TAK/NIE)
- Moc chłodnicza (kW)
- COP / SEER

### H. Oświetlenie (dla obiektów usługowych/biurowych)

- Typ opraw (żarowe / świetlówkowe / LED)
- Łączna moc zainstalowana (W)
- System sterowania (manualny / automatyczny)

### I. Odnawialne źródła energii

- Fotowoltaika (moc, kierunek, kąt, rok instalacji)
- Solar termiczny (powierzchnia, kierunek, kąt)
- Pompa ciepła (jeśli nie w sekcji D)
- Inne OZE

### J. Zużycie energii (dla audytu — rzeczywiste dane)

- Rachunki z ostatnich 3 lat (gaz, prąd, węgiel, drewno — faktyczne jednostki)
- Zużycie wody

## Wariantowanie (dla audytu termomodernizacyjnego)

Dla każdej przegrody / systemu — co można ulepszyć:

| Element | Wariant 1 (minimalny) | Wariant 2 (optymalny) | Wariant 3 (max) |
|---|---|---|---|
| Ściany zew | docieplenie +10 cm | docieplenie +15 cm | docieplenie +20 cm z fasadą went. |
| Dach | docieplenie +15 cm | docieplenie +25 cm | docieplenie +30 cm + okna połaciowe |
| Okna | wymiana PVC 2-szyb | wymiana PVC 3-szyb | wymiana PCV 3-szyb energooszczędne |
| Źródło ciepła | wymiana kotła na kondensacyjny | pompa ciepła powietrze-woda | pompa ciepła gruntowa + PV |

## Format wyjścia

Dokument markdown z sekcjami A-J jako formularz do wypełnienia przez inwestora. Na końcu lista wariantów termomodernizacyjnych do dalszej analizy audytora.

## Co pokazać w czacie

Krótko:
- Liczba sekcji (10) + liczba pól do wypełnienia
- Przypomnienie — audyt wykonuje osoba z uprawnieniami audytora energetycznego
- Linki do ustaw/norm: Ustawa o charakterystyce energetycznej budynków (Dz.U. 2014), Rozporządzenie w sprawie metodologii (sprawdź aktualne na isap.sejm.gov.pl)

## Antywzorce

- ❌ Nie licz EP / wskaźników — to robi audytor w programie certyfikowanym (np. Arcadia BES, OZC, CERTO)
- ❌ Nie podpisuj audytu — wymagane uprawnienia + pieczęć audytora
- ❌ Nie wpisuj szacunków za użytkownika w polach, które wymagają wiedzy audytora

## Lokalizacja zapisu

`projekty/<nazwa-projektu>/audyt/dane-wejsciowe-<YYYY-MM-DD>.md`
