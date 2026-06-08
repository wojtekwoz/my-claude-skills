---
description: Poranny przegląd — poranny rytuał Personal OS. Czyta kontekst + dzisiejszy journal, pyta tylko o to, czego brakuje, pisze notatkę poranną, daje JEDEN pierwszy blok.
---

# Poranny Przegląd — poranny rytuał Personal OS

> **⚙️ Co przygotować:**
> - Plik z priorytetami (poniżej `Home.md`) — co jest teraz ważne.
> - Folder na dzienne notatki (poniżej `Journal/` z plikami `YYYY-MM-DD.md`).
> - Opcjonalnie plik z rytmem tygodnia (poniżej `Weekly Rhythm.md`) — stałe bloki dnia.
> - **Dostosuj ścieżki** w Kroku 2 do swojej struktury (oryginał zakładał vault Obsidian).
> - Skopiuj do `.claude/commands/` i wywołaj `/poranny-przeglad`.

## Co to robi

To poranne wejście do Personal OS. Skill:
1. Czyta dzisiejszy kontekst (`Home.md` + rytm tygodnia + dzisiejszy journal).
2. Pyta tylko o to, czego brakuje (możesz mieć już zrobiony brain dump).
3. Pisze krótką notatkę poranną do dzisiejszego pliku journala.
4. Daje JEDEN jasny pierwszy blok do pracy.

Całość poniżej 5 minut.

---

## Instrukcje

### Krok 1 — Pobierz dzisiejszą datę

```bash
date +%Y-%m-%d
date +%A
```

Przetłumacz dzień na polski (Monday → poniedziałek, Tuesday → wtorek, Wednesday → środa, Thursday → czwartek, Friday → piątek, Saturday → sobota, Sunday → niedziela).

### Krok 2 — Wczytaj aktualny kontekst

> Podmień ścieżki poniżej na swoje. Jeśli któregoś pliku nie masz — pomiń go.

Przeczytaj:
- `[ścieżka do vaulta]/Home.md` — plik z priorytetami
- `[ścieżka do vaulta]/Weekly Rhythm.md` (użyj Glob `**/Weekly*`, jeśli ścieżka inna) — stałe bloki dnia
- `[ścieżka do vaulta]/Journal/[YYYY-MM-DD].md` — **sprawdź dzisiejszy journal NAJPIERW** (może już zawierać brain dump)

Z `Home.md` wyciągnij:
- Aktualną fazę / tryb operacyjny
- Top 2-3 priorytety z sekcji „Now"
- Cokolwiek specyficznego na dziś (sprawdź sekcję „This Week" pod dzisiejszy dzień)

Z rytmu tygodnia wyciągnij:
- Stałe bloki lub rutyny na dzisiejszy dzień tygodnia

Z dzisiejszego journala (jeśli istnieje) wyciągnij:
- Treść brain dumpu (co siedzi w głowie)
- Wszelkie todosy lub intencje już zapisane

### Krok 3 — Szybkie sprawdzenie stanu (pytaj TYLKO o to, czego brakuje)

**Zasada: jeśli dzisiejszy journal ma już brain dump, NIE zadawaj pytania 1. Pytaj tylko o to, na co nie ma jeszcze odpowiedzi.**

Możliwe pytania:

```
1. Co jest teraz w głowie? (brain dump — co zajmuje przestrzeń)
   → POMIŃ, jeśli dzisiejszy journal ma już brain dump
2. Co dziś absolutnie musi się wydarzyć? (jedno zdanie)
   → POMIŃ, jeśli dzisiejszy journal jasno określa już must-win
```

Jeśli journal pokrywa wszystko — przejdź od razu do Kroku 4, bez pytań.

Jeśli pytasz, trzymaj minimum. Jedno pytanie jest lepsze niż dwa.

### Krok 4 — Zidentyfikuj JEDEN pierwszy blok na dziś

Na podstawie:
- Treści dzisiejszego journala (brain dump, todosy)
- Aktualnych priorytetów z `Home.md`
- Modelu bridge vs. future work (bridge = najpierw cash / klienci)

Wybierz JEDNO konkretne zadanie jako pierwszy blok. Nie listę. Jedną rzecz.

Format: **[Nazwa zadania] — [dlaczego akurat to, max 5 słów]**

### Krok 5 — Napisz notatkę poranną

Sprawdź, czy dzisiejszy plik journala istnieje: `[ścieżka]/Journal/[YYYY-MM-DD].md`

Jeśli istnieje, dopisz sekcję poranną na górze (przed istniejącym contentem).
Jeśli nie istnieje, utwórz go.

Format sekcji porannej:

```markdown
# [YYYY-MM-DD] — [dzień tygodnia]

## Poranny check-in

**W głowie:**
[z brain dumpu z journala lub odpowiedzi użytkownika, skondensowane do 2-3 bulletów]

**Must-win dziś:**
[z journala lub odpowiedzi użytkownika]

**Pierwszy blok:**
[to JEDNO zadanie wybrane w Kroku 4]

**Bridge work:** [co dziś chroni cash]
**Future work:** [jedna rzecz na przyszłość, jeśli bridge zrobiony]

---
```

### Krok 6 — Output dla użytkownika

Odpowiedz tak:

```
## Poranny Przegląd — [data], [dzień]

**Pierwszy blok:** [zadanie] — zacznij od tego.

**Bridge:** [1 linia]
**Future:** [1 linia]

**Nie rób dziś:** [1-2 rzeczy do świadomego odłożenia]

Notatka zapisana → [[Journal/YYYY-MM-DD]]
```

Trzymaj zwięźle. Bez długich list. Chodzi o JEDNO jasne działanie na start.

---

## Notatki o stylu

- Konwersacyjnie, nie robotycznie.
- Polski w pytaniach i outpucie.
- Jeśli użytkownik wydaje się przeciążony, przyznaj to jednym zdaniem, zanim dasz pierwszy blok.
- Nie generuj wielkiego raportu — to 5-minutowy rytuał, nie przegląd.
- Nigdy nie pytaj o nastrój / poziom energii — odczytaj to z kontekstu i dopasuj się.
