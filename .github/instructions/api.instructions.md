---
applyTo: "src/api/**"
---
# Reguły dla warstwy API (src/api/**)

- Kontroler cienki: walidacja wejścia + delegacja do `src/reminders`.
- Jawne kody błędów; brak wycieku danych innego klienta.
- Kwoty w `decimal`. Odpowiedzi zgodne ze słownikiem danych.
