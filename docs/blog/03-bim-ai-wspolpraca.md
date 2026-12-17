# BIM i AI — od modelu 3D do rozumienia projektu

*Data: 2026-12-18*
*Autor: AEC Claude Starter contributors*

BIM w Polsce wciąż jest bardziej hasłem niż praktyką. Zamawiający publiczny czasami wymaga, biura próbują, podwykonawcy mówią „zrobię Wam ten plik IFC za 5 tys. dodatkowych". Jednocześnie w świecie AI dzieje się rewolucja — modele językowe potrafią czytać dokumentację, pisać kod, analizować dane. Pytanie: **jak to połączyć sensownie, bez marketingowego bełkotu?**

Ten wpis to perspektywa praktyka — co faktycznie da się zrobić łącząc BIM z AI w 2026 r., czego oczekiwać od tej kombinacji, a czego nie.

## Co to w ogóle znaczy — „BIM + AI"

Trzy warstwy:

**Warstwa 1 — geometria i grafika**
Generowanie wariantów koncepcyjnych, renderowanie, upscaling tekstur. To, co robią narzędzia typu MidJourney, Stable Diffusion, Spacemaker. **To jest ciekawe, ale marginalne** w fazie wykonawczej — kompozycja i estetyka to decyzje projektowe, które AI może zilustrować, ale nie może podjąć za Ciebie.

**Warstwa 2 — dane i workflow**
AI jako asystent, który czyta Twoje modele IFC, walidował atrybuty, pilnuje konsystencji nazewnictwa, generuje raporty koordynacyjne, pomaga pisać BEP. Tu jest największa, **praktyczna, policzalna wartość** — i o tym będzie reszta wpisu.

**Warstwa 3 — automatyzacja projektowania**
„Dam AI program funkcjonalny, dostanę model budynku". To wciąż **marketing**. Są eksperymenty (Finch 3D, Autodesk Forma, Hypar), ale żadne nie generuje projektu, który złoży się w urzędzie. Może kiedyś — dziś nie.

## Praktyczny setup: Claude Code + model IFC

Założenia:
- Masz model IFC w pliku (eksport z Revit, ArchiCAD, BricsCAD BIM)
- Masz lokalnie zainstalowany Python + bibliotekę `ifcopenshell`
- Masz Claude Code w folderze projektu

Przykładowe zadania, które możesz zlecić asystentowi BIM-Manager:

### A. Walidacja nazewnictwa plików

```text
@AEC-BIM-Manager przejrzyj folder modeli IFC w projekcie X. 
Sprawdź czy nazwy są zgodne z konwencją ISO 19650-2 (format PROJEKT-ORIGINATOR-VOL-LEV-TYPE-ROLE-NUM).
Wygeneruj raport z plikami błędnymi i sugestie poprawek.
```

Claude uruchomi skill `/bim-nazewnictwo`, przejdzie przez wszystkie pliki, wygeneruje tabelę. **Czas: 2-3 minuty na 200 plików.** Ręcznie: 2 godziny.

### B. Analiza atrybutów modelu

```text
@AEC-BIM-Manager otwórz plik `model-architektura.ifc` przez ifcopenshell.
Policz ile pomieszczeń ma wypełniony atrybut 'Powierzchnia' i 'Funkcja'.
Zwróć listę pomieszczeń bez atrybutów — do uzupełnienia przez projektanta.
```

Claude pisze Python z `ifcopenshell`, uruchamia go, raportuje wyniki. **Oszczędność:** sam nie musisz pamiętać API biblioteki.

### C. Generowanie BEP na bazie EIR klienta

```text
@AEC-BIM-Manager masz EIR od klienta (plik `EIR-klient.pdf`). 
Przeczytaj go, wylistuj wymagane dostawy informacji (LOD/LOI/formaty),
wygeneruj szkielet BEP odpowiadający na te wymagania.
```

Claude czyta PDF, wyciąga strukturę, generuje `BEP-draft.md`. **Oszczędność:** 1-2 godziny ręcznego czytania + strukturyzowania.

### D. Clash detection — raport dla zespołu

AI samo nie zrobi clash detection (to robi Navisworks / Solibri / Revizto / BIMcollab), **ale może pomóc interpretować raport**:

```text
Oto plik raportu BCF z 247 kolizjami. 
Pogrupuj po branżach, znajdź top 10 najbardziej krytycznych 
(te, które dotyczą konstrukcji nośnej lub ewakuacji), 
wygeneruj listę zadań do koordynacji na jutro.
```

Claude analizuje strukturę BCF (to XML), grupuje, generuje tabelę zadań z priorytetami. **Oszczędność:** z 2h manualnej analizy do 10 minut.

## Gdzie AI się przydaje w ISO 19650

ISO 19650 opisuje procesy — a procesy opisane tekstem łatwo podlegają automatyzacji z pomocą modeli językowych:

| Element ISO 19650 | Jak pomaga AI |
|---|---|
| **BEP** (BIM Execution Plan) | Generowanie, aktualizacja, dopasowanie do EIR |
| **TIDP / MIDP** | Konsolidacja wkładów od zespołów, priorytyzacja |
| **CDE workflow** | Sprawdzanie statusów plików, przypomnienia przed deadline |
| **QA / QC modeli** | Walidacja nazewnictwa, atrybutów, kompletności |
| **Audyty informacyjne** | Raporty zgodności z BEP |
| **Dokumentacja decyzji** | Log zmian, uzasadnienia, konsekwencje |

**Co AI nie zrobi:**
- Nie podejmie decyzji o LOD/LOI za zespół
- Nie wymodeluje za Ciebie
- Nie zbuduje relacji z klientem i zespołem

## Pułapki, których unikać

**Pułapka 1: „AI czyta mój IFC"**
Modele AI nie „widzą" geometrii 3D. Czytają metadane, atrybuty, relacje między obiektami. Jeśli Twój model nie ma dobrych atrybutów — AI nic nie wyciągnie.

**Pułapka 2: „AI mi zrobi koordynację"**
AI pomaga interpretować wyniki clash detection, ale samo detekcji nie robi. Zostaw to narzędziom specjalistycznym.

**Pułapka 3: „Dam modelom IFC do API i AI mi wszystko powie"**
Prywatność. Modele mogą zawierać wrażliwe dane klienta. Przed wysłaniem do chmury — anonimizacja albo pracuj lokalnie.

**Pułapka 4: „AI zastąpi BIM managera"**
Nie. BIM manager to rola koordynacyjna — relacje z klientem, zespołem, dostawcami, decyzje strategiczne. AI zastępuje część pracy dokumentacyjnej. To różnica.

## Roadmapa na 2027

Jeśli zaczynasz dziś:
1. **Grudzień 2026:** Ustaw Claude Code + jeden model do testów + skill walidacji nazewnictwa
2. **Styczeń 2027:** Dodaj integrację `ifcopenshell` dla analizy atrybutów
3. **Luty 2027:** Pilotażowy BEP generowany przez asystenta na nowym projekcie
4. **Marzec 2027:** Automatyzacja raportów koordynacyjnych z BCF
5. **Kwiecień-maj:** Szkolenie zespołu, ustandaryzowanie workflow

W pół roku masz **narzędzie, którego konkurencja nie ma** — i co kluczowe, **zbudowane pod Ciebie**, nie kupione gotowe od vendora.

## Podsumowanie

BIM + AI w 2026 to nie jest magia. To jest **suma małych automatyzacji**, które odzyskują godziny tygodniowo. Największa wartość: **praca informacyjna** (raporty, dokumenty, walidacje), nie **praca twórcza** (projektowanie, modelowanie).

Zacznij od prostego — walidacja nazewnictwa, generowanie BEP. Skaluj. Nie licz na „AI zrobi mi BIM" — licz na „AI pomoże mi lepiej prowadzić BIM".

Repo [AEC Claude Starter](../..) ma skill `/iso19650-cde` i asystenta `@AEC-BIM-Manager` do zaadoptowania. Fork, rozbuduj, podziel się efektem.
