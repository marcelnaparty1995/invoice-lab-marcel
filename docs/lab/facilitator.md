# Notatki prowadzącego + klucz odpowiedzi

## Model pracy: INDYWIDUALNIE wg roli
Każdy uczestnik wybiera rolę (PM/BA/QA) i pracuje na własnej kopii repo
(„Use this template"). Wszyscy robią pełną pętlę: piszą → delegują → przeglądają.
Trójki tylko jako zapas (np. nieparzyste grupy).

## Timing (90 min labów)
5 setup · 25 lab wg roli · 25 pogłębienie · 20 przegląd PR + „Łowca luk" · 10 share-back.

## Klucz: ukryte sprzeczności i luki (do „polowania")
1. Dni robocze vs kalendarzowe — Excel (Reminder Rules, notatka E5) mówi „business days";
   transcript nie rozstrzyga; ADR-0003 ustala: KALENDARZOWE.
2. 0 dni po terminie (faktura 1004, termin dzisiaj) — nieokreślone.
3. Płatność częściowa (1003) — Excel „Exceptions" = UNRESOLVED.
4. Faktura sporna (1007) — transcript: „chyba pauzujemy", nigdzie nie zapisane.
5. Opt-out (1005) — ustalone (pomijamy), ale nie wszędzie spisane.
6. Brak szablonu DE (1006) — Excel „Email Templates": DE = „(brak)".
7. Kwota < 50 (1009) — Excel: „maybe skip", UNRESOLVED.
8. Faktura opłacona (1008) — musi NIE dostać przypomnienia (pułapka regresji).
9. Duplikat języka „PL" vs „polski" — słownik powinien ujednolicić.

## Nagrody / grywalizacja
- 🏆 „Łowca luk": najwięcej trafnych luk. 🏆 „Najlepszy prompt": najkrótszy z dobrym wynikiem.
- Szybka rundka: każda rola pokazuje 1 wynik.

## Gdy coś nie działa
- Brak Copilota/agenta: tryb demo — prowadzący deleguje na ekranie.
- Agent nie otwiera PR: użyjcie czatu repo i poproście o „plan + diff".
