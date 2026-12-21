# Charakterologia Prompt Studio

Samodzielny kreator i laboratorium testowe promptów charakterologicznych działające w całości w przeglądarce (bez własnego backendu), zintegrowane z **OpenRouter API**.

## Fundament metodologiczny

Narzędzie opiera się na klasycznej szkole charakterologii **Heymansa–Wiersmy–Le Senne’a** w ujęciu **Gastona Bergera** i pedagogiki dialogu **ks. Janusza Tarnowskiego**, z wykorzystaniem norm stenowych **H. Jarosiewicza**.

Obsługiwane wymiary:

- **Wymiary bazowe (`E · A · S/P`, normy stenowe `1–10`)**:
  - **Emocjonalność (`E / nE`)** — próg `52` (strefa średnia stenów `5–6`: `47–56`)
  - **Aktywność (`A / nA`)** — próg `59` (strefa średnia stenów `5–6`: `56–63`)
  - **Oddźwięk psychiczny (`S / P`)** — próg `59` (strefa średnia stenów `5–6`: `55–60`)
- **Pole świadomości (`L / nL`)** — skala wspólna `10–90`, próg `51` (bez przypisywania stenów `1–10`)
- **5 dyspozycji uzupełniających** — jednolita skala wspólna `10–90`, próg `51` (`>= 51` biegun wysoki, `<= 50` biegun niski, `Δ = wynik - 51`, pasma natężenia: `47–54` umiarkowane, `39–46` i `55–62` wyraźne, `10–38` i `63–90` silne — **bez stenów `1–10`**; normalizacja dawnego zapisu `PI/nPI` do `IP/nIP`):
  1. **Biegunowość Mars / Wenus (`M / V`)** — styl reagowania na różnice zdań i napięcia w relacjach
  2. **Zachłanność (`Av / nAv`)** — stosunek do zdobywania, przyswajania i gromadzenia wartości (moralnie neutralna)
  3. **Upodobania zmysłowe (`Is / nIs`)** — wrażliwość na przyjemność, estetykę, komfort i jakość doznań
  4. **Tkliwość (`T / nT`)** — współodczuwanie emocji innych ludzi (ściśle odróżniana od własnej emocjonalności `E`)
  5. **Pasja intelektualna (`IP / nIP`)** — potrzeba poznawania i wyjaśniania rzeczywistości (`nIP` nigdy nie oznacza niższej inteligencji)

## Architektura narzędzia

- **4 stałe moduły silnika (`DEFAULT_FIXED_BLOCKS`)**:
  1. Silnik obliczeniowy (normy stenowe, mechanika typów, próg `51` i matryca splotów dyspozycji uzupełniających)
  2. Pełna encyklopedia 8 typów charakteru i kanonicznych postaci (z opcją inteligentnego filtrowania w teście)
  3. Guardrails i protokół higieny zewnętrznego wsadu
  4. Formatowanie wyjściowe (`HTML` z kartami/wykresami CSS oraz czysty `MARKDOWN`) i dynamiczna checklista
- **56 klocków treści w 7 kategoriach**, w tym **2 warunkowe sekcje dyspozycji uzupełniających** (automatycznie pomijane w trybie 30 pytań, gdy brak danych o 5 skalach):
  - `m55_supplementary_dispositions` — wykres paskowy z progiem `51` oraz osobny podrozdział (`<h3>` / `###`) z mikro-sceną, darem i ceną dla każdej podanej skali
  - `m56_supplementary_interactions` — synergia, modyfikacja typu `E·A·S` i wewnętrzne napięcia między podanymi skalami
- **9 wbudowanych wzorców raportów**:
  1. **Dorosły — Raport indywidualny (16 pkt)** *(domyślny wzorzec startowy)*
  2. **Doradca — Raport ekspercki o kliencie (14 pkt)** *(uzupełniający egzemplarz warsztatowy dla doradcy)*
  3. Uczeń / Nastolatek
  4. Student / Młody Dorosły
  5. Katecheta
  6. Opinia katechetyczna — dla ucznia
  7. Wychowawca
  8. Rodzic nastolatka
  9. Dorosły / Kariera i Lider

  Wszystkie wzorce można dowolnie edytować, tworzyć własne oraz eksportować/importować w JSON.

## Poziomy długości i generowanie przez OpenRouter API

Dostępnych jest **6 poziomów długości raportu** (wybieranych zarówno w Kreatorze, jak i bezpośrednio w Testerze):

| Tryb | Zakres słów (widoczny tekst) | Domyślna strategia |
|---|---|---|
| `SKRÓCONY` | `1000–1400` sł. | 1 etap |
| `ŚREDNI` | `1400–2000` sł. | 1 etap |
| `PEŁNY` | `2500–3800` sł. | 1 etap |
| `MONOGRAFIA` | `3500–4800` sł. | 1 etap |
| `MONOGRAFIA+` | `5000–7000` sł. | 2 etapy ze scalaniem |
| `STUDIUM KOMPLETNE` | `7000–10 000` sł. | 2 etapy ze scalaniem |

Tryb **2-etapowego generowania** (`Auto`, `Zawsze 2 etapy`, `Zawsze 1 etap`) dzieli aktywne sekcje na dwie połowy, przekazuje kontekst stylów CSS, listę tytułów i końcówkę ostatniej karty z Etapu 1 do Etapu 2 i scala wynik na żywo podczas strumieniowania SSE — chroniąc przed skracaniem końcowych sekcji przez modele LLM.

Tester wspiera ponadto:
- pobieranie katalogu modeli z OpenRouter (z filtrem `:free`),
- weryfikację klucza i limitów, wybór temperatury, limitu tokenów (`Auto`, `4 096`–`65 536`), strumieniowanie SSE i przerywanie (`AbortError` z zachowaniem dotychczasowego tekstu),
- presety wymiarów dodatkowych (`Brak (30 pyt.)`, `50 pyt. (L + M/V)`, `5 uzupełniających`, `Pełne 90 pyt.`) oraz 6 niezależnych suwaków progu `51`,
- automatyczne podstawianie danych badanego z Testera (w tym opcjonalnych pól **Imię / inicjały** i **Data opracowania**) do zakładki **Podgląd Prompta** (z możliwością wyłączenia przełącznikiem *„Podstaw dane badanego z Testera”*),
- podgląd na żywo, widok kodu źródłowego, kopiowanie, pobieranie `.html` / `.md` oraz przycisk **Pogłęb opinię**.

## Uruchomienie

1. **Lokalnie**: otwórz plik [`index.html`](index.html) bezpośrednio w przeglądarce internetowej.
2. **GitHub Pages**: w ustawieniach repozytorium (`Settings → Pages`) wybierz źródło `Deploy from a branch` → `main` / `/ (root)`. Plik `.nojekyll` zapewnia bezpośrednie serwowanie strony statycznej.

## Prywatność i klucz OpenRouter API

- Aplikacja działa wyłącznie po stronie przeglądarki użytkownika.
- Klucz **OpenRouter API** wpisuje się w panelu Testera; jest on opcjonalnie zapisywany lokalnie w `localStorage` przeglądarki (pod osobnym kluczem), **nigdy nie trafia do repozytorium, stanu aplikacji ani eksportu konfiguracji JSON**.
- Konfiguracja wzorców, klocków i silnika jest zapisywana lokalnie w przeglądarce z automatyczną migracją wersji (`engineVersion: 31`).
