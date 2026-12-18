# QUICKSTART — pierwsze 15 minut z AEC Claude Starter

> ⚠️ **To jest DEMO / showcase.** Repo pokazuje jak może wyglądać starter kit AEC z Claude Code — **nie jest produktem do użycia „z pudełka"**. Każdy wygenerowany dokument to szkic wymagający weryfikacji i podpisu osoby z uprawnieniami.

Ten dokument prowadzi Cię krok po kroku przez pierwsze użycie repo. Po 15 minutach masz działający setup + pierwszy wygenerowany dokument zawodowy. Zero doświadczenia z Claude Code wymagane.

---

## Co potrzebujesz zanim zaczniesz

- ✅ Konto Anthropic z subskrypcją Claude Pro (lub wyższą)
- ✅ Komputer Windows / macOS / Linux
- ✅ Zainstalowany `git` (do pobrania repo)
- ✅ 15 minut czasu

---

## Krok 1 (3 min) — Zainstaluj Claude Code

**Opcja A — CLI (terminal):**

```bash
# Instalacja wg oficjalnej dokumentacji Anthropic
# https://docs.claude.com/en/docs/claude-code

# Zaloguj się
claude login
```

**Opcja B — VS Code / JetBrains extension:**

Zainstaluj „Claude Code" z marketplace Twojego IDE. Zaloguj się przez interfejs.

**Weryfikacja:** Uruchom `claude --version` w terminalu albo otwórz panel Claude w IDE.

---

## Krok 2 (2 min) — Sklonuj repo

```bash
cd ~/projekty    # lub inna lokalizacja gdzie trzymasz projekty
git clone https://github.com/marciniecarch-sys/aec-claude-starter.git
cd aec-claude-starter
```

**Co masz teraz:**

```text
aec-claude-starter/
├── README.md              ← Pełna dokumentacja
├── QUICKSTART.md          ← Ten plik
├── CLAUDE.md              ← Manifest systemu (Claude wczytuje auto)
├── LICENSE
├── .gitignore
├── .claude/
│   ├── settings.example.json
│   └── skills/            ← 10 skilli AEC
│       ├── opis-pb-mini/
│       ├── wt-check/
│       └── ...
├── asystenci/             ← 3 role AI
├── examples/              ← 2 przykładowe projekty
└── docs/
    └── blog/              ← 3 wpisy edukacyjne
```

---

## Krok 3 (1 min) — Skopiuj konfigurację

```bash
# Linux / macOS / Git Bash:
cp .claude/settings.example.json .claude/settings.json

# PowerShell:
Copy-Item .claude/settings.example.json .claude/settings.json
```

**Co to robi:** Tworzy Twoją lokalną konfigurację Claude Code (nie commitowana do git).

**Edytuj:** `.claude/settings.json` jeśli chcesz zmienić model (domyślnie `claude-opus-4-7`) albo uprawnienia narzędzi.

---

## Krok 4 (1 min) — Uruchom Claude Code

```bash
claude
```

W nowo otwartej sesji wpisz:

```text
/help
```

**Powinieneś zobaczyć:** listę skilli dostępnych w tym repo (opis-pb-mini, wt-check, koszt-estymacja, ...).

---

## Krok 5 (3 min) — Pierwszy test: analiza działki

Wpisz:

```text
/dzialka-analiza
```

Claude zapyta o numer działki, typ inwestycji, cenę ofertową. Odpowiedz przykładowo:

```text
Działka 123/4, obręb Łódź-Śródmieście, planowana inwestycja: 
dom jednorodzinny ok. 180 m² PUM, cena oferowana 450 tys. PLN.
```

**Wynik:** Claude wygeneruje 50-punktowy checklist analizy działki z 10 kategoriami (stan prawny, planistyczny, Geoportal, dojazd, uzbrojenie, grunty, ograniczenia, sąsiedztwo, ekonomia, czas).

Zapisze do `projekty/WIP/<kod>/analiza-dzialki-YYYY-MM-DD.md` (sam utworzy strukturę).

---

## Krok 6 (3 min) — Drugi test: pismo urzędowe

Wpisz:

```text
/pismo-urzad
```

Claude zapyta o typ pisma. Odpowiedz:

```text
Odwołanie od decyzji odmawiającej pozwolenia na budowę.
Organ: Starosta Łódzki Wschodni.
Numer decyzji: AB.6740.123.2026
Data doręczenia: wczoraj
Zarzut: niewłaściwa interpretacja § 12 Rozp. WT dot. odległości 
        od granicy — organ wymaga 4 m, projekt ma 3 m z oknami, 
        co jest zgodne z § WT.
```

**Wynik:** Claude wygeneruje profesjonalne odwołanie z:
- Prawidłowymi odwołaniami do art. 127-128 KPA
- Konkretnym zarzutem naruszenia
- Uzasadnieniem merytorycznym
- Przypomnieniem o terminie 14 dni + wysyłce listem poleconym

Zapisze do `projekty/WIP/<kod>/korespondencja/odwolanie-YYYY-MM-DD.md`.

---

## Krok 7 (2 min) — Trzeci test: asystent kontekstowy

Wpisz:

```text
@AEC-Architect Cześć, zaczynam nowy projekt — dom jednorodzinny 
                w Krakowie, dz. 456/7, MPZP symbol MN3. 
                Jaki jest mój pierwszy tydzień?
```

**Wynik:** Claude przyjmie perspektywę architekta i zaproponuje:
- 5 kluczowych pytań do klienta
- Pierwsze 3 zadania tygodnia
- Lista rzeczy do sprawdzenia w MPZP
- Plan zlecenia mapy do celów projektowych + badań gruntu
- Sugerowaną strukturę folderów projektu

---

## Co dalej (po 15 min)

### Zapoznaj się z zawartością

| Chcesz zrobić | Przeczytaj |
|---|---|
| Opis techniczny PB | [SKILL.md opis-pb-mini](.claude/skills/opis-pb-mini/SKILL.md) |
| Lista kontrolna WT | [SKILL.md wt-check](.claude/skills/wt-check/SKILL.md) |
| Szacowanie kosztów | [SKILL.md koszt-estymacja](.claude/skills/koszt-estymacja/SKILL.md) |
| Setup BIM / CDE | [SKILL.md iso19650-cde](.claude/skills/iso19650-cde/SKILL.md) |
| Protokół odbioru | [SKILL.md protokol-odbioru](.claude/skills/protokol-odbioru/SKILL.md) |

### Dostosuj do siebie

1. **Edytuj `CLAUDE.md`** — dodaj nazwę swojego biura, swoje standardy, kontakty
2. **Dodaj własne skille** — w `.claude/skills/moj-skill/SKILL.md` (wzór w istniejących)
3. **Rozbuduj referencje** — pod swoje typowe projekty, lokalne gminy, swoich klientów

### Zrób fork

```bash
# Na GitHubie: Fork → Twoje konto
git clone https://github.com/TWOJ-LOGIN/aec-claude-starter.git
# Pracuj nad swoją wersją, aktualizuj z upstream kiedy pojawią się nowe wersje
```

### Dodaj do codziennej pracy

Workflow dnia architekta z Claude Code:

```text
Rano:
  cd aktualny-projekt && claude
  @AEC-Architect Co dziś?
  (Claude przegląda plan.md, pokazuje priorytety)

W ciągu dnia:
  /opis-pb-mini      (nowy opis)
  /wt-check          (sprawdzenie zgodności)
  /pismo-urzad       (odpowiedź na wezwanie)

Wieczór:
  @AEC-Architect Podsumuj dzień
  (Claude generuje podsumowanie + aktualizuje plan.md)
  git add . && git commit -m "projekt: postęp dnia YYYY-MM-DD"
```

---

## Troubleshooting

### Claude nie widzi skilli

**Sprawdź:**

1. Jesteś w folderze `aec-claude-starter` (nie w podfolderze)
2. Istnieje plik `.claude/settings.json` (nie tylko `.example.json`)
3. Uruchom `claude` z poziomu tego folderu, nie z innej lokalizacji

### Polskie znaki wyświetlają się jako kwadraciki

**Przyczyna:** terminal nie obsługuje UTF-8.

**Windows PowerShell:**

```powershell
chcp 65001        # włącz UTF-8
$OutputEncoding = [Console]::OutputEncoding = [Text.UTF8Encoding]::UTF8
```

**Linux / macOS:** zazwyczaj działa domyślnie. Sprawdź `locale`:

```bash
locale | grep -i utf
# powinno pokazać coś z en_US.UTF-8 lub pl_PL.UTF-8
```

### „Model not available"

**Sprawdź** `.claude/settings.json`:

```json
{
  "model": "claude-opus-4-7"
}
```

Jeśli Twoja subskrypcja nie obejmuje Opus — zmień na `claude-sonnet-5-5` lub inny dostępny.

### Nie wiem co dalej

- Przeczytaj [README.md](README.md) (pełna dokumentacja)
- Zobacz [przykładowe projekty](examples/)
- Przeczytaj [blog](docs/blog/) — 3 wpisy edukacyjne
- Otwórz [Issue](https://github.com/marciniecarch-sys/aec-claude-starter/issues) z pytaniem

---

## Podsumowanie

Po 15 min masz:

- ✅ Zainstalowane Claude Code
- ✅ Sklonowane repo starter kit
- ✅ Wygenerowany pierwszy checklist analizy działki
- ✅ Wygenerowane pierwsze pismo urzędowe (odwołanie)
- ✅ Rozmawiałeś z asystentem (@AEC-Architect)

**Co zaoszczędzisz na typowym projekcie (wg doświadczeń biura):**

| Zadanie | Bez AI | Z AI | Oszczędność |
|---|---|---|---|
| Opis techniczny PB | 4-6h | 1-1,5h | ~75% |
| Lista kontrolna WT | 2-3h | 30-45 min | ~75% |
| Pismo urzędowe | 1,5-2h | 20-30 min | ~80% |
| Analiza działki | 3-4h | 1-1,5h | ~60% |
| Estymacja kosztów | 1-2h | 15-30 min | ~80% |

**Tygodniowo:** 9-12 godzin na architekta pracującego nad PB.

---

**Powodzenia. Jeśli coś nie działa — Issues są otwarte. Jeśli coś działa — [podziel się w Discussions](https://github.com/marciniecarch-sys/aec-claude-starter/discussions).**
