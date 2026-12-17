# Decyzje projektowe: Budynek biurowy ANONIM-002

Log decyzji — najnowsze na górze.

---

## 2026-12-18 — Utworzenie projektu demonstracyjnego

**Decyzja:** Projekt oznaczony jako demo, dane anonimizowane.

**Uzasadnienie:** Template dla rzeczywistych projektów BIM średniej/dużej skali + materiał edukacyjny w publicznym repo.

**Konsekwencje:** Wszystkie dane osobowe / firmy / numery = `ANONIM` lub `[DO UZUPEŁNIENIA]`.

---

## Przykładowe wzorce decyzji (do uzupełnienia w rzeczywistym projekcie)

### Platforma CDE

**Decyzja:** Platforma X (np. BIM 360 / Trimble Connect / Revizto / inna).

**Uzasadnienie:** Klient ma już licencje w ramach umowy korporacyjnej / zespół zna platformę z poprzednich projektów / integracja z EIR klienta.

**Alternatywy rozważone:**
- Platforma Y — odrzucona (brak wsparcia IFC 4.0 / brak licencji)
- Dropbox / SharePoint — odrzucone (brak workflow statusów ISO 19650)

**Konsekwencje:**
- Szkolenie zespołu 1 dzień
- Koszt licencji w budżecie projektu
- Backup co tydzień (odpowiedzialność: BIM Manager)

---

### Źródło ciepła / chłodzenia

**Decyzja:** Pompy ciepła powietrze-woda VRF + chłodzenie klimatyzacyjne VRF.

**Uzasadnienie:**
- Sieć ciepłownicza niedostępna w rejonie
- Gaz dostępny, ale pompy ciepła dają niższy OPEX i wyższą certyfikację energetyczną (klient zainteresowany BREEAM/LEED)
- VRF pozwala na strefowanie temperatury per piętro/strefa

**Alternatywy rozważone:**
- Kotłownia gazowa — odrzucona (gorsza certyfikacja, komin na elewacji)
- Chillery wodne — odrzucone (większa inwestycja, bardziej skomplikowane serwisowanie)

**Konsekwencje:**
- Branża sanitarna: VRF do zaprojektowania przez specjalistę
- Branża elektryczna: moc przyłączeniowa 250 kW (zamiast 150 kW przy gazie)
- Lokalizacja jednostek zewnętrznych na dachu — wymaga koordynacji z konstrukcją (dociążenie)

---

### Konstrukcja — materiał

**Decyzja:** Konstrukcja żelbetowa monolityczna + stropy TERIVA w częściach biurowych.

**Uzasadnienie:**
- Standard rynkowy dla biurowców w tej skali
- Dobre parametry akustyczne i przeciwpożarowe
- Doświadczony podwykonawca lokalny
- Dopuszczalny wg MPZP

**Alternatywy rozważone:**
- Stalowa szkieletowa z żelbetowymi trzonami — odrzucona (większy koszt, trudniejsza akustyka)
- Prefabrykacja — odrzucona (brak dostawcy w regionie, długi czas dostaw)

**Konsekwencje:**
- Harmonogram budowy: 14 miesięcy (zamiast 11 dla stali)
- Mniej kolizji z instalacjami w stropach
- Łatwiejsze przyszłe modyfikacje układu ścianek działowych

---

### LOD/LOI w fazie PB

**Decyzja:** LOD 300 / LOI 300 dla wszystkich modeli branżowych w fazie PB.

**Uzasadnienie:**
- Zgodne z zaleceniami buildingSMART dla fazy projektu budowlanego
- Wystarczające do uzyskania pozwolenia na budowę
- Daje bazę do rozbudowy do LOD 400 w fazie wykonawczej (PW)

**Konsekwencje:**
- Modele branżowe muszą zawierać geometrię z prawdziwymi wymiarami (nie placeholdery)
- Atrybuty: typ pomieszczenia, powierzchnia, materiały, Uₘₐₓ dla przegród, moc dla urządzeń
- Sprawdzenie zgodności LOD/LOI przed każdą publikacją do SHARED/PUBLISHED
