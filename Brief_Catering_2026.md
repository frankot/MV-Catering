# Brief projektu — Strona internetowa firmy cateringowej

**Data:** maj 2026  
**Wycena:** 3 000,00 PLN netto

---

## 1. Cel projektu

Stworzenie nowoczesnej, szybkiej i w pełni responsywnej strony internetowej dla firmy cateringowej. Strona ma pełnić funkcję wizytówki online, prezentować ofertę, dotychczasowe realizacje oraz — przede wszystkim — generować zapytania ofertowe poprzez wbudowany formularz kontaktowy.

Projekt realizowany w duchu **zero recurring costs** — jedynym cyklicznym kosztem dla klienta pozostaje opłata za domenę internetową (~50–100 PLN/rok).

---

## 2. Struktura strony

### 2.1. Strona główna (one-pager z kotwicami)

Strona główna zaprojektowana jako pojedyncza, przewijana strona z nawigacją do poszczególnych bloków:

- **Hero:** zajmujące zdjęcie + hasło przewodnie + przycisk CTA „Zapytaj o catering”
- **Oferta:** 3–4 kafle prezentujące rodzaje usług (np. wesela, eventy firmowe, imprezy okolicznościowe, catering indywidualny)
- **O nas:** krótki opis firmy, filozofii, doświadczenia (tekst dostarcza klient)
- **Realizacje (zajawka):** karuzela 3–4 zdjęć z ostatnich realizacji, z przyciskiem „Zobacz wszystkie”
- **Formularz kontaktowy:** główny element konwertujący — opisany szczegółowo w punkcie 4
- **Stopka:** adres, telefon, e-mail, NIP, linki social media (jeśli dotyczy)

### 2.2. Podstrona „Realizacje”

Dedykowana galeria zdjęć z imprez cateringowych. Zdjęcia dostarcza klient — optymalizowane są automatycznie do formatów WebP/AVIF z lazy loadingiem dla zachowania maksymalnej wydajności.

### 2.3. Podstrona „Polityka prywatności”

Wymóg RODO. Zawiera informacje o administratorze danych, celu przetwarzania, prawach użytkownika oraz polityce cookies.

---

## 3. Projekt graficzny (UI/UX)

Strona projektowana od podstaw, dopasowana do charakteru marki klienta. Proces:

1. Klient dostarcza logo (najlepiej SVG) + materiały wizualne
2. Wykonawca proponuje 2–3 palety kolorystyczne (Tailwind palette) + 2 pary fontów (Google Fonts)
3. Klient wybiera kierunek stylistyczny
4. Wykonawca przygotowuje projekt wizualny strony głównej do akceptacji

**Założenia projektowe:**

- Tylko tryb jasny (zdjęcia jedzenia tracą apetyczność w dark mode)
- Styl: elegancki, czysty, stonowany — dopasowany do cateringu premium
- W pełni responsywny: mobile (< 640px), tablet (640–1024px), desktop (> 1024px)
- UI zoptymalizowany pod konwersję — formularz kontaktowy w naturalnym punkcie uwagi

---

## 4. Formularz kontaktowy (kluczowy komponent)

Formularz umieszczony bezpośrednio na stronie głównej, wysyłający zapytania na firmowy adres e-mail klienta.

### 4.1. Pola formularza

- **Imię** (wymagane)
- **Nazwisko**
- **Adres e-mail** (wymagane, walidacja formatu)
- **Telefon** (wymagane)
- **Typ wydarzenia** — pole wyboru: wesele / event firmowy / impreza prywatna / inne
- **Przybliżona data wydarzenia**
- **Szacowana liczba gości**
- **Wiadomość dodatkowa** (textarea)
- **Checkbox zgody RODO:** „Wyrażam zgodę na przetwarzanie moich danych osobowych w celu obsługi zapytania” (wymagane, z linkiem do Polityki prywatności)

### 4.2. Mechanizm wysyłki

Formularz nie wymaga zewnętrznego serwera — wykorzystuje serverless function na platformie Cloudflare:

- **Walidacja po stronie klienta:** Zod (sprawdzenie poprawności pól przed wysłaniem)
- **Backend:** Cloudflare Pages Functions — funkcja serverless, darmowa w ramach limitów (100 000 wywołań/dzień)
- **Wysyłka maila:** Resend API — darmowy tier (100 maili/dzień), wysyła zapytanie na skrzynkę klienta
- **Ochrona przed spamem:** Cloudflare Turnstile (darmowa alternatywa dla reCAPTCHA, bez Google) + ukryte pole honeypot
- **Po wysłaniu:** komunikat sukcesu na stronie + automatyczny e-mail z potwierdzeniem do użytkownika (opcjonalnie)

---

## 5. SEO i widoczność w Google

Każda podstrona otrzymuje dedykowane meta dane oraz znaczniki strukturalne:

- Unikalny `<title>` i `<meta name="description">` dla każdej podstrony
- Open Graph tags (og:title, og:description, og:image) — poprawne wyświetlanie przy udostępnianiu w social media
- Twitter Cards
- Dane strukturalne JSON-LD: `schema.org/LocalBusiness` + `FoodEstablishment` — ułatwiają Google zrozumienie charakteru firmy
- Automatycznie generowany `sitemap.xml` (przez `@astrojs/sitemap`)
- `robots.txt` z prawidłowymi dyrektywami
- Badanie słów kluczowych pod kątem lokalnego rynku cateringu (wykonawca przeprowadza research konkurencji i proponuje targetowane frazy)

**Cel wydajnościowy:** 95+ punktów w Google Lighthouse (mobile), co bezpośrednio wpływa na pozycjonowanie jako Core Web Vital.

---

## 6. Dostępność

- Semantyczny HTML5 (`<header>`, `<main>`, `<nav>`, `<article>`, `<footer>`)
- Atrybuty ARIA na elementach interaktywnych
- Etykiety `<label>` powiązane z polami formularza
- Odpowiedni kontrast kolorystyczny tekstu i tła
- Alternatywne teksty (alt) dla wszystkich zdjęć

---

## 7. Stack technologiczny

| Warstwa | Technologia |
|---------|-------------|
| Framework | Astro 6.x — generowanie statycznych stron (SSG) |
| Stylowanie | Tailwind CSS v4 — utility-first, szybkie i responsywne |
| Walidacja formularzy | Zod — deklaratywna walidacja po stronie klienta |
| Formularz backend | Cloudflare Pages Functions (serverless) + Resend API |
| Antyspam | Cloudflare Turnstile + honeypot |
| SEO | `@astrojs/sitemap` + JSON-LD + OG/Twitter meta |
| Optymalizacja zdjęć | `astro:assets` — automatyczna konwersja do WebP/AVIF |
| Hosting | Cloudflare Pages — darmowy, nieograniczony bandwidth, globalne CDN |
| SSL | Automatyczny certyfikat od Cloudflare |
| Deployment | Automatyczny z Git push (repozytorium GitHub → Cloudflare Pages) |

---

## 8. Orientacyjny harmonogram

Całkowity czas realizacji: **~2–3 tygodnie** od momentu otrzymania wszystkich materiałów od klienta.

| Etap | Opis | Czas |
|------|------|------|
| 1 | Dostarczenie materiałów przez klienta (logo, zdjęcia, teksty) | deadline klienta |
| 2 | Propozycje kolorystyki i fontów + akceptacja | 2 dni |
| 3 | Projekt wizualny strony głównej + akceptacja | 3 dni |
| 4 | Development całości (wszystkie podstrony, formularz, SEO, RWD) | 5–7 dni |
| 5 | Testy (Lighthouse, accessibility, cross-browser, mobile) | 1 dzień |
| 6 | Konfiguracja domeny + deployment na Cloudflare Pages | 1 dzień |
| 7 | Runda poprawek klienta (1 iteracja w cenie) | 2 dni |

---

## 9. Wycena

| Pozycja | Kwota |
|---------|-------|
| Projekt graficzny, development, wdrożenie, SEO | 2 500,00 PLN netto |
| Konfiguracja domeny i hostingu (Cloudflare Pages) | 500,00 PLN netto |
| **RAZEM** | **3 000,00 PLN netto** |

---

## 10. Poza zakresem (opcjonalne, dodatkowo płatne)

| Pozycja | Szacunkowy koszt |
|---------|------------------|
| Zakup domeny (np. home.pl, OVH) | ~50–100 PLN/rok |
| Profesjonalne zdjęcia (jeśli potrzebne) | w zależności od fotografa |
| Copywriting / teksty | w zależności od copywritera |
| CMS / panel administracyjny | wycena indywidualna |

---

## 11. Warunki współpracy

1. Płatność w dwóch ratach: 50% zaliczki przy rozpoczęciu prac, 50% po odbiorze końcowym
2. W cenie zawarta jest 1 runda poprawek po dostarczeniu gotowej strony
3. Wszelkie zmiany wykraczające poza ustalony zakres wyceniane są osobno według stawki godzinowej
4. Klient dostarcza wszystkie materiały (logo, zdjęcia, teksty) przed rozpoczęciem prac
5. Po wdrożeniu wykonawca zapewnia 30-dniową gwarancję na poprawki techniczne (bugi)
6. Prawa autorskie do kodu pozostają przy wykonawcy; klient otrzymuje nieograniczoną licencję na użytkowanie

---

## 12. Koszty stałe po wdrożeniu

Jedyny cykliczny koszt ponoszony przez klienta:

- **Domena internetowa:** ~50–100 PLN/rok (w zależności od rejestratora i końcówki)

Hosting (Cloudflare Pages): **0 PLN** — darmowy w ramach bezpłatnego planu Cloudflare.  
Wysyłka maili z formularza (Resend): **0 PLN** — 100 maili/dzień w darmowym tierze.

> **Całkowity koszt utrzymania strony (poza domeną): 0 PLN/rok.**

---

*Dokument przygotowano w celach informacyjnych i stanowi podstawę do dalszych ustaleń.*
