# Jak zacząć z Claude Code w branży AEC — pierwszy tydzień

*Data: 2026-12-18*
*Autor: AEC Claude Starter contributors*

Branża AEC (Architecture, Engineering, Construction) nie jest priorytetem producentów narzędzi AI. Dla OpenAI, Anthropic czy Google my jesteśmy niszą — robimy skomplikowane rzeczy w wolnym tempie, mamy polskie normy, wszystko musi być „zgodne z przepisami", a nasze modele biznesowe to retainery i projekty, nie mikrotransakcje. Dlatego gotowych rozwiązań „AI dla architekta" jest mało, a te co są — zwykle generują ładne wizualizacje i nic więcej.

Dobra wiadomość: **Claude Code** to narzędzie które daje nam coś znacznie bardziej wartościowego niż generator obrazków. Daje nam **agenta który rozumie kontekst naszej pracy** — czyta pliki, pisze pliki, pamięta co powiedzieliśmy godzinę temu, uruchamia lokalne skrypty, ma dostęp do naszych standardów. Z taką filozofią można zbudować prawdziwe narzędzie dla praktyki.

Ten wpis to roadmap pierwszego tygodnia pracy z Claude Code jako architekt / kierownik budowy / BIM manager.

## Dzień 1 — Instalacja i konfiguracja

Claude Code wymaga:
- Konta Anthropic z subskrypcją Claude Pro lub wyższą, albo klucza API
- Node.js (do uruchomienia CLI) albo rozszerzenia do VS Code

Instalacja: zgodnie z [oficjalną dokumentacją Anthropic](https://docs.claude.com/en/docs/claude-code). Po instalacji uruchom w folderze projektu:

```bash
claude
```

Pierwsze co zobaczysz — pusty prompt. Tu zaczyna się różnica z ChatGPT: **Claude Code ma dostęp do Twojego dysku**. Czyta pliki, które mu wskażesz, pisze pliki, które mu polecisz. Prywatność? Dane idą do serwerów Anthropic, zgodnie z ich polityką prywatności. Dla projektów objętych NDA — warto przemyśleć, co komu wysyłasz.

## Dzień 2 — CLAUDE.md jako manifest

Pierwszy plik, który tworzysz w folderze projektu: `CLAUDE.md`. To Twoje instrukcje stałe dla Claude'a. Na przykład:

```markdown
# CLAUDE.md

Pracujemy w biurze architektonicznym w Polsce. Zawsze używaj polskiego.
Rozporządzenia i ustawy weryfikuj na isap.sejm.gov.pl.
Nigdy nie podpisuj dokumentów za mnie — zostaw [DO UZUPEŁNIENIA].
Opisy techniczne generuj zgodnie z Rozporządzeniem MR z 11 września 2020 r.
```

Claude czyta ten plik na starcie każdej sesji. To jak system prompt — ale żywy, pod Twoją kontrolą, do commitowania razem z projektem.

## Dzień 3 — Pierwsze skille (slash commands)

Skill to przepis „jak Claude ma robić konkretną rzecz". Stwórz folder `.claude/skills/opis-pb-mini/` i w nim plik `SKILL.md`:

```markdown
---
name: opis-pb-mini
description: Generuje szkielet opisu technicznego PB
---

# Skill: /opis-pb-mini

Gdy użytkownik wpisze /opis-pb-mini:
1. Zapytaj o typ obiektu, powierzchnię, lokalizację
2. Wygeneruj szkielet PZT + PAB wg Rozporządzenia MR
3. Zapisz w projekty/<nazwa>/opisy/opis-pb-<data>.md
```

Teraz w sesji Claude Code wpisz `/opis-pb-mini` — i masz gotowego helpera. Nie musisz za każdym razem tłumaczyć „jesteś architektem, zrób opis techniczny, pamiętaj o PZT i PAB". Napisałeś raz, używasz zawsze.

## Dzień 4 — Asystenci z kontekstem roli

Skille to narzędzia. Asystenci to **role**. W pliku `asystenci/AEC-Architect.md` opisujesz kim jest ta rola — architekt w Polsce, 10 lat stażu, zna WT, zna urzędy. Potem w sesji wywołujesz `@AEC-Architect` i Claude przyjmuje tę perspektywę.

Przydaje się gdy pracujesz z klientem i chcesz żeby Claude mówił „jak kierownik budowy" (praktyczny, konkretny) a nie „jak projektant" (bardziej teoretyczny).

## Dzień 5 — Integracja z narzędziami lokalnymi

Tu zaczyna się prawdziwa magia. Claude Code może uruchomić polecenia w Twoim terminalu — PowerShell, Bash, Python. Czyli:

- Masz 200 PDF-ów z projektami → napisz skill który woła lokalny `pdftotext` i wrzuca wyniki do bazy wiedzy
- Masz folder z CAD-ami → skill waliduje nazewnictwo wg ISO 19650
- Masz Revit API → skill eksportuje model do IFC + robi clash detection w FreeCAD

**To nie są pomysły z przyszłości.** To działa dziś. Ograniczeniem jest Twój czas na zbudowanie integracji — nie technologia.

## Dzień 6 — Structuring projektu

Zaadoptuj strukturę folderów która separuje:
- Aktywną pracę (`WIP`)
- Prezentowane klientowi (`SHARED`)
- Zatwierdzone / oddane (`PUBLISHED`)
- Archiwalne (`ARCHIVED`)

Ta struktura jest zgodna z zasadą **CDE (Common Data Environment)** z ISO 19650. Nawet jeśli nie robisz formalnie BIM — ta separacja ratuje tyłek w momencie, gdy klient pyta „dlaczego dostałem wersję 3 a projektant ma 5?". Odpowiedź: bo wersja 5 jest w WIP, wersja 3 w SHARED, czekam na akceptację wersji 4.

## Dzień 7 — Pierwszy prawdziwy projekt

Po 6 dniach masz:
- Zainstalowany Claude Code
- CLAUDE.md z zasadami
- 2-3 skille pod swoje zadania
- 1 asystenta z Twoją rolą
- Strukturę projektu

Weź **jeden** real projekt — mały, nie priorytetowy — i przerób go z pomocą Claude Code. Opisy, pisma, estymacja kosztów, lista kontrolna WT. Policz ile czasu zaoszczędziłeś.

Z doświadczenia: **pierwszy projekt oszczędza 20-30%**, kolejne już **50-70%** gdy skille są dopracowane.

## Czego unikać

- **Nie podpisuj dokumentów bez weryfikacji.** AI generuje szkic. Weryfikacja i podpis to Twoja odpowiedzialność.
- **Nie wysyłaj danych klientów do API bez zgody.** Dane osobowe, numery NIP, projekty NDA — albo anonimizuj, albo rób lokalnie, albo nie rób.
- **Nie zastępuj wiedzy branżowej.** Claude powie Ci co zwykle się robi, ale nie zna Twojego lokalnego urzędu, Twojego klienta, Twojego podwykonawcy.
- **Nie licz na AI jako jedyne źródło przepisów.** Zawsze weryfikuj na [isap.sejm.gov.pl](https://isap.sejm.gov.pl).

## Dalsze kroki

Repo [AEC Claude Starter](../..) zawiera gotowe skille, asystentów i przykładowe projekty do zaadoptowania. Fork, dostosuj do swojego biura, rozbuduj.

Pytania? Issues w repo — chętnie odpowiadamy.
