# Źródła (raw) — celowo NIEporządne

- `teams-transcript.docx` — zrzut z kilku spotkań i czatów Teams. **PM** wyławia z tego
  kandydujące funkcje (build options), ustala priorytet i wybiera, co budujemy najpierw.
- `reminder-rules.xlsx` — stary rulebook w Excelu (sprzeczności, puste wiersze). **BA** → reguły.
- `requirements-BRD.docx` — luźne notatki Sales Ops (uzupełnienie).

## Dlaczego nie zostawiamy .xlsx/.docx jako jedyne źródło?
Git nie różnicuje plików binarnych, a Copilot słabo je czyta. **Wzorzec:** wyeksportuj
treść do tekstu (CSV/Markdown) obok oryginału — wtedy Copilot czyta, a Git widzi zmiany.

Dane przykładowe (syntetyczne): `../../data/invoices.csv`, `../../data/customers.csv`.
