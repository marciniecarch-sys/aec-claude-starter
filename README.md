# AEC Claude Starter

Starter kit dla architektów, inżynierów i wykonawców (branża AEC — Architecture, Engineering, Construction), którzy chcą używać [Claude Code](https://claude.com/claude-code) w codziennej pracy nad projektami budowlanymi.

**To nie jest gotowy system.** To zestaw przykładowych skilli, asystentów i szablonów, od których można zacząć — i który trzeba dostosować pod swoje potrzeby, biuro, normy i klientów.

> ⚠️ **Disclaimer prawny:** Wszystkie skille generujące pisma urzędowe, opisy techniczne, kosztorysy i audyty są **wstępnymi szkicami**. Każdy dokument musi być zweryfikowany przez osobę z odpowiednimi uprawnieniami. Autorzy nie ponoszą odpowiedzialności za błędy, nieaktualne przepisy ani straty wynikające z użycia.

---

## Co jest w środku

| Komponent | Czym jest | Jak używać |
|---|---|---|
| **`CLAUDE.md`** | Manifest systemu — standardy pracy nad projektem budowlanym | Czytaj przed pierwszym użyciem |
| **`.claude/skills/`** | 10 skilli AEC (slash commands) | `/opis-pb-mini`, `/wt-check`, itp. |
| **`asystenci/`** | 3 role AI (Architekt, Wykonawca, BIM Manager) | Wczytuj przez `@nazwa` lub kopiuj do System Prompt |
| **`examples/`** | 2 przykładowe projekty (dom jednorodzinny, budynek biurowy) | Skopiuj jako template nowego projektu |
| **`docs/blog/`** | 3 wpisy pokazujące use-casy AI w AEC | Edukacja / inspiracja |

### Skille (slash commands)

| Slash | Co robi | Dla kogo |
|---|---|---|
| `/opis-pb-mini` | Szkielet opisu technicznego Projektu Budowlanego (PZT + PAB) | Architekci |
| `/wt-check` | Checklist zgodności z Warunkami Technicznymi (WT 2022+) | Architekci, projektanci |
| `/koszt-estymacja` | Wstępna estymacja kosztów z BOQ (metoda uproszczona) | Kosztorysanci, GW, inwestorzy |
| `/bim-nazewnictwo` | Walidator nazewnictwa plików wg ISO 19650 | BIM managerowie |
| `/audyt-energo-start` | Zbieranie danych wejściowych do audytu energetycznego | Audytorzy energetyczni |
| `/pismo-urzad` | Szkielet pisma do urzędu (odwołanie, wezwanie, pismo przewodnie) | Wszyscy |
| `/dzialka-analiza` | Checklist przed zakupem działki pod inwestycję | Inwestorzy, deweloperzy |
| `/dziennik-budowy` | Wzorzec wpisu do dziennika budowy | Kierownicy budowy |
| `/protokol-odbioru` | Szablon protokołu odbioru częściowego / końcowego | Kierownicy budowy, GW |
| `/iso19650-cde` | Setup Common Data Environment zgodnego z ISO 19650 | BIM managerowie, koordynatorzy |

### Asystenci

- **`@AEC-Architect`** — perspektywa architekta-projektanta (projekt budowlany, koncepcje, uprawnienia)
- **`@AEC-Contractor`** — perspektywa generalnego wykonawcy / kierownika budowy (realizacja, harmonogramy, protokoły)
- **`@AEC-BIM-Manager`** — perspektywa BIM managera (ISO 19650, CDE, koordynacja międzybranżowa)

---

## Instalacja

### 1. Zainstaluj Claude Code

Zgodnie z [oficjalną dokumentacją Anthropic](https://docs.claude.com/en/docs/claude-code). Wymaga aktywnej subskrypcji Claude (Pro lub wyższej) lub klucza API Anthropic.

### 2. Sklonuj to repo

```bash
git clone https://github.com/marciniecarch-sys/aec-claude-starter.git
cd aec-claude-starter
```

### 3. Skopiuj konfigurację

```bash
cp .claude/settings.example.json .claude/settings.json
```

Edytuj `.claude/settings.json` — ustaw swoje preferencje (model, uprawnienia, hooki).

### 4. Uruchom Claude Code w folderze projektu

```bash
claude
```

Skille i asystenci są dostępni automatycznie — wpisz `/` żeby zobaczyć listę slash commands.

---

## Jak to działa — przykład

**Scenariusz:** Dostałeś działkę pod projekt domu jednorodzinnego. Chcesz szybko sprawdzić czy MPZP pozwala na zabudowę, jakie są ograniczenia WT i oszacować koszt inwestycji.

```text
Ty: /dzialka-analiza działka nr 123/4, obręb Łódź-Śródmieście, MPZP: MN
Claude: (zwraca checklist z 20 punktami do sprawdzenia w Geoportalu + MPZP)

Ty: /wt-check dom jednorodzinny, 2 kondygnacje, poddasze użytkowe, 180 m² PUM
Claude: (lista wymagań WT 2022 z § i uzasadnieniami)

Ty: /koszt-estymacja dom jednorodzinny 180 m² PUM, standard średni
Claude: (tabela: fundamenty, SSO, SSZ, instalacje, wykończenie = ~750 tys. PLN)
```

Zero wklepywania. Konkrety. Weryfikacja ludzka na końcu.

---

## Dla kogo to NIE jest

- ❌ Dla osób, które oczekują że AI zastąpi uprawnienia projektowe — nie zastąpi
- ❌ Dla osób, które chcą generować kosztorysy inwestorskie do przetargów — to zbyt odpowiedzialne żeby oprzeć na AI
- ❌ Dla osób bez wiedzy branżowej, które chcą „udawać" architekta / kierownika budowy — AI wygeneruje tekst, ale wpadniesz na pierwszym przeglądzie

---

## Rozszerzanie

Każdy skill jest zwykłym markdown-em w `.claude/skills/<nazwa>/SKILL.md`. Kopiuj, edytuj, dostosuj do swojego biura. Dodaj własne (np. `/specyfikacja-materialowa`, `/odbior-dachu`, `/checklist-pwz`).

Każdy asystent to markdown z system promptem. Wczytaj jako `@nazwa` w Claude Code, lub kopiuj treść do pola System Prompt w Claude.ai.

---

## Licencja

[MIT](LICENSE) — używaj, modyfikuj, forkuj. Zachowaj informację o autorze w pliku LICENSE.

## Autor

Projekt stworzony przez praktykującego architekta z Polski jako publiczny starter kit. Kontakt / pytania / sugestie — przez Issues tego repo.

**Nie jest to kopia żadnego komercyjnego produktu.** Wszystkie skille i asystenci napisane od zera na potrzeby tego repo.
