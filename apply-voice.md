---
description: Przepuść draft przez filtr Twojego głosu — dostaniesz poprawioną wersję w Twoim stylu
---

# Apply Voice

> **⚙️ Co przygotować:**
> - Plik referencyjny z opisem Twojego głosu — jak piszesz, czego unikasz, przykłady przed/po. Wskaż go w Kroku 1 poniżej.
> - Bez tego pliku skill zadziała na ogólnych zasadach, ale nie złapie *Twojego* stylu — to jest cały sens tej komendy.
> - Skopiuj do `.claude/commands/`. Wklej draft i wywołaj `/apply-voice`.

Użytkownik podaje draft tekstu (post, mail, wiadomość). Twoim zadaniem jest przepuścić go przez filtr jego głosu i zwrócić poprawioną wersję.

## Krok 1 — Załaduj referencję

Przeczytaj: `[ścieżka do pliku z opisem Twojego głosu]` (np. `99 Systems/voice.md`).

> Jeśli plik nie istnieje, poproś użytkownika o 3-5 zdań o jego stylu albo o link do przykładowych tekstów, zanim ruszysz dalej.

## Krok 2 — Analiza draftu

Zidentyfikuj, co nie pasuje do głosu użytkownika:
- Za długie zdania?
- Corporate speak?
- Za formalne otwarcie / zamknięcie?
- Zbędne wstępy?
- Brakuje konkretnego przykładu lub liczby?
- Za dużo emotikonów albo za mało luzu?

## Krok 3 — Poprawiona wersja

Zwróć poprawiony tekst. Zasady:
- Zachowaj treść i intencję — zmieniasz tylko głos, nie content.
- Skróć o ~30%, jeśli da się bez straty sensu.
- Zamień formalne zwroty na casualowe.
- Dodaj jeden konkret / przykład, jeśli brakuje.
- Jeden emoji max (chyba że oryginał miał więcej i to działało).
- Nie dodawaj pytania, jeśli go nie było — chyba że naturalnie pasuje.

## Krok 4 — Krótkie wyjaśnienie

Po poprawionym tekście: 2-3 bullety, co zmieniłeś i dlaczego. Bez rozpisywania się.

## Użycie

Użytkownik wkleja draft i pisze `/apply-voice` — model zwraca poprawioną wersję.
