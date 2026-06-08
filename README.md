# Zestaw skilli (slash commands) — wozu

Zestaw moich komend dla Claude Code / Cursor, przerobionych na **szablony** — możesz ich używać u siebie po wypełnieniu kilku placeholderów. Każdy plik ma na górze sekcję **„⚙️ Co przygotować"**, która mówi czego skill potrzebuje, zanim zadziała.

## Jak zainstalować

1. Skopiuj wybrane pliki `.md` do folderu `.claude/commands/` w swoim projekcie albo vaulcie
   (globalnie: `~/.claude/commands/`).
2. Wypełnij placeholdery w nawiasach kwadratowych — `[tak wygląda placeholder]`.
3. Wywołaj komendę nazwą pliku, np. `/journal-stoic`, `/linkedin-post`.

> Placeholdery to wszystko w `[nawiasach]` oraz bloki oznaczone `> Wypełnij...`. Dopóki ich nie ustawisz, skill będzie działał „na sucho".

## Co jest w zestawie

| Plik | Co robi | Czego wymaga |
|---|---|---|
| `journal-stoic.md` | Stoicka analiza brain dumpu — tryb **doradcy**, daje 1-2 konkretne akcje | Folder z notatkami (journal) + krótki kontekst o Tobie |
| `journal-session.md` | Sesja refleksyjna — tryb **facilitatora**, Socratic + soczewka stoicka, sam dochodzisz do wniosków | Folder z notatkami + opcjonalny plik na insighty |
| `poranny-przeglad.md` | Poranny rytuał — czyta kontekst, pisze notatkę poranną, daje **jeden** pierwszy blok | Plik z priorytetami (`Home.md`) + folder journal |
| `linkedin-post.md` | Pisanie posta na LinkedIn w 6 krokach — od brain dumpu do gotowca | Nic obowiązkowo; opcjonalnie plik z Twoim głosem |
| `apply-voice.md` | Przepuszcza dowolny draft przez filtr **Twojego** głosu | Plik referencyjny z opisem Twojego stylu |
| `weekly-review.md` | Cotygodniowy 7-stopniowy przegląd (ADHD-friendly, wg Carl Pullein) | Struktura vaulta + opcjonalnie integracje (kalendarz, taski) |
| `post-call.md` | Po rozmowie 1:1 / mentoringowej — aktualizuje notatki w jednym kroku *(zanonimizowane)* | Folder na notatki ze spotkań |
| `product-review.md` | Przegląd produktu jak fractional co-founder — funnel, drop-offy, 3 akcje *(uniwersalne)* | Plik produktu + dostęp do analityki |

## Osobno: polskagurom

`polskagurom` (korekta polskiego tekstu, anti-slop, kalki z angielskiego) **nie jest tutaj** — jest opublikowany jako osobny, gotowy skill na GitHubie:

👉 **https://github.com/wojtekwoz/polskagurom**

Instalacja i instrukcja są w repo. To najbardziej uniwersalny z całej paczki — działa od ręki, bez konfiguracji.

## Czego tu świadomie nie ma

- **aerofleet / aerofleet-brief** — komendy przywiązane do jednego konkretnego projektu, bezużyteczne poza nim.
- Prywatne dane (imiona, moje produkty, ścieżki do mojego vaulta) — wycięte i zamienione na placeholdery.

## Uwaga o ścieżkach i integracjach

Oryginały zakładały konkretną strukturę vaulta (Obsidian) i integracje przez MCP (Google Calendar, Todoist, Umami). W szablonach zostawiłem te miejsca jako placeholdery. Jeśli nie masz danej integracji — skill nadal działa, po prostu pomiń ten krok albo wklej dane ręcznie.
