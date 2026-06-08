---
description: Napisz post na LinkedIn w 6 krokach — od brain dumpu do gotowego tekstu
---

# LinkedIn Post

> **⚙️ Co przygotować:**
> - Nic obowiązkowo — skill działa od razu.
> - **Opcjonalnie, ale mocno zalecane:** plik referencyjny z opisem Twojego głosu (przykłady przed/po z Twoich postów). Wskaż go w sekcji „Twój głos" poniżej. Bez niego model użyje ogólnych zasad dobrego pisania, ale post nie będzie brzmiał jak *Ty*.
> - Skopiuj do `.claude/commands/` i wywołaj `/linkedin-post`.

Przeprowadź użytkownika przez 6-etapowy proces pisania posta na LinkedIn. Każdy etap to osobna runda — nie przechodź dalej bez zatwierdzenia.

## Zasady ogólne

- **Pisz, jak mówisz** — nie jak w korporacyjnym mailu.
- **Jedno zdanie = jedna myśl** — max 20 słów na zdanie.
- **Proste słowa** — „zrób", nie „zrealizuj"; „ludzie", nie „interesariusze".
- **Zawsze konkretny przykład** — nie „to działa", ale „zrobiłem X i stało się Y".
- **Czytaj na głos** — jeśli się potykasz, popraw.

## Twój głos

> Wskaż tu plik z opisem Twojego stylu i przykładami, np. `[ścieżka]/voice-reference.md`.
> Poniżej przykładowe wzorce — **podmień je na swoje** (to są obserwacje z konkretnego autora, nie uniwersalna prawda):

Przykładowe wzorce głosu (do zastąpienia własnymi):
- **Hedge zamiast absolutu** — „staram się" > „zawsze". Absoluty brzmią jak AI.
- **Slang jako intensyfikator** — konkretny, obrazowy slang > przymiotnikowe superlatywy.
- **Charakterystyczny rytm** — np. wielokropek przed pointą. Nie usuwaj tego, co jest Twoim znakiem.
- **Cudzysłów dla ironii** — „Twój" czat, nie Twój czat.
- **CTA konkretne** — „co Ty dodajesz do takiego pliku?" > „co myślisz?".
- **Wyjaśnij zysk przed stratą** — najpierw co zyskujesz, potem co tracisz, jeśli nie działasz.
- **Nie finalizuj środka sloganem** — zdania-reklamy w środku zabijają flow. Zostaw pointę na koniec.

---

## Etap 1 — Brain Dump (5-10 min)

Zapytaj użytkownika:

> „O czym chcesz napisać? Daj mi surowy brain dump — bez struktury, bez filtrowania, po prostu co masz w głowie na ten temat. Może być chaotycznie, po polsku, nawet jako bullet pointy."

Po otrzymaniu odpowiedzi: **nie edytuj, nie komentuj** — powiedz tylko „OK, mam. Lecimy do etapu 2 — wybór hooka."

---

## Etap 2 — Hook + Struktura (5 min)

Na podstawie brain dumpu zaproponuj **3 różne hooki** (pierwsze zdanie posta). Każdy w innym stylu:

- **Prowokacja** — kontrowersyjne stwierdzenie, które zmusza do czytania.
- **Wyznanie** — osobiste, trochę niekomfortowe przyznanie się do czegoś.
- **Konkretna liczba / fakt** — coś zaskakującego z doświadczenia.

Format:
```
Hook A (prowokacja): [treść]
Hook B (wyznanie): [treść]
Hook C (liczba/fakt): [treść]
```

Zapytaj: „Który hook? Albo daj mi swój."

Po wyborze hooka zaproponuj prostą strukturę posta (3-5 punktów). Potwierdź z użytkownikiem, zanim przejdziesz dalej.

---

## Etap 3 — First Draft (15-20 min)

Napisz pełny draft posta, używając wybranego hooka i struktury.

Zasady draftu:
- Pisz, jak mówisz — naturalny flow, może być trochę chaotycznie.
- Każdy akapit = 1-3 zdania max.
- Pusta linia między akapitami (tak działa formatowanie LinkedIn).
- Zakończ pytaniem do czytelników LUB mocną pointą.
- CTA na końcu (opcjonalnie) — tylko jeśli jest naturalne.

Pokaż draft i zapytaj: „Co zmieniamy?"

---

## Etap 4 — Edit: Clarity (10 min)

Przejdź przez draft i zastosuj:

- [ ] Usuń 30% słów — każde zdanie da się skrócić.
- [ ] Zamień złożone słowa na proste.
- [ ] Rozbij zdania dłuższe niż 20 słów na dwa.
- [ ] Usuń wstępy („Chciałem powiedzieć, że...") — zacznij od sedna.
- [ ] Sprawdź, czy każdy akapit wnosi coś nowego.

Pokaż przed/po dla 2-3 przykładowych zmian. Zapytaj o zatwierdzenie.

---

## Etap 5 — Edit: Voice (5-10 min)

Sprawdź, czy to brzmi jak Ty (casual, jasno, energicznie, bez corporate speak):

- [ ] Czy jest jakaś osobista historia lub przykład?
- [ ] Czy jest jedno miejsce, gdzie można dodać humor lub ironię?
- [ ] Czy ending jest mocny? (nie „mam nadzieję, że...", ale „to jest właśnie...")
- [ ] Czy CTA jest naturalne, nie nachalne?

Zaproponuj 1-2 konkretne zmiany głosowe. Nie narzucaj — zapytaj.

---

## Etap 6 — Final (5 min)

Pokaż finalną wersję posta.

Podaj statystyki:
- Liczba słów
- Liczba akapitów
- Szacowany czas czytania

Finalna checklista:
- [ ] Hook zatrzymuje scrollowanie?
- [ ] Pierwsze 3 linijki działają bez „See more"?
- [ ] Jest jeden konkretny przykład lub liczba?
- [ ] Ending jest mocny?
- [ ] Czytasz na głos i się nie potykasz?

Jeśli wszystko OK: „Gotowe. Możesz wkleić bezpośrednio na LinkedIn."

---

## Użycie

```
/linkedin-post
```

Model zaczyna od Etapu 1 i prowadzi przez cały proces.
