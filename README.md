# Projektuppgift: Filmkollen 🍿

## 📋 Översikt

Ni ska utveckla en applikation för att hålla koll på filmer där användare kan bläddra bland filmer, hantera sin watchlist och hålla reda på sedda filmer med betyg och recensioner. Syftet med uppgiften är att öva på API‑integration, CRUD‑operationer och att bygga en strukturerad TypeScript‑applikation.

Ni ska utgå från den projektstruktur som föreslås i det här repot (mer resonemang om strukturen finns [här](https://devdecodes.medium.com/building-modular-web-apps-with-vanilla-javascript-no-frameworks-needed-631710bae703)):

```
src/
├── components/               // Återanvändbara komponenter (valfritt)
├── assets/                   // Bilder, ikoner m.m.
├── pages/                    // Sidvyer (valfritt - om en vy är en sida)
├── views/                    // Vyer kopplade till olika routes
│   ├── browse/
│   ├── watchlist/
│   ├── watched/
│   └── static/
├── services/
│   ├── tmdbApi.ts            // fetch-funktioner mot TMDB‑API 
│   └── movieApi.ts           // fetch-funktioner för att spara filmer i watchlist (Node-js/Express/SQLLite backend-API)
│                            
├── lib/
│   └── store.ts              // Hanterar globalt state
└── types/
    └── movie.ts              // Typer/interfaces som delas mellan flera delar av appen
```

---

## 🚀 Krav

### 1. Söka och browsa bland filmer (`/` eller `/browse`)

**Använd fetch() för att hämta från TMDB‑API:et:**

- Utan sökterm:
  - Visa en lista med filmer (t.ex. "Popular" från TMDB som standardläge)
- Med sökterm:
  - Visa sökresultat från TMDB‑API i samma lista 
- Varje filmkort ska visa:
  - Filmposter, titel, betyg, releaseår och en kort beskrivning
- Varje filmkort ska ha:
  - "Lägg till i Watchlist"-knapp
  - "Markera som sedd"-knapp
  - Länk/knapp för att visa detaljer
  - Visuell indikator om filmen redan finns i watchlist eller som watched


### 2. Användarens att-se-lista (`/watchlist`)

**Visa filmer du vill se:**

- Visa alla filmer i din watchlist (lagras via backend‑API:et)
- Varje film ska visa:
  - Poster, titel, releaseår, betyg
  - Datum när den lades till i watchlisten
  - "Markera som sedd"-knapp
- Visa tom‑state om watchlisten är tom
- Visa totalt antal filmer i watchlist

### 3. Lista på redan sedda filmer (`/watched`)

**Håll reda på filmer du redan har sett:**

- Visa alla sedda filmer
- Varje film visar:
  - Poster, titel, releaseår
  - Ditt personliga betyg (1–5 stjärnor)
  - Toggle "Markera som favorit"
  - "Ta bort"-knapp
  - "Redigera betyg/recension"-knapp
- Filteralternativ:
  - Alla sedda filmer
  - Endast favoriter
  - Efter betyg (5 stjärnor, 4 stjärnor, osv.)

### 4. Movie Details‑vy (modal eller formulär)

**Visa grundläggande information och ge möjlighet att lägga till/markera som sedd samt redigera ditt betyg och din recension för en vald film:**

- Enkel vy som kan vara:
  - En modal ovanpå nuvarande sida **eller**
  - En egen sida med ett formulär
- Visa minst:
  - Poster
  - Titel
  - TMDB‑betyg (från API:t)
- Tillgängliga åtgärder (knappar/formulärfält):
  - Lägg till i Watchlist
  - Markera som sedd
- Om filmen är sedd:
  - Visa/ändra ditt personliga betyg (1–5)
  - Visa/ändra din recension/anteckning

---









