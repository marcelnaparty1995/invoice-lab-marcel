# AGENTS.md — Przypominajka o fakturach (Invoice Reminder)

Wspólny standard reguł repo. Czytają go agenci (GitHub Copilot, Factory.ai,
Augment Code). Trzymaj plik krótki (≤ ~150 linii) — każda linia ma zmieniać
zachowanie agenta. Reszta kontekstu jest w `docs/`.

## O projekcie
Usługa wysyła e-mail z przypomnieniem, gdy faktura jest po terminie.
Role: PM (intencja), BA (reguły domeny), QA (kryteria akceptacji).

## Stack
- .NET 8 Web API + SQL Server 2022; testy: xUnit.
- Logika domenowa w warstwie API (`src/reminders`), nie w bazie.

## Konwencje
- Kontroler cienki: walidacja + delegacja do serwisu.
- Pieniądze w typie `decimal` — nigdy `float`. Zaokrąglenie half-up, 2 miejsca.
- Daty liczymy w strefie klienta; „dni po terminie” = dni KALENDARZOWE (zob. ADR-0003).
- Nazewnictwo: PascalCase typy, camelCase zmienne.

## Bezpieczeństwo
- Zero sekretów w repo. Dane testowe = syntetyczne.
- Nigdy nie pokazuj danych innego klienta (izolacja tenantów).
- Każda wysyłka przypomnienia zapisuje rekord audytu.

## Zapytaj najpierw (czego agent nie decyduje sam)
- Zmiany modelu danych i migracje.
- Treść maili do klientów, progi i częstotliwość przypomnień.
- Dane wrażliwe, autoryzacja, integracje z pocztą.

## Wiedza domenowa
- Słownik: `docs/glossary.md`
- Słownik danych: `docs/data-dictionary.md`
- Reguły (źródło): `docs/source/` (Excel/Word → wyeksportowane do CSV/MD)
- Decyzje: `docs/adr/` · Mapa: `docs/architecture.md`

## Utrzymanie
- Gdy agent dwa razy popełni ten sam błąd — dopisz tu jedną regułę.
