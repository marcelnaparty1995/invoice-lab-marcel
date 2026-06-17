# Laby — indywidualnie, według roli (PM · BA · QA)

**Projekt:** „Przypominajka o fakturach" — usługa wysyła e-mail, gdy faktura po terminie.

## Jak pracujemy
Każdy pracuje **indywidualnie** w swojej roli, na **własnej kopii repo**
(„Use this template"). Każdy przechodzi pełną pętlę dla swojej roli:
piszesz → „Assign to Copilot" (draft PR) → przeglądasz wynik.

- **PM** → `01-pm.md` · **BA** → `02-ba.md` · **QA** → `03-qa.md`
- Wszyscy pracują na tym samym projekcie, ale każdy na swojej kopii.

## Narzędzia: tylko przeglądarka
Bez terminala i instalacji. **github.com** (repo, upload, issue, PR, merge)
i **github.com/copilot** („Assign to Copilot" — agent w chmurze).

## Wgrywanie pliku (Excel/Word) — 4 kliknięcia
W repo: **Add file ▸ Upload files** → przeciągnij plik → krótki opis → **Commit changes**.
To jest commit — bez terminala.

## Materiały wejściowe (celowo niedoskonałe!)
- `docs/source/teams-transcript.docx` — zrzut spotkań/czatów (**PM**: opcje + priorytet)
- `docs/source/reminder-rules.xlsx` — stary rulebook (**BA**: reguły)
- `docs/source/requirements-BRD.docx` — luźne notatki (uzupełnienie)
- `data/invoices.csv`, `data/customers.csv` — dane z przypadkami brzegowymi (**QA**)

## Rytm (ok. 90 min, równolegle)
| Czas | Krok |
|------|------|
| 5 min | Każdy: „Use this template" → własna kopia repo |
| ~25 min | Twój lab wg roli (PM / BA / QA) — pełna pętla do draft PR |
| ~25 min | Pogłębienie: druga iteracja / przypadki brzegowe |
| 20 min | Przegląd PR przy bramce + „Łowca luk" 🏆 |
| 10 min | Share-back: po jednym wyniku z każdej roli |

> Trójki (zapas): jeśli wolicie, jedna osoba na rolę — ale każdy i tak robi pełną pętlę.
