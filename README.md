# AEC Claude Starter — DEMO

[![DEMO](https://img.shields.io/badge/⚠️-DEMO%20%2F%20Showcase-red?style=for-the-badge)](README.md)
[![Status](https://img.shields.io/badge/status-starter--kit-orange?style=for-the-badge)](README.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Dla branży](https://img.shields.io/badge/branża-AEC-blue)](README.md)
[![Język](https://img.shields.io/badge/język-polski-red)](README.md)

> ## ⚠️ To jest DEMO — showcase, nie produkt
>
> **Repo publiczne, pokazowe**, demonstrujące jak może wyglądać starter kit dla branży AEC używającej [Claude Code](https://claude.com/claude-code). **NIE jest to gotowe narzędzie do produkcyjnego użycia.** Każdy dokument wygenerowany przez skille to **szkic** wymagający weryfikacji i podpisu osoby z uprawnieniami.
>
> **Dla kogo:**
> - 🎓 **Do nauki** — jak strukturyzować pracę z Claude Code w AEC
> - 🧪 **Do eksperymentowania** — fork, edycja, testowanie pomysłów
> - 📋 **Jako punkt startowy** — pod własny system (po adaptacji)
>
> **Nie dla kogo:**
> - ❌ **Do produkcji „z pudełka"** — wymaga dostosowania pod Twoje biuro / firmę
> - ❌ **Do podpisywania dokumentów bez weryfikacji** — AI generuje szkic, odpowiedzialność prawna = Twoja
> - ❌ **Jako jedyne źródło przepisów** — zawsze weryfikuj aktualne brzmienie na [isap.sejm.gov.pl](https://isap.sejm.gov.pl)

**Starter kit dla architektów, inżynierów i wykonawców używających Claude Code w codziennej pracy nad projektami budowlanymi.**

**To nie jest gotowy system produkcyjny.** To zestaw przykładowych skilli, asystentów, szablonów i gotowych referencji do zaadoptowania pod swoje biuro / firmę. Fork, dostosuj, rozbuduj.

> ⚠️ **Disclaimer prawny:** Wszystkie dokumenty generowane przez skille (opisy techniczne, pisma urzędowe, protokoły, estymacje kosztów, listy kontrolne WT) są **wstępnymi szkicami**. Każdy dokument musi być zweryfikowany i podpisany przez osobę z odpowiednimi uprawnieniami (architekt, inżynier, kierownik budowy, audytor). Autorzy nie ponoszą odpowiedzialności za błędy, nieaktualne przepisy ani straty wynikające z użycia. **Zawsze weryfikuj aktualne brzmienie przepisów na [isap.sejm.gov.pl](https://isap.sejm.gov.pl).**

---

## Spis treści

- [Dla kogo](#dla-kogo)
- [Co jest w środku](#co-jest-w-środku)
- [Szybki start (15 min)](QUICKSTART.md) — **tu zacznij**
- [Pełna instalacja](#pełna-instalacja)
- [Jak to działa — 5 scenariuszy z życia](#jak-to-działa)
- [Skille (10)](#skille-slash-commands)
- [Asystenci (3)](#asystenci)
- [Example projekty (2)](#example-projekty)
- [FAQ](#faq)
- [Dla kogo to NIE jest](#dla-kogo-to-nie-jest)
- [Rozszerzanie](#rozszerzanie)
- [Roadmap](#roadmap)
- [Kontrybucje](#kontrybucje)
- [Licencja](#licencja)

---

## Dla kogo

### Główne grupy docelowe

- 🧑‍🎨 **Architekci** — projektanci w biurach średniej/małej wielkości, freelancerzy
- 🏗️ **Generalni wykonawcy** — kierownicy budowy, inspektorzy nadzoru, kierownicy kontraktu
- 📐 **Inżynierowie** — konstruktorzy, instalatorzy, kosztorysanci
- 🏢 **BIM managerowie** — koordynatorzy BIM, information managers, zespoły projektowe wdrażające ISO 19650
- 💼 **Deweloperzy / inwestorzy** — analiza działek, wstępne budżety, pisma urzędowe

### Poziom umiejętności

- Nie musisz umieć programować
- Musisz umieć zainstalować Claude Code (5 min, dokumentacja Anthropic)
- Musisz rozumieć swoją branżę (AI nie zastąpi wiedzy projektowej)

---

## Co jest w środku

| Komponent | Ile | Co zawiera | Dla kogo |
|---|---:|---|---|
| **`CLAUDE.md`** | 1 | Manifest systemu — standardy pracy nad projektem | Wszyscy |
| **`.claude/skills/`** | 10 | Slash commands (`/opis-pb-mini`, `/wt-check`, ...) | Wszyscy |
| **`references/`** | 5 | Gotowe szablony (opisy PZT+PAB, 6 pism urzędowych, widełki kosztów 2026, protokół odbioru, § WT) | Wszyscy |
| **`asystenci/`** | 3 | Role AI z kontekstem (@AEC-Architect, @AEC-Contractor, @AEC-BIM-Manager) | Wg roli |
| **`examples/`** | 2 | Przykładowe projekty (dom jednorodzinny, budynek biurowy) | Template |
| **`docs/blog/`** | 3 | Wpisy edukacyjne (jak zacząć, 5 use-case'ów, BIM+AI) | Nauka |

**Razem:** 1 manifest + 10 skilli + 5 referencji + 3 asystentów + 2 example'y + 3 blogi + strona docs.

---

## Pełna instalacja

### 1. Zainstaluj Claude Code

Zgodnie z [oficjalną dokumentacją Anthropic](https://docs.claude.com/en/docs/claude-code). Wymaga:
- Konta Anthropic (Claude Pro lub wyższej subskrypcji) lub klucza API
- Node.js (do uruchomienia CLI) albo rozszerzenia do VS Code / JetBrains

### 2. Sklonuj repo

```bash
git clone https://github.com/marciniecarch-sys/aec-claude-starter.git
cd aec-claude-starter
```

### 3. Skopiuj konfigurację

```bash
cp .claude/settings.example.json .claude/settings.json
```

Edytuj `.claude/settings.json`:
- `model` — zostaw `claude-opus-4-7` albo zmień na preferowany
- `permissions.allow/deny` — dostosuj do swoich workflow
- `env` — ustaw zmienne środowiskowe jeśli potrzebujesz

### 4. Uruchom Claude Code w folderze projektu

```bash
claude
```

Skille i asystenci dostępni automatycznie. Wpisz `/` żeby zobaczyć listę slash commands.

### 5. Przetestuj

Spróbuj:
```text
/dzialka-analiza
```

lub:

```text
@AEC-Architect Cześć, zaczynamy nowy projekt domu jednorodzinnego.
```

---

## Jak to działa

### Scenariusz 1: Nowy projekt — pierwszy dzień

**Sytuacja:** Masz nowego klienta, działka w Łodzi, projekt domu jednorodzinnego 180 m² PUM.

```text
Ty: @AEC-Architect Zaczynam nowy projekt — dom jednorodzinny,
    Łódź, dz. 123/4, MPZP MN2. Pomóż ogarnąć pierwszy tydzień.

Claude: [zada 5 pytań kluczowych — typ obiektu, lokalizacja, MPZP/WZ, 
         faza, deadline]
        [utworzy strukturę folderów projektu w WIP/]
        [zaproponuje pierwsze 3 zadania tygodnia]
        [uruchomi /dzialka-analiza z 50-punktowym checklistem]
```

**Oszczędność:** z 2-3h chaotycznego startu do 30 min uporządkowanego planu.

### Scenariusz 2: Opis techniczny do PB

**Sytuacja:** Projekt gotowy, trzeba napisać opis techniczny PZT + PAB.

```text
Ty: /opis-pb-mini

Claude: [zada o typ obiektu, powierzchnie, lokalizację]
        [wczyta referencje struktura-pzt.md + struktura-pab.md]
        [wygeneruje ~30 stron szkieletu z sekcjami 1-13]
        [oznaczy wszystkie pola [DO UZUPEŁNIENIA]]
        [zapisze do projekty/<kod>/opisy/opis-pb-YYYY-MM-DD.md]
```

**Oszczędność:** z 4-6h pisania od zera do 1-1,5h uzupełnienia konkretów.

### Scenariusz 3: Pismo do urzędu — odwołanie

**Sytuacja:** Urząd odrzucił wniosek PnB, trzeba odwołać w 14 dni.

```text
Ty: /pismo-urzad typ odwołanie

Claude: [zada o numer decyzji, datę doręczenia, zarzuty]
        [wczyta references/szablony-6-typow.md]
        [wygeneruje pismo z prawidłowymi odwołaniami do art. 127-128 KPA]
        [przypomni termin 14 dni + listem poleconym]
        [zapisze do projekty/<kod>/korespondencja/odwolanie-YYYY-MM-DD.md]
```

**Oszczędność:** z 1,5-2h na pismo do 20-30 min.

### Scenariusz 4: Estymacja kosztów dla klienta

**Sytuacja:** Klient pyta „ile kosztuje dom 200 m² w Łodzi, standard średni?".

```text
Ty: /koszt-estymacja

Claude: [zada o typ, pow., standard, lokalizację]
        [wczyta references/widelki-koszt-2026.md]
        [zastosuje mnożnik regionalny dla Łodzi (ok. 1,10)]
        [wygeneruje tabelę z 14 grupami kosztów + widełki]
        [doda rezerwę inwestorską 10%]
        [zaprezentuje w formacie do rozmowy z klientem]
```

**Wynik:** Prezentacja „950 000 - 1 250 000 PLN netto, średnia 5 500 PLN/m²" zamiast „nie wiem, zależy".

### Scenariusz 5: Dzień na budowie (kierownik budowy)

**Sytuacja:** Jutro betonowanie stropu.

```text
Ty: @AEC-Contractor Jutro betonowanie stropu nad parterem, 
    co dziś przygotować?

Claude: [przedstawi checklist dnia przed odbiorem robót zanikających]
        [wygeneruje wpis do dziennika — typ odbiór-robót-zanikających]
        [przypomni o zgłoszeniu do IN min. 2 dni wcześniej]
        [zaproponuje listę BHP dla betonowania]
        [zapisze do projekty/<kod>/dziennik/]
```

**Oszczędność:** z 45 min myślenia „co trzeba" do 10 min odhaczenia listy.

---

## Skille (slash commands)

| Slash | Co robi | Referencje | Dla kogo |
|---|---|---|---|
| `/opis-pb-mini` | Szkielet opisu technicznego PB (PZT + PAB) | `struktura-pzt.md`, `struktura-pab.md` | Architekci |
| `/wt-check` | Lista kontrolna zgodności z WT per typ obiektu | `paragrafy-WT.md` | Architekci, projektanci |
| `/koszt-estymacja` | Wstępna estymacja kosztów | `widelki-koszt-2026.md` | Kosztorysanci, GW, inwestorzy |
| `/bim-nazewnictwo` | Walidator nazewnictwa plików ISO 19650 | — | BIM managerowie |
| `/audyt-energo-start` | Struktura danych wejściowych do audytu | — | Audytorzy |
| `/pismo-urzad` | 6 typów pism urzędowych | `szablony-6-typow.md` | Wszyscy |
| `/dzialka-analiza` | 50-punktowy checklist przed zakupem działki | — | Inwestorzy, deweloperzy |
| `/dziennik-budowy` | Wpisy do dziennika (6 typów) | — | Kierownicy budowy |
| `/protokol-odbioru` | 4 typy protokołów odbioru | `pelny-szablon-protokolu.md` | Kierownicy, GW |
| `/iso19650-cde` | Setup Common Data Environment | — | BIM managerowie |

**Jak dodać własny skill:** zobacz [Rozszerzanie](#rozszerzanie) niżej.

---

## Asystenci

Każdy asystent to ~18-22 KB system promptu z pełnym kontekstem roli, scenariuszami pracy, gotowymi szablonami emaili/pism, checklistami zamknięcia projektu.

### [@AEC-Architect](asystenci/AEC-Architect.md)

- Perspektywa architekta-projektanta z 10-letnim stażem
- Rozumie polskie realia (MPZP, WZ, WT, pisma urzędowe)
- Scenariusze: nowy projekt, analiza działki, pisma do urzędów, estymacja kosztów, opisy techniczne
- Szablony: 3 gotowe emaile (prośba o decyzję, raport tygodniowy, wezwanie branżysty)

### [@AEC-Contractor](asystenci/AEC-Contractor.md)

- Perspektywa kierownika budowy / inspektora nadzoru
- Rozumie dziennik budowy (papier + EDB), odbiory, BHP, klasyfikację wad
- Scenariusze: rano na budowie, niezgodność z projektem, odbiór końcowy, problem BHP
- Szablony: 4 gotowe (wpis do dziennika, odbiór robót zanikających, pismo do projektanta, zawiadomienie PINB)

### [@AEC-BIM-Manager](asystenci/AEC-BIM-Manager.md)

- Perspektywa BIM managera / Information Managera wg ISO 19650
- Rozumie BEP, CDE, LOD/LOI, statusy S1-S4/A1-A2, workflow koordynacji
- Scenariusze: start projektu BIM, walidacja nazewnictwa, analiza EIR, sesje koordynacyjne, audyt informacyjny
- Szablony: 3 gotowe (upload modeli, raport z sesji, szkielet BEP)

---

## Example projekty

### [Dom jednorodzinny ANONIM-001](examples/dom-jednorodzinny/start.md)

Mały projekt mieszkaniowy. Pokazuje strukturę dla:
- Projektu domu 140 m² PUM
- Deadline 14-20 tygodni
- Budżet projektowy 15-25 tys. PLN

Pliki: `start.md` (przegląd), `plan.md` (milestones + zadania tygodnia), `decyzje.md` (log decyzji z uzasadnieniem).

### [Budynek biurowy ANONIM-002](examples/budynek-biurowy/start.md)

Duży projekt komercyjny. Pokazuje strukturę dla:
- Budynku 3000 m² PUM, 4+1 kondygnacji
- Wymogu BIM wg ISO 19650
- Zespołu multibranżowego (arch + 6 branż)
- Deadline 28-32 tygodnie

Pliki: jak wyżej + szczegółowy plan z milestones M0-M14 (uwzględnia BEP, EIR, koordynacje).

**Jak użyć:** `cp -r examples/dom-jednorodzinny projekty/WIP/nowy-projekt/` i dostosuj.

---

## FAQ

### Czy to działa z moim Revit / ArchiCAD?

Claude Code **nie otwiera modeli 3D**. Pracuje z tekstem (markdown, PDF, DOCX po konwersji). Dla BIM: pracujesz z plikami IFC (eksport z Revit/ArchiCAD), walidujesz nazewnictwo, generujesz BEP/dokumentację. Modelowanie zostaje w Twoim narzędziu CAD/BIM.

### Czy muszę płacić za każde użycie?

Claude Code wymaga **subskrypcji Claude Pro** (lub wyższej) ALBO **klucza API Anthropic** (płatność za token). Dla codziennej pracy architekta Pro zwykle wystarcza. Dla intensywnych workflow (kilka godzin dziennie) rozważ Max lub API.

### Czy moje dane klientów idą „w świat"?

**Dane wysyłane do Claude przechodzą przez serwery Anthropic.** Zgodnie z ich polityką prywatności — nie są używane do trenowania modeli (dla płatnych planów). Dla projektów objętych NDA:
- Anonimizuj dane osobowe (nazwiska → IMIĘ NAZWISKO, adres → ADRES)
- Nie wrzucaj umów ani dokumentów objętych tajemnicą zawodową
- Rozważ Claude Enterprise z gwarancjami kontraktowymi
- Sprawdź aktualne [warunki Anthropic](https://www.anthropic.com/legal/commercial-terms)

### Czy mogę podpisać dokument wygenerowany przez Claude?

**Nie wprost — Claude generuje SZKIC.** Podpis = Twoja odpowiedzialność prawna. Procedura:
1. Claude generuje szkielet
2. Ty uzupełniasz dane konkretne
3. Ty weryfikujesz zgodność z aktualnymi przepisami
4. Ty podpisujesz

### Co z aktualnymi przepisami? Rozporządzenia się zmieniają.

**Zawsze weryfikuj aktualne brzmienie na [isap.sejm.gov.pl](https://isap.sejm.gov.pl).** Nasze skille i referencje nie cytują treści § dosłownie (bo zmienia się) — podają zagadnienia + numer § do sprawdzenia. To jest celowe. Repo nie będzie się „automatycznie aktualizować" po każdej nowelizacji — tego musisz pilnować sam.

### Czy to zastąpi moich pracowników?

Nie. To narzędzie **dla Twoich pracowników** — żeby robili więcej w tym samym czasie. Praca umysłowa (projektowanie, decyzje, relacje z klientem) zostaje z człowiekiem. Praca dokumentacyjna się przyspiesza.

### Czy to działa tylko po polsku?

Tak. Wszystkie skille, asystenci, referencje — po polsku. Celowe. Rozporządzenia polskie, urzędy polskie, klienci polscy. Przerabianie na angielski = fork + translate.

### Jak często mam aktualizować referencje?

- **Widełki kosztów (`widelki-koszt-2026.md`)** — co 6 miesięcy
- **Paragrafy WT (`paragrafy-WT.md`)** — po każdej nowelizacji rozporządzenia
- **Szablony pism (`szablony-6-typow.md`)** — co 2-3 lata (KPA nie zmienia się często)
- **Opis PB (`struktura-pzt.md`, `struktura-pab.md`)** — po nowelizacji Rozp. MR

---

## Dla kogo to NIE jest

- ❌ **Dla osób oczekujących że AI zastąpi uprawnienia projektowe** — nie zastąpi
- ❌ **Dla osób chcących generować kosztorysy inwestorskie do przetargów** — za duża odpowiedzialność, wymaga osoby z uprawnieniami kosztorysowymi
- ❌ **Dla osób bez wiedzy branżowej** — AI wygeneruje tekst, ale wpadniesz na pierwszym przeglądzie
- ❌ **Dla osób które oczekują rozwiązań bez weryfikacji** — każdy dokument wymaga Twojej walidacji
- ❌ **Dla osób które chcą „od razu produkcji"** — to starter, wymaga dostosowania

---

## Rozszerzanie

### Dodaj własny skill

```bash
mkdir -p .claude/skills/nowy-skill
```

Utwórz `.claude/skills/nowy-skill/SKILL.md`:

```markdown
---
name: nowy-skill
description: Co robi skill. Używaj gdy użytkownik chce X. Triggery — "X", "Y", "/nowy-skill".
---

# Skill: /nowy-skill

## Cel

[Co robi]

## Co użytkownik musi podać

- [Dane 1]
- [Dane 2]

## Struktura wyjścia

[Format wyniku]
```

Opcjonalnie `references/` z gotowymi szablonami.

### Dodaj własnego asystenta

Utwórz `asystenci/MOJA-ROLA.md` ze strukturą (patrz istniejący @AEC-Architect):

1. KIM JESTEŚ
2. TWOJA PERSPEKTYWA
3. CO ROBISZ BARDZO DOBRZE
4. CZEGO NIE ROBISZ
5. ZASADY KOMUNIKACJI
6. STANDARDY
7. SCENARIUSZE
8. SZABLONY
9. ANTYWZORCE
10. SKILLE
11-14. (opcjonalne)

### Dostosuj CLAUDE.md pod swoje biuro

Edytuj `CLAUDE.md` dodając:
- Nazwę swojego biura + standardy nazewnictwa plików
- Konkretne zasady biurowe (np. wszystkie rysunki min. A3, elewacje tylko w PDF)
- Linki do swoich dodatkowych referencji
- Listę gestorów sieci i kontaktów (osobny plik, nie w repo publicznym!)

---

## Roadmap

### v0.2 (planowane)

- [ ] Skill `/koordynacja-branza` — ustrukturyzowane spotkania koordynacyjne
- [ ] Skill `/audyt-ppoz` — checklist operatu ppoż.
- [ ] Referencje dla `/dzialka-analiza` (MPZP dla najczęstszych gmin)
- [ ] Asystent `@AEC-Kosztorysant` — perspektywa kosztorysanta

### v0.3 (dalekie plany)

- [ ] Integracja z Geoportalem (jeśli API publiczne)
- [ ] Szablon generowania PDF z opisów markdown (reportlab + polskie czcionki)
- [ ] Multi-język (EN) — dla projektów międzynarodowych

**Jest coś czego brakuje?** Otwórz [Issue](https://github.com/marciniecarch-sys/aec-claude-starter/issues) z opisem.

---

## Kontrybucje

Repo jest otwarte. Możliwe formy udziału:

1. **Issue** — zgłoś błąd, pomysł na skill, prośbę o referencję
2. **Pull Request** — dodaj swój skill, asystenta, referencję
3. **Discussion** — podziel się doświadczeniem użycia

**Zasady PR:**

- Skille/asystenci po polsku
- Zachowuj strukturę istniejących plików (frontmatter YAML, sekcje)
- Dodawaj dyscyplinarne disclaimers („to szkic, wymaga weryfikacji")
- Nie dodawaj danych osobowych / firm / klientów (anonimizuj)
- Nie dodawaj numerów uprawnień konkretnych osób
- Testuj przed PR — `claude` w folderze, spróbuj Twój skill

---

## Licencja

[MIT](LICENSE) + dodatkowy disclaimer AEC.

**Używaj, modyfikuj, dystrybuuj.** Zachowaj informację o autorze i disclaimer w pliku LICENSE przy forkach / kopiach.

---

## Autor

Projekt stworzony przez praktykującego architekta z Polski jako publiczny starter kit dla branży AEC. **Nie jest to kopia żadnego komercyjnego produktu.** Wszystkie skille, asystenci i referencje napisane od zera.

Kontakt / pytania — przez [Issues](https://github.com/marciniecarch-sys/aec-claude-starter/issues).

---

**Powodzenia na budowie, przy biurku, na placu projektu. Pamiętaj — AI przyspiesza, Ty decydujesz.**
