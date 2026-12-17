---
name: iso19650-cde
description: Pomaga zaprojektować i uruchomić Common Data Environment (CDE) zgodne z PN-EN ISO 19650 — strukturę folderów, statusy, uprawnienia, workflow. Używaj gdy BIM manager startuje nowy projekt BIM, migruje do ISO 19650, lub potrzebuje szablonu CDE. Triggery — "cde", "common data environment", "iso 19650 setup", "struktura BIM", "/iso19650-cde".
---

# Skill: /iso19650-cde

## Cel

Pomóc BIM managerowi lub koordynatorowi wdrożyć strukturę Common Data Environment (CDE) zgodną z PN-EN ISO 19650-2. CDE to jednolite środowisko wymiany informacji dla całego zespołu projektowego — nie konkretny produkt (BIM 360, Revizto, Trimble Connect to jedynie platformy), ale strukturalna zasada pracy.

## Co użytkownik musi podać

- Nazwa projektu + kod (3-5 znaków)
- Lista uczestników (biura + role):
  - Lead designer / projektant wiodący
  - Projektanci branżowi (architektura, konstrukcja, sanitarna, elektryczna, …)
  - Inwestor / klient
  - Generalny wykonawca (jeśli faza realizacji)
  - BIM manager / koordynator informacji
- Platforma CDE (jeśli znana) — używa tylko dla rekomendacji ustawień, nie do konfiguracji
- Faza projektu (koncepcja / PB / PW / realizacja / FM)

## Strefy CDE wg ISO 19650

CDE dzieli informacje na 4 strefy, każda z własnym workflow zatwierdzeń:

### Strefa 1 — WORK IN PROGRESS (WIP)

- **Cel:** aktywna praca zespołu projektowego
- **Widoczność:** tylko w obrębie zespołu-twórcy (np. zespół architekta nie widzi WIP-u konstruktora)
- **Status pliku:** `S0` — informacja początkowa (w ISO 19650: Suitability Code)
- **Przykłady:** modele w trakcie modelowania, rysunki przed sprawdzeniem

### Strefa 2 — SHARED

- **Cel:** współdzielenie z innymi zespołami do koordynacji
- **Widoczność:** cały zespół projektowy (ale NIE klient/GW przed akceptacją)
- **Statusy pliku:**
  - `S1` — do koordynacji
  - `S2` — do informacji
  - `S3` — do komentarzy
  - `S4` — do zatwierdzenia przez klienta
- **Procedura:** plik przechodzi z WIP → SHARED po wewnętrznym Quality Check (QC)

### Strefa 3 — PUBLISHED

- **Cel:** zatwierdzone, oficjalne informacje — używane do budowy, odbioru, przekazania
- **Widoczność:** wszyscy upoważnieni (klient, GW, nadzór)
- **Statusy pliku:**
  - `A1` — zatwierdzone do budowy
  - `A2` — zatwierdzone do użytkowania
  - `B1` — częściowo zatwierdzone (do dalszego działania)
- **Procedura:** plik przechodzi z SHARED → PUBLISHED po formalnym zatwierdzeniu klienta/inwestora

### Strefa 4 — ARCHIVE

- **Cel:** historia projektu — pliki zastąpione, nieaktualne wersje
- **Widoczność:** tylko do odczytu, dla audytu / historii
- **Procedura:** przy publikacji nowej wersji — stara idzie do ARCHIVE

## Struktura folderów (przykład)

```text
PROJEKT-KOD/
├── 01-WIP/
│   ├── A-Architektura/     (tylko zespół arch.)
│   ├── S-Konstrukcja/      (tylko zespół konstr.)
│   ├── M-Sanitarna/
│   ├── E-Elektryczna/
│   └── X-BIM-koordynacja/
│
├── 02-SHARED/
│   ├── Models/             (modele IFC per branża)
│   ├── Drawings/           (rysunki PDF do koordynacji)
│   ├── Specifications/
│   └── Clash-reports/
│
├── 03-PUBLISHED/
│   ├── PB/                 (Projekt Budowlany zatwierdzony)
│   ├── PW/                 (Projekt Wykonawczy zatwierdzony)
│   ├── REALIZACJA/         (dokumenty do wbudowania)
│   └── POWYKONAWCZA/       (dokumentacja powykonawcza)
│
└── 04-ARCHIVE/
    ├── 2026-Q1/
    ├── 2026-Q2/
    └── ...
```

## Nazewnictwo plików

Zgodnie ze skillem `/bim-nazewnictwo`:

```text
<PROJEKT>-<ORIGINATOR>-<VOLUME>-<LEVEL>-<TYPE>-<ROLE>-<NUMBER>_<STATUS>_<REV>.<ext>
```

Przykład: `WAR01-ABC-01-00-DR-A-1001_S2_P01.pdf`
(rev `P01` = wersja preliminary 1, `P02` preliminary 2, `C01` = contract 1)

## Uprawnienia — macierz dostępu (RACI)

| Zespół | WIP | SHARED | PUBLISHED | ARCHIVE |
|---|---|---|---|---|
| Lead designer | R/W (swój) | R/W (swój) + R (cudze) | R/W (publikuje) | R |
| Projektant branżowy | R/W (swoja branża) | R/W (swoja) + R (inne) | R | R |
| BIM manager | R | R/W | R/W | R/W |
| Inwestor | — | R (po S4) | R/W (zatwierdza) | R |
| GW / Kierownik budowy | — | R (A1/A2) | R | R |

R = read, W = write

## Workflow zatwierdzania (Information Delivery Workflow)

1. Projektant pracuje w `WIP`
2. Po QC zespołu → plik do `SHARED` ze statusem `S1/S2/S3/S4`
3. Koordynacja międzybranżowa → komentarze, poprawki
4. Po akceptacji wewnętrznej → zgłoszenie do klienta ze statusem `S4`
5. Klient zatwierdza → BIM manager publikuje w `PUBLISHED` ze statusem `A1/A2`
6. Poprzednia wersja → `ARCHIVE`

## BEP (BIM Execution Plan) — checklist minimum

- Cele informacyjne projektu (OIR, AIR, EIR, PIR)
- Zakres modeli (LOD/LOI per branża, per faza)
- Kryteria wymiany informacji
- Harmonogram dostaw informacji (TIDP → MIDP)
- Struktura CDE (jak wyżej)
- Konwencja nazewnictwa (jak wyżej)
- Oprogramowanie i formaty (IFC, BCF, RVT)
- Odpowiedzialność (kto, za co, kiedy)
- Procedury koordynacji (clash detection — kto, kiedy, jak)
- QA/QC (kto weryfikuje modele przed publikacją)

## Co pokazać w czacie

Krótko:
- Liczba stref (4), statusów plików (≥7), ról w macierzy
- Czy platforma wybrana obsługuje workflow S1-S4 → A1-A2 (większość nowoczesnych tak, ale sprawdź)
- Rekomendacja: zrób 15-minutowe szkolenie zespołu zanim zaczniecie pracować

## Antywzorce

- ❌ Nie kopiuj statusów ISO 19650 bez zrozumienia — `S1` to nie „draft", tylko „suitable for coordination"
- ❌ Nie dawaj klientowi/GW dostępu do `WIP` — to łamie zasadę ochrony pracy twórczej i blokuje swobodę iteracji
- ❌ Nie publikuj plików bez numeru rewizji — rewizja jest kluczowa dla śladu zmian

## Lokalizacja zapisu

Generuj do: `projekty/<kod>/BEP/cde-setup-<YYYY-MM-DD>.md`
