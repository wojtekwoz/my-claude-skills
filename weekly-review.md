---
description: Cotygodniowy 7-stopniowy przegląd — celebrate → process inboxes → brain dump → review projects → look ahead → plan → time-block
---

# Weekly Review

> **⚙️ Co przygotować:**
> - Plik z aktywnymi projektami / priorytetami (poniżej `Home.md`).
> - Folder z dziennymi notatkami (poniżej `Journal/`).
> - Folder „inbox" na rzeczy do przetworzenia (poniżej `00 Inbox/`).
> - **Opcjonalnie** integracje przez MCP: kalendarz (np. Google Calendar), menedżer zadań (np. Todoist), poczta. Bez nich pomiń odpowiednie podkroki albo wklejaj dane ręcznie.
> - **Dostosuj nazwy folderów i listę inboxów** do swojego systemu — oryginał był pod vault Obsidian + ADHD.
> - Skopiuj do `.claude/commands/` i wywołaj `/weekly-review`.

7-stopniowy przegląd inspirowany Carlem Pulleinem, zaadaptowany pod ADHD.

**Cap czasowy:** 90 min pierwsze podejście, 45 min docelowo. Jeśli przekraczasz — przerwij i dokończ następnym razem. Niedokończony review > brak review.

## ⚠️ Złota zasada (ADHD critical)

**Clarify, don't do.** Podczas review tylko zamieniasz capture → task w odpowiednim miejscu. NIE odpowiadasz na maile, NIE robisz „szybkich" rzeczy, NIE zaczynasz pracy nad zadaniem. Inaczej review puchnie do 3h i nigdy go nie zrobisz.

Jedyny wyjątek: rzecz < 2 min ORAZ jej wykonanie zwalnia umysł na resztę review (np. odpisanie „ok" komuś, kto czeka).

---

## Krok 1 — Celebrate (5 min)

Cel: zobaczyć, ile zrobione, nie tylko ile zostało. ADHD chronicznie nie docenia outputu.

Pokaż użytkownikowi:
- **Z kalendarza (ostatnie 7 dni):** wszystkie calle, warsztaty, eventy, spotkania (np. Google Calendar MCP — `get_events` od `T-7d`).
- **Z plików projektów (aktywne w `Home.md`):** zadania `[x]` zaznaczone w tym tygodniu.
- **Z journala:** liczba sesji w `Journal/` w tym tygodniu.

Format: krótka lista, nie analiza. Po prostu „oto, co dowiozłeś".

Zapytaj: „Co z tego dało Ci najwięcej satysfakcji?" — jedna odpowiedź, nie esej.

---

## Krok 2 — Process inboxes (15-25 min) ⚡ NAJWAŻNIEJSZE

Dla każdego inboxu: **clarify każdy item → przenieś w odpowiednie miejsce LUB usuń.**

Przejdź razem z użytkownikiem po kolei. Typowe źródła (zostaw tylko te, których używasz):

### a) Menedżer zadań — Inbox
- Pobierz wszystkie taski z Inbox (np. Todoist MCP).
- Dla każdego: do projektu? Someday? delete? Czy to task, czy idea (jeśli idea → folder na pomysły).
- Jeśli > 30 itemów: rób w batchach po 10, nie wszystko naraz.

### b) Folder `00 Inbox/` w vaulcie
- Lista plików. Dla każdego: gdzie należy?
- Przenieś do właściwego folderu LUB zarchiwizuj.

### c) Notatki journala z ostatnich 7 dni
- Glob: `Journal/[ostatnie 7 dni].md`
- W każdej szukaj: action items, decyzje, otwarte pętle.
- Wyciągnij do menedżera zadań / projektu / `Home.md` (z pytaniem przed dodaniem do `Home`).

### d) Poczta (jeśli chcesz)
- Tylko unread + flagged za ostatnie 7 dni.
- „Czy potrzebny action item?" → task.
- NIE odpisuj teraz (złota zasada).

### e) Społeczność / inne kanały — manual check
- Sam wejdź i sprawdź. Model pyta: „są jakieś otwarte rzeczy stamtąd, które trzeba dodać?".

---

## Krok 3 — Brain dump (5 min)

Zapytaj: „Co Ci jeszcze chodzi po głowie? Wszystko, co przyszło podczas review, wszystko, czego zapomniałeś capture'ować."

Przyjmij brain dump → każdy item routuj jak w Kroku 2 (task / idea / notatka projektowa / nic).

---

## Krok 4 — Review projects (10-15 min)

Przejdź przez **tylko aktywne projekty z `Home.md`** (nie wszystkie).

Dla każdego pliku projektu:
- Sprawdź taski `[ ]` — czy nadal aktualne? Jeśli nie → odhacz lub usuń.
- Czy projekt nadal aktywny? Jeśli stoi > 2 tyg → zaproponuj ruch do Someday lub Archive.
- Czy są nowe rzeczy z Kroku 2/3 do dodania? (z pytaniem)

**Nie czytaj Archive. Nie czytaj Someday.** Tylko aktywne.

---

## Krok 5 — Look ahead (5 min)

- **Kalendarz następne 7 dni:** wszystkie eventy + deadline'y.
- **Menedżer zadań — widok Upcoming:** taski z due date w przyszłym tygodniu.
- Zapytaj: „Czy każdy event/deadline ma przygotowanie? (np. warsztat → masz materiały? Call → wiesz po co?)".
- Jeśli brakuje przygotowania → task.

---

## Krok 6 — Plan + tematy (5 min)

Jeśli masz osobny rytuał poranny (`/poranny-przeglad`), tutaj tylko:
- Jaki jest **must-win** na poniedziałek?
- Jaki pierwszy blok w poniedziałek rano?

**Opcjonalnie — tematy na cały tydzień (np. content):**
Jeśli Twój poranny blok to powtarzalna praca (pisanie, nagrania), wybierz TERAZ 5-6 konkretnych tematów na nadchodzący tydzień — po jednym na blok. Konkret, nie kategoria — np. „wątek: jak ustawiłem 2h deep work mimo ADHD", nie „pisanie". Zapisz listę w niedzielnym pliku journala; poranny rytuał bierze stąd kolejny temat każdego ranka.

---

## Krok 7 — Time-block (opcjonalne, 5 min)

Jeśli masz plik z rytmem tygodnia (stałe bloki):
- Czy są **dodatkowe ważne bloki** na ten tydzień?
- Jeśli tak → wpisz do kalendarza (np. `manage_event`).
- Jeśli nie → pomiń.

---

## Output końcowy

Po wszystkich krokach pokaż krótkie podsumowanie:

```markdown
# Weekly Review — [data]

## ✅ Dowiezione (top 5)
[najważniejsze rzeczy z Kroku 1]

## 📥 Inbox processed
- Menedżer zadań: X → Y items
- Vault Inbox: X plików → przeniesione/zarchiwizowane
- Journal action items wyciągnięte: N

## 🔴 Stalled / killed
[projekty przeniesione do Someday/Archive]

## ⚡ Top 3 na przyszły tydzień
1. [...]
2. [...]
3. [...]

## 📅 Look ahead — co wymaga przygotowania
[eventy/deadline'y bez przygotowania]

## 💡 Jedna obserwacja
[jeden pattern lub insight]
```

---

## Zasady stałe

- **Clarify, don't do** — patrz złota zasada.
- **Time-box per step** — jeśli któryś krok się ciągnie, ucinaj. Niedoskonałe > niezrobione.
- **Nie dodawaj nic do `Home.md` bez pytania.**
- **Jeśli inbox ma > 50 itemów** — zrób tylko top 20 najnowszych, reszta następnym razem.
- **Pierwsze podejście będzie chaotyczne** — to OK. Cel: ukończyć cały loop raz, nie zrobić go perfekcyjnie.

## Użycie

```
/weekly-review
```

Sobota rano lub piątek pod wieczór. Same time, every week — żeby został rytuałem.
