# Portfolio architekta wnętrz

React + TypeScript + Vite + Tailwind CSS — portfolio zbudowane na podstawie `concept.html`.

---

## Lokalny podgląd

```bash
nvm use        # Node.js 22 (wymagane przez Wrangler)
npm install
npm run dev
```

Otwórz `http://localhost:5173`.

## Build produkcyjny

```bash
npm run build
```

Wynik trafia do katalogu `dist/`.

---

## Deploy na Cloudflare (Workers + static assets)

Strona jest hostowana na Cloudflare jako statyczne assety Workera.
Konfiguracja znajduje się w `wrangler.jsonc`.

```bash
nvm use
npm install
npx wrangler login   # logowanie przez przeglądarkę (tylko raz)
npm run deploy       # build + wrangler deploy
```

Po pierwszym deployu adres `https://bylsobieprojekt.<subdomena>.workers.dev`
pojawi się w outputcie. Podgląd lokalny na silniku Cloudflare:

```bash
npm run cf:preview
```

### Domena

Domenę `bylsobieprojekt.pl` można podpiąć w panelu Cloudflare:
**Workers & Pages → bylsopieprojekt → Settings → Domains & Routes → Add custom domain**.
Wymaga to przeniesienia strefy DNS do Cloudflare (zmiana nameserverów u rejestratora).

### Cloudflare Web Analytics

Analityka nie wymaga plików cookie ani banera zgody. Po wdrożeniu:

1. Wejdź na [Cloudflare Dashboard → Web Analytics](https://dash.cloudflare.com/?to=/:account/web-analytics).
2. Wybierz **Add a site** i podaj `bylsobieprojekt.pl` (albo adres `*.workers.dev`).
3. Skopiuj token z wygenerowanego snippetu i wklej go do `index.html` w miejscu
   oznaczonym komentarzem `Cloudflare Web Analytics`.

Gdy domena będzie obsługiwana przez Cloudflare (proxied), analitykę można
włączyć automatycznie w panelu — bez wstawiania skryptu na stronie.

---

## Assety

Zdjęcia znajdują się w `public/images/`. Pełna lista plików, ich zastosowań
i proponowanych opisów alt znajduje się w `public/images/README.md`.
