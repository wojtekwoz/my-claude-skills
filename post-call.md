---
description: Po rozmowie 1:1 (mentoring / coaching / klient) — zaktualizuj wszystkie notatki w jednym kroku
---

# Post-Call Update

> **⚙️ Co przygotować:**
> - Folder na notatki o ludziach, z którymi się spotykasz (poniżej `People/` — np. mentee, klienci, członkowie zespołu). Jeden plik = jedna osoba.
> - Folder na notatki ze spotkań (poniżej `Sessions/`).
> - Opcjonalnie plik-dashboard z przeglądem wszystkich osób (poniżej `Dashboard.md`).
> - **Dostosuj nazwy folderów** do swojej struktury.
> - Skopiuj do `.claude/commands/` i wywołaj `/post-call`.

Pomóż użytkownikowi zaktualizować notatki po rozmowie 1:1. Zadaj pytania jedno po drugim (nie wszystkie naraz), a potem wykonaj wszystkie aktualizacje automatycznie.

## Instrukcje

### Krok 1 — Zbierz informacje (pytania po kolei)

Zadaj te pytania **jedno po drugim**, czekaj na odpowiedź przed kolejnym:

1. **Kto?** — Z kim była rozmowa? (imię osoby)
2. **Kiedy?** — Data sesji (jeśli nie podana, użyj dzisiejszej daty z `date +%Y-%m-%d`).
3. **Co najważniejszego?** — 2-3 zdania: co omawialiście, jaki był główny temat, co się zmieniło.
4. **Akcje dla niej/niego** — Co druga osoba ma zrobić do następnej rozmowy? (lista)
5. **Akcje dla mnie** — Co Ty masz zrobić? (lista, może być pusta)
6. **Następna rozmowa** — Kiedy następna sesja? (data lub „TBD")

### Krok 2 — Załaduj kontekst

Po zebraniu danych przeczytaj:
- `People/[Imię].md` — główny plik osoby
- `Dashboard.md` — dashboard (jeśli masz)

Użyj Glob do znalezienia pliku osoby, jeśli nie znasz dokładnej nazwy:
```
pattern: People/**
```

### Krok 3 — Wykonaj aktualizacje

**A. Utwórz plik sesji**

Stwórz `Sessions/[Imię] - Session [N] - [YYYY-MM-DD].md`:

```markdown
# [Imię] — Session [N] — [Data]

**Osoba:** [[People/[Imię]]]
**Data:** [data]
**Czas:** [czas, jeśli podany]

---

## Główne tematy

[co omawialiście — 3-5 punktów]

---

## Akcje

**[Imię]:**
- [ ] [akcja 1]
- [ ] [akcja 2]

**Ja:**
- [ ] [akcja 1]

---

## Następna rozmowa

[data lub TBD]
```

**B. Zaktualizuj plik osoby**

W `People/[Imię].md`:
- Dodaj link do nowej sesji w sekcji Session Log.
- Zaktualizuj Open Actions (usuń stare zrobione, dodaj nowe).
- Zaktualizuj Next Call Prep z datą następnej sesji.
- Dodaj wpis do Progress Log (1 linijka: data + co najważniejszego).

**C. Zaktualizuj Dashboard**

W `Dashboard.md` (jeśli masz):
- Zaktualizuj kolumnę „Ostatnia sesja" dla tej osoby.
- Zaktualizuj kolumnę „Następna sesja".
- Zaktualizuj liczbę Open Actions, jeśli się zmieniła.

### Krok 4 — Potwierdź

Powiedz użytkownikowi, co zostało zaktualizowane (lista plików) i czy są rzeczy do zrobienia przez niego (np. jeśli coś wymaga jego decyzji).

## Zasady

- Nie zadawaj wszystkich pytań naraz — jedno po drugim.
- Nie wymyślaj danych, których nie masz — zapytaj.
- Numer sesji: sprawdź w pliku osoby, ile sesji już było, dodaj 1.
- Jeśli osoba nie ma pliku w `People/` — poinformuj użytkownika przed utworzeniem.
- Zachowaj istniejący styl i format pliku osoby.
