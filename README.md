# Bot do wystawiania ofert z Katalogu Produktów Allegro

Narzędzie w Pythonie korzystające w 100% z oficjalnego **Allegro REST API**.

### Co robi ten bot?
1. **Pobiera Twoje produkty z Katalogu Produktów Allegro** (`GET /sale/products`) po nazwie Twojej marki/frazie (lub z pliku kodów EAN) wraz z parametrami, kategoriami i zdjęciami katalogowymi — i zapisuje je do wygodnego arkusza `data/products.csv`.
2. **Delikatnie obrabia miniaturki** zgodnie z regulaminem Allegro: przycina nierówne białe marginesy, wyśrodkowuje produkt na czystym białym tle `#FFFFFF` (2560×2560 px, równy margines 8%), lekko poprawia kontrast, kolory i ostrość — bez napisów, ramek i znaków wodnych.
3. **Przeredagowuje i wyróżnia opisy przez AI** (Google Gemini lub OpenAI — wystarczy podać jeden klucz; działa też z czystym szablonem bez AI), z automatyczną sanityzacją HTML wyłącznie do tagów akceptowanych przez Allegro (`<h1>`, `<h2>`, `<p>`, `<ul>`, `<ol>`, `<li>`, `<b>`).
4. **Generuje lokalny podgląd HTML** (`data/previews/index.html`), dzięki czemu widzisz miniaturki przed/po i opisy **zanim** cokolwiek trafi na Allegro.
5. **Wystawia oferty domyślnie jako szkice (`INACTIVE`)** na **Allegro Sandbox** (do testów) lub na koncie produkcyjnym (`POST /sale/product-offers`).

---

## Krok 1: Instalacja (macOS)

Jeśli nie masz jeszcze zainstalowanego Pythona 3 na Macu, zainstaluj go ze strony [python.org/downloads](https://www.python.org/downloads/) (zalecany Python 3.11+) lub przez Homebrew (`brew install python`).

Następnie otwórz Terminal w folderze projektu i uruchom:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

## Krok 2: Rejestracja aplikacji na Allegro (najpierw Sandbox!)

1. Załóż/otwórz testowe konto na **Allegro Sandbox**: [allegro.pl.allegrosandbox.pl](https://allegro.pl.allegrosandbox.pl/)
2. Zarejestruj aplikację w portalu deweloperskim Sandbox: [apps.developer.allegro.pl.allegrosandbox.pl](https://apps.developer.allegro.pl.allegrosandbox.pl/)
   - Jako typ aplikacji wybierz **Aplikacja bez dostępu do przeglądarki / urządzenie (Device Flow)** — dzięki temu nie musisz podawać żadnego adresu Redirect URI.
   - Zapisz wygenerowane **`Client ID`** i **`Client Secret`**.
3. Skopiuj plik `.env.example` jako `.env`:
   ```bash
   cp .env.example .env
   ```
4. Otwórz `.env` i wpisz:
   - `ALLEGRO_ENV=sandbox`
   - `ALLEGRO_CLIENT_ID=...`
   - `ALLEGRO_CLIENT_SECRET=...`
   - `GEMINI_API_KEY=...` **lub** `OPENAI_API_KEY=...` (do przeredagowywania opisów AI)
   - `BRAND_NAME=Twoja Marka`

---

## Krok 3: Uruchomienie krok po kroku

### 1. Jednorazowe logowanie (OAuth 2.0 Device Flow)
```bash
python3 bot.py auth
```
Otworzy się strona Allegro — zaloguj się na swoje konto i potwierdź połączenie aplikacji. Token zapisze się lokalnie w `tokens.sandbox.json` i będzie odświeżany automatycznie.

### 2. Pobranie ID cenników dostaw, zwrotów i reklamacji z Twojego konta
```bash
python3 bot.py check-account
```
Bot wypisze gotowe identyfikatory UUID dla Twojego konta:
- `ALLEGRO_SHIPPING_RATE_ID` (cennik dostaw),
- `ALLEGRO_RETURN_POLICY_ID` (warunki zwrotów),
- `ALLEGRO_IMPLIED_WARRANTY_ID` (warunki reklamacji),
- oraz opcjonalnie gwarancje i dane GPSR.

Wklej wybrane UUID do pliku `.env` (jeśli na Sandboxie nie masz jeszcze cennika dostaw ani zwrotów, utwórz je raz w panelu Sandbox w ustawieniach sprzedaży).

### 3. Pobranie produktów z Katalogu Produktów Allegro
Wariant po nazwie marki / frazie:
```bash
python3 bot.py fetch --phrase "Nazwa Twojej Marki" --limit 50
```
*(Opcjonalnie możesz zawęzić wyszukiwanie do kategorii: `--category-id 12345`, albo wczytać własną listę kodów EAN z pliku tekstowego: `python3 bot.py fetch --ean-file eans.txt`.)*

Produkty zostaną zapisane w **`data/products.csv`**.

### 4. Uzupełnienie cen i stanów magazynowych
Otwórz `data/products.csv` (np. w Excelu, Numbers lub LibreOffice):
- wpisz swoje ceny w kolumnie **`price_pln`** (np. `89.99`),
- ustaw ilość w **`stock`** (np. `10`),
- dla produktów, których **nie chcesz** wystawiać, zmień w kolumnie **`enabled`** wartość z `yes` na `no`.

### 5. Podgląd miniaturek i opisów AI przed wystawieniem
```bash
python3 bot.py prepare --open
```
Bot obrobi miniaturki (`data/processed_images/`), wygeneruje wyróżniające opisy AI i otworzy w przeglądarce stronę **`data/previews/index.html`** z podglądem każdej oferty (miniatura przed vs po + sformatowany opis).

Jeśli chcesz wygenerować opisy/miniaturki ponownie po zmianie instrukcji w `.env`, dodaj flagę `--force`.

### 6. Wystawienie szkiców na Allegro
Najpierw przetestuj na 2–3 ofertach:
```bash
python3 bot.py publish --limit 3
```
Bot wgra przetworzone miniaturki na `upload.allegro.pl/sale/images`, utworzy **szkice (`INACTIVE`)** przez `POST /sale/product-offers` i zapisze ich `offer_id` oraz status w `data/products.csv`.

Gdy zweryfikujesz szkice w panelu Allegro, puść resztę:
```bash
python3 bot.py publish
```
*(Jeśli któreś oferty zwróciły błąd, popraw problem w `.env` lub `data/products.csv` i uruchom `python3 bot.py publish --retry-errors`.)*

---

## Przejście z Sandboxa na Produkcję

Gdy wszystko działa idealnie na Sandboxie:
1. Zarejestruj aplikację produkcyjną (Device Flow) w [apps.developer.allegro.pl](https://apps.developer.allegro.pl/).
2. W pliku `.env` zmień:
   - `ALLEGRO_ENV=production`
   - `ALLEGRO_CLIENT_ID` i `ALLEGRO_CLIENT_SECRET` na produkcyjne.
3. Uruchom ponownie:
   - `python3 bot.py auth` (utworzy osobny plik `tokens.production.json`),
   - `python3 bot.py check-account` i zaktualizuj UUID cennika dostaw / zwrotów / reklamacji na produkcyjne.
4. Na produkcji również domyślnie tworzone są **szkice (`INACTIVE`)** — możesz je spokojnie przejrzeć w Sales Center przed aktywacją. Dopiero jeśli kiedyś zechcesz wystawiać od razu jako aktywne, użyj flagi `--activate`.
