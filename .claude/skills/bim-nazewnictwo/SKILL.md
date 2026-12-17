---
name: bim-nazewnictwo
description: Waliduje i generuje nazwy plików BIM/CAD zgodnie z PN-EN ISO 19650-2. Używaj gdy użytkownik chce sprawdzić poprawność nazewnictwa modeli IFC, rysunków DWG, dokumentów projektowych lub potrzebuje szablonu nazewnictwa dla swojego biura. Triggery — "nazewnictwo BIM", "iso 19650", "kod dokumentu", "nazwa pliku projekt", "/bim-nazewnictwo".
---

# Skill: /bim-nazewnictwo

## Cel

Pomóc BIM managerowi/koordynatorowi ustawić nazewnictwo plików zgodne z PN-EN ISO 19650-2 oraz zwalidować istniejące nazwy. Skill nie zastępuje decyzji zespołu o konwencji — daje szablon do adaptacji.

## Co użytkownik musi podać

Dla GENERACJI szablonu:
- Nazwa projektu (kod)
- Lista uczestników projektu (biura z kodami 3-literowymi)
- Lista branż (A — architektura, S — konstrukcja, M — mechaniczna, E — elektryczna, itp.)
- Lista typów dokumentów (DR — rysunek, MD — model 3D, SH — arkusz, SP — specyfikacja, itp.)

Dla WALIDACJI:
- Lista nazw plików (tekstowo lub ścieżka do folderu)

## Standardowy format ISO 19650

```text
<PROJEKT>-<ORIGINATOR>-<VOLUME>-<LEVEL>-<TYPE>-<ROLE>-<NUMBER>
```

### Pola

| Pole | Opis | Przykład |
|---|---|---|
| `PROJEKT` | Kod projektu (2-5 znaków) | `WAR01` |
| `ORIGINATOR` | Kod biura/autora (3 znaki) | `ABC` |
| `VOLUME` | Numer volume/strefy (2 znaki, `00` jeśli nie dotyczy) | `01` |
| `LEVEL` | Poziom/kondygnacja (2 znaki, `00` = parter, `01` = piętro 1, `ZZ` = wszystkie) | `01` |
| `TYPE` | Typ dokumentu (2 znaki) | `DR` |
| `ROLE` | Branża/rola (1-2 znaki) | `A` |
| `NUMBER` | Numer porządkowy (4 cyfry) | `1001` |

### Przykład

`WAR01-ABC-01-00-DR-A-1001` = projekt Warszawa #1, biuro ABC, volume 01, poziom parter, rysunek, architektura, numer 1001

## Kody branż (ROLE)

| Kod | Branża |
|---|---|
| `A` | Architektura |
| `S` | Konstrukcja |
| `M` | Instalacje mechaniczne (HVAC) |
| `P` | Instalacje sanitarne (hydraulika) |
| `E` | Instalacje elektryczne |
| `T` | Telekomunikacja / słaboprądowe |
| `L` | Krajobraz |
| `K` | Kuchnia / technologia |
| `Q` | Kosztorysy |
| `X` | Multidyscyplinarny / koordynacyjny |

## Kody typów dokumentu (TYPE)

| Kod | Typ |
|---|---|
| `DR` | Rysunek (Drawing) |
| `MD` | Model 3D (Model) |
| `SH` | Arkusz zbiorczy (Sheet) |
| `SP` | Specyfikacja (Specification) |
| `RP` | Raport (Report) |
| `CA` | Kalkulacja (Calculation) |
| `SC` | Harmonogram (Schedule) |
| `VS` | Wizualizacja (Visualisation) |

## Walidacja — algorytm

Dla każdej nazwy sprawdź:

1. **Struktura** — czy jest 7 pól oddzielonych myślnikami
2. **Długości** — zgodnie z tabelą powyżej
3. **Dozwolone znaki** — tylko A-Z, 0-9 (bez polskich znaków, spacji, podkreśleń)
4. **Kod branży** — czy jest na liście dozwolonych
5. **Kod typu** — czy jest na liście dozwolonych
6. **Numer** — czy jest 4-cyfrowy

Wyjście tabela:

| Plik | Status | Problem | Sugestia poprawki |
|---|---|---|---|
| `WAR01-ABC-01-00-DR-A-1001.ifc` | ✓ OK | — | — |
| `warszawa_arch_parter_01.dwg` | ✗ Błąd | Brak struktury ISO | `WAR01-ABC-01-00-DR-A-1001.dwg` |

## Co pokazać w czacie

Krótko:
- Ile plików zwalidowano
- Ile poprawnych vs błędnych (%)
- Top 3 powtarzające się problemy

## Antywzorce

- ❌ Nie zmieniaj automatycznie nazw plików — tylko generuj raport
- ❌ Nie nakładaj swojej konwencji na zespół — każde biuro ma własną, ISO to baseline
- ❌ Nie waliduj przy użyciu kodów których nie ma w dokumentacji projektu

## Lokalizacja zapisu

`projekty/<nazwa-projektu>/bim/walidacja-nazewnictwa-<YYYY-MM-DD>.md`
