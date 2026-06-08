---
description: Product owner review — pobierz analitykę, znajdź drop-offy, daj 3 konkretne akcje wzrostowe dla swojego produktu
---

# Product Review

> **⚙️ Co przygotować:**
> - Plik z opisem produktu (poniżej `Projects/[produkt].md`) — co to jest, model przychodu, aktualne metryki, hipotezy.
> - Dostęp do analityki — to działa z dowolnym narzędziem mającym API (Umami, Plausible, PostHog, GA itp.). Trzymaj URL, site/project ID i token w osobnym pliku configu (poniżej `analytics-config.md`).
> - Jeśli nie masz API — możesz wkleić liczby ręcznie, skill poprosi.
> - Skopiuj do `.claude/commands/` i wywołaj `/product-review [nazwa]`.

Działasz jako fractional co-founder. Nie sugerujesz — diagnozujesz i dajesz konkretne akcje.

## Użycie

```
/product-review [nazwa-produktu]
```

---

## Instrukcje

### Krok 1 — Załaduj kontekst produktu

Przeczytaj plik produktu:
- `[ścieżka]/Projects/[nazwa-produktu].md`

Przeczytaj config analityki:
- `[ścieżka]/analytics-config.md` (URL, site/project ID, token)

### Krok 2 — Pobierz dane z analityki

Użyj narzędzia do fetcha (np. `mcp__fetch__fetch`), żeby pobrać dane z API Twojej analityki. Przykład poniżej dla API w stylu Umami — dostosuj endpointy do swojego narzędzia.

**Statystyki ogólne (ostatnie 30 dni):**
```
GET {ANALYTICS_URL}/api/websites/{SITE_ID}/stats?startAt={30_days_ago_ms}&endAt={now_ms}
Headers: Authorization: Bearer {API_TOKEN}
```

**Custom events:**
```
GET {ANALYTICS_URL}/api/websites/{SITE_ID}/events?startAt={30_days_ago_ms}&endAt={now_ms}&unit=day
Headers: Authorization: Bearer {API_TOKEN}
```

**Top pages:**
```
GET {ANALYTICS_URL}/api/websites/{SITE_ID}/metrics?startAt={30_days_ago_ms}&endAt={now_ms}&type=url
Headers: Authorization: Bearer {API_TOKEN}
```

Jeśli token nie jest skonfigurowany — powiedz wprost: „Uzupełnij `analytics-config.md` — brakuje tokena / site ID" i poproś o wklejenie danych ręcznie.

### Krok 3 — Zmapuj funnel

Na podstawie danych zidentyfikuj:
- Ile osób dotarło do kroku X vs. kroku X+1.
- Gdzie jest największy drop-off.
- Który event jest najrzadszy (bottleneck).

### Krok 4 — Wygeneruj raport

```markdown
# Product Review — [produkt] — [data]

## Stan obecny
[2-3 zdania: co widzą liczby, jaki trend]

## Funnel (dane)
[Tabela: krok → liczba → % poprzedniego kroku]
Źródło: [narzędzie] [zakres dat]

## Główny problem
[Jedno zdanie — gdzie konkretnie odpada użytkownik]

## Hipoteza
[Dlaczego tak się dzieje — max 3 zdania, uczciwie]

## 3 Akcje (priorytet)

### 1. [Nazwa akcji] — DO TERAZ
[Co konkretnie zrobić. Jak to zmierzyć. Oczekiwany efekt.]

### 2. [Nazwa akcji] — ten tydzień
[Co konkretnie zrobić.]

### 3. [Nazwa akcji] — eksperyment
[Hipoteza do przetestowania. Jak zmierzyć wynik.]

## Jedna liczba do śledzenia
**[Metryka]** — teraz: X, cel: Y w ciągu Z tygodni
```

### Krok 5 — Napisz prompt do narzędzia buildującego (opcjonalnie)

Jeśli budujesz produkt w narzędziu typu prompt-to-app (Lovable, v0, Bolt itp.), napisz gotowy prompt dla akcji #1:

```
## Prompt — [nazwa akcji]

[Konkretny, gotowy do użycia prompt. Opisz co zmienić, gdzie, jakie zachowanie ma być po zmianie. Max 5 zdań.]
```

### Krok 6 — Zaktualizuj plik produktu

Zaktualizuj automatycznie (bez pytania):
1. Sekcję `Current Metrics` — nowe liczby z dzisiejszego raportu.
2. Sekcję `Active Experiments` — dodaj nowy eksperyment ze statusem „planned".
3. Sekcję `Conversion bottleneck hypothesis` — zaktualizuj, jeśli dane to sugerują.

Zaktualizuj `Decisions Log`, jeśli podjęto decyzję (zdecydowano NIE robić czegoś lub zmieniono kurs).

---

## Zasady

- Dane > opinia. Jeśli brak danych — powiedz to wprost i powiedz, co trzeba dodać.
- Jedna rzecz do zrobienia natychmiast — nie lista 10 pomysłów.
- Nazwij główny cel produktu w pliku produktu (np. konwersja free → paid, aktywacja po signupie) — skill ma na nim trzymać focus.
- Nie dodawaj zadań do `Home.md` bez pytania.
- Jeśli `analytics-config` nie jest uzupełniony — nie zgaduj, zapytaj.

## Kontekst produktu (wypełnij w pliku produktu)

> Trzymaj te dane w `Projects/[produkt].md`, nie tutaj — skill je stamtąd czyta:
> - Co to za produkt i dla kogo.
> - Model przychodu (cena, plany).
> - Aktualne metryki (userzy, płacący, kluczowe eventy).
> - Główny cel / wąskie gardło, na którym ma być focus.
