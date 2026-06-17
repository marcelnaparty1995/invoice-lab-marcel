# GenAI Lab — Przypominajka o fakturach (GitHub + Copilot)

Repozytorium-szablon do 3-godzinnego warsztatu dla ról nietechnicznych
(**PM · BA · QA**). Jeden projekt, prawdziwy GitHub, prawdziwy Copilot.

**Scenariusz:** usługa wysyła e-mail z przypomnieniem, gdy faktura jest po terminie.

## Jak zacząć (uczestnik)
1. Kliknij **Use this template** → utwórz własną kopię repo (lub dołącz do wspólnego).
2. Otwórz **`docs/lab/README.md`** i wybierz rolę (BA → PM → QA).
3. Materiały wejściowe są w `docs/source/` (Excel + Word) i `data/` (CSV).
4. Pracujcie w trójkach; na końcu wspólnie przejrzyjcie draft PR od agenta.

## Co jest w środku
| Ścieżka | Po co |
|---------|-------|
| `AGENTS.md` | reguły repo dla agenta (JAK pracujemy) |
| `.github/copilot-instructions.md` | instrukcje repo dla Copilota |
| `.github/instructions/` | reguły per ścieżka (`src/api/**`) |
| `.github/ISSUE_TEMPLATE/` | „złoty" szablon issue (PM/BA/QA) |
| `docs/glossary.md`, `docs/data-dictionary.md` | słownik domeny i danych |
| `docs/architecture.md`, `docs/adr/` | mapa i decyzje (np. dni kalendarzowe) |
| `docs/source/` | **surowe** materiały: Excel rulebook + Word BRD |
| `docs/lab/` | instrukcje labów (BA/PM/QA) + notatki prowadzącego |
| `data/` | dane przykładowe (z przypadkami brzegowymi) |
| `.vscode/mcp.json` | przykład: MCP = konfiguracja, nie dane |

## Excel/Word w GitHub — jak należy
`.xlsx`/`.docx` to pliki binarne: Git ich nie różnicuje, Copilot słabo je czyta.
**Wzorzec:** trzymaj oryginał, ale wyeksportuj treść do tekstu (CSV/Markdown) —
wtedy widać zmiany i agent może z tym pracować. To robi BA w Labie 1.

> Dane są **syntetyczne**. Materiał szkoleniowy. Licencja: MIT.
