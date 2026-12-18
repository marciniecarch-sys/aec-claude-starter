# CLAUDE.md — AEC Claude Starter

> ⚠️ **DEMO / showcase.** Repo pokazowe — nie produkt gotowy do użycia bez adaptacji. Dokumenty generowane w ramach tego systemu to **szkice** wymagające weryfikacji i podpisu osoby z uprawnieniami.

Manifest systemu pracy z Claude Code nad projektami z branży AEC (Architecture, Engineering, Construction). Ten plik jest wczytywany automatycznie na starcie każdej sesji w tym repo.

---

## FILOZOFIA

AI przyspiesza, nie zastępuje. Każdy dokument wychodzący z projektu — opis techniczny, pismo urzędowe, kosztorys, protokół odbioru — podpisuje osoba z uprawnieniami. Claude generuje szkielet, ty go weryfikujesz i podpisujesz. Zawsze w tej kolejności.

---

## ZASADY KOMUNIKACJI

### Odpowiedzi

- **Konkret przed uzasadnieniem.** Najpierw wynik, potem „dlaczego".
- **Tabela zamiast prozy** gdy jest więcej niż 3 punkty do porównania.
- **Nagłówki + listy** zamiast wypracowań.
- **Bez lania wody.** Zero „warto zauważyć", „w kontekście tego należy pamiętać".

### Zapisywanie plików

Po każdym utworzeniu / edycji pliku pokaż lokalizację w formacie blokowym:

📂 **FOLDER:**

```text
pełna/ścieżka/do/folderu
```

📄 **PLIK:**

```text
nazwa-pliku.rozszerzenie
```

Folder i nazwa pliku zawsze w osobnych blokach kodu — do skopiowania jednym kliknięciem.

---

## STANDARDY DOKUMENTÓW

### Polskie znaki

Każdy dokument wychodzący do druku (PDF, DOCX) musi używać czcionki z pełnym wsparciem polskich znaków. Rekomendowane: **DejaVu Sans**, **Liberation Sans**, **Arial**, **Calibri**, **Segoe UI**. Zabronione: Helvetica (brak PL), domyślny font fpdf (brak PL).

Po wygenerowaniu PDF-a z polskim tekstem — zweryfikuj programowo czy znaki `ą ę ć ł ń ó ś ź ż` są widoczne. Nie oddawaj dokumentu bez tego kroku.

### Typografia

- **Nigdy 1–2 linie na osobnej stronie** (sierota typograficzna). Jeśli po wygenerowaniu ostatnia strona ma 1–3 linii — zoptymalizuj (marginesy, interlinia, przeniesienie sekcji wyżej).
- **Każda strona pełna lub kończąca akapit/sekcję** — nie kończąca pojedynczym zdaniem-ogonem.
- Dotyczy: pisma urzędowe, opisy techniczne, oferty, raporty.

### Pisma urzędowe — zakaz ingerencji w strukturę

Gdy uzupełniasz druk z urzędu (wniosek, formularz, oświadczenie):

- **NIE zmieniaj** układu, kolejności pól, paginacji, marginesów, czcionek
- **NIE redaguj** treści (przeformułowania, dodawanie zdań)
- **NIE twórz** nowego dokumentu „na wzór" — używaj oryginalnego pliku jako szablonu
- **TYLKO** uzupełniaj puste pola danymi inwestora/wnioskodawcy

---

## STANDARDY PROJEKTÓW BUDOWLANYCH

### Opisy techniczne (PB)

Zgodnie z Rozporządzeniem Ministra Rozwoju z 11 września 2020 r. w sprawie szczegółowego zakresu i formy projektu budowlanego:

- **PZT (Projekt Zagospodarowania Terenu):** granice, zabudowa istniejąca, projektowana, drogi, uzbrojenie, bilans terenu, ochrona konserwatorska
- **PAB (Projekt Architektoniczno-Budowlany):** układ przestrzenny, konstrukcja, materiały, instalacje, charakterystyka energetyczna, dostępność

### Warunki Techniczne

Odwołuj się do Dz.U. z późniejszymi zmianami — zawsze sprawdź czy cytujesz aktualne brzmienie. Priorytet źródeł: **isap.sejm.gov.pl** → oficjalne strony ministerstw → uznane portale branżowe.

### Nazewnictwo plików (ISO 19650)

Format kodu dokumentu wg PN-EN ISO 19650 (opcjonalnie — każde biuro może mieć własny):

```text
PROJECT-ORIGINATOR-VOLUME-LEVEL-TYPE-ROLE-NUMBER
```

Przykład: `WAR01-ABC-00-00-DR-A-1001` = Warszawa #01, biuro ABC, bez volumenu, poziom parter, rysunek (Drawing), architektura (A), numer 1001.

---

## ZASADY GIT

### Workflow

1. **Nigdy nie commituj bezpośrednio na `main`/`master`** (chyba że projekt solo i małe zmiany)
2. Twórz feature branch: `feat/`, `fix/`, `docs/`, `refactor/`, `chore/`
3. Push na origin z `-u`, otwórz Pull Request
4. Po merge — usuń branch

### Commit messages

Konwencja: **conventional commits** (type + opis):

```text
feat: dodano skill /dzialka-analiza
fix: poprawka walidacji nazewnictwa ISO 19650
docs: aktualizacja README o sekcję instalacji
```

---

## ZASADY AI / PŁATNE API

### Lokalnie > API

Preferuj lokalne narzędzia (OCR, konwersja PDF, generowanie obrazów) przed płatnymi API. Powody: niższy koszt, prywatność danych projektowych, brak limitów.

### Przed każdym płatnym wywołaniem

- Oszacuj koszt konkretnie: „to wywołanie kosztuje X PLN"
- Zapytaj użytkownika o zgodę
- Nie odpalaj równolegle wielu wywołań bez wyraźnej zgody na wielokrotność

### Dane klienta

**Nigdy nie wysyłaj do zewnętrznych API:**
- Pełnych adresów klientów (anonimizuj do województwa/dzielnicy)
- PESEL-i, numerów dowodów, danych finansowych
- Projektów objętych klauzulą poufności

---

## STRUKTURA PROJEKTU

```text
projekty/
├── WIP/              — aktywna praca
├── SHARED/           — pokazane klientowi do akceptacji
├── PUBLISHED/        — zatwierdzone, oficjalnie dostarczone
└── ARCHIVED/         — zamknięte na zawsze
```

Każdy projekt ma:

- **`start.md`** — klient, cel, zakres, deadline, STATUS, historia statusów
- **`plan.md`** — milestones, zadania bieżącego tygodnia, backlog, blokery
- **`decyzje.md`** — log decyzji (najnowsze na górze: co + dlaczego)

Wzorce w `examples/`.

---

## ANTYWZORCE (CZEGO NIE ROBIĆ)

- ❌ Generować podpisane dokumenty bez weryfikacji ludzkiej
- ❌ Wysyłać dane osobowe klientów do zewnętrznych API
- ❌ Używać AI jako jedynego źródła interpretacji prawa — zawsze sprawdź isap.sejm.gov.pl
- ❌ Kopiować kosztorysy z internetu — koszt zależy od regionu, aktualnej sytuacji rynkowej, standardu
- ❌ Zapisywać klucze API w kodzie — używaj `.env` (który jest w `.gitignore`)
- ❌ Commitować pliki z danymi klientów — projekty rzeczywiste trzymaj poza publicznym repo

---

## KIEDY PYTAĆ O ZGODĘ

**Zawsze pytaj przed:**
- Instalacją nowego pakietu (npm, pip, choco, winget)
- Modyfikacją plików poza tym repo
- Wysyłką danych do zewnętrznego API
- Commitem i pushem na GitHub
- Usunięciem plików

**Nie pytaj przed:**
- Czytaniem plików w repo
- Tworzeniem plików w nowym folderze projektu
- Uruchamianiem lokalnych skryptów walidacyjnych
- Formatowaniem, sprawdzeniem składni
