# Decyzje projektowe: Dom jednorodzinny ANONIM-001

Log decyzji — najnowsze na górze. Każdy wpis: **data | decyzja | uzasadnienie | konsekwencje**.

---

## 2026-12-18 — Utworzenie projektu demonstracyjnego

**Decyzja:** Projekt oznaczony jako demonstracyjny, dane anonimizowane.

**Uzasadnienie:** Służy jako template dla rzeczywistych projektów + jako materiał edukacyjny w publicznym repo AEC Claude Starter.

**Konsekwencje:**
- Wszystkie nazwiska, numery działek, numery uprawnień = `ANONIM` lub `[DO UZUPEŁNIENIA]`
- Rzeczywiste projekty NIE są commitowane do publicznego repo

---

## Przykładowe wzorce zapisu decyzji (do uzupełnienia w rzeczywistym projekcie)

Poniżej przykłady typowych decyzji projektowych w domu jednorodzinnym — jak je zapisywać:

### Wariant koncepcji

**Data:** YYYY-MM-DD

**Decyzja:** Wybór wariantu koncepcji nr X (np. „parter z pokojem dziennym 35 m² otwartym na jadalnię + 3 pokoje na piętrze").

**Uzasadnienie:** Spełnia wymagania klienta (PUM 140 m², 4 pokoje łącznie z salonem), zgodny z MPZP (wysokość do 9 m, kąt dachu 35-45°), ekonomicznie najkorzystniejszy w stosunku do funkcjonalności.

**Alternatywy rozważone:**
- Wariant A: bungalow — odrzucony (zbyt duża powierzchnia zabudowy)
- Wariant B: dom piętrowy z garażem w bryle — odrzucony (gorsze doświetlenie północnej elewacji)

**Konsekwencje:**
- Kontynuacja prac projektowych na wariancie X
- Zlecenie konstruktora na bazie tego wariantu
- Szacunkowy koszt inwestycji (`/koszt-estymacja`) — do przedstawienia klientowi

---

### Źródło ciepła

**Data:** YYYY-MM-DD

**Decyzja:** Pompa ciepła powietrze-woda 12 kW + ogrzewanie podłogowe parter i piętro.

**Uzasadnienie:** Zgodne z zaleceniami WT (EP < graniczna), zgodne z preferencjami klienta (bez kominów, mniejsze koszty eksploatacji), działka ma miejsce na jednostkę zewnętrzną (odległości od granicy OK).

**Alternatywy rozważone:**
- Kocioł gazowy — odrzucony (brak gazu w drodze, przyłącze = 25 tys. PLN)
- Pompa ciepła gruntowa — odrzucona (koszt odwiertów podwyższa budżet o 40 tys.)

**Konsekwencje:**
- Branża sanitarna: ogrzewanie podłogowe we wszystkich pomieszczeniach
- Branża elektryczna: moc przyłączeniowa 22 kW (standardowa 11 kW nie wystarczy)
- Taryfa energii: do uzgodnienia z klientem (G12w rekomendowane)

---

### Pokrycie dachu

**Data:** YYYY-MM-DD

**Decyzja:** Dachówka cementowa w kolorze grafitowym.

**Uzasadnienie:** Zgodne z MPZP (ograniczenia kolorystyczne — dachy w odcieniach grafit/antracyt/brąz), żywotność 50+ lat, estetyka dopasowana do sąsiedztwa.

**Alternatywy rozważone:**
- Blacha na rąbek stojący — odrzucona (głośna przy opadach, preferencja klienta)
- Dachówka ceramiczna — odrzucona (koszt +20%)

**Konsekwencje:**
- Dociążenie konstrukcji dachu większe niż dla blachy (+ 20 kg/m²) — uwzględnić w statyce
- Montaż może rozpocząć się od kwietnia (temperatura > 5°C dla kleju)
