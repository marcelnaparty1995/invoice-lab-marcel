# Mapa architektury

| Obszar           | Lokalizacja      | Uwagi                                   |
|------------------|------------------|-----------------------------------------|
| API / endpointy  | `src/api`        | cienkie kontrolery, walidacja wejścia   |
| Logika przypomnień | `src/reminders`| kiedy i komu wysłać, progi, eskalacja   |
| Dokumentacja     | `docs`           | słownik, reguły, ADR                    |
| Źródła reguł     | `docs/source`    | Excel/Word + eksport CSV/MD             |

Zasada: logika w warstwie API, nie w bazie (ADR-0001). Dni po terminie = kalendarzowe (ADR-0003).
