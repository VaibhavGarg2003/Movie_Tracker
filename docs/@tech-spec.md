# @tech-spec.md  

---  

## 1. Technology Stack  

| Layer | Approved Technology | Version (latest stable) | Reason / Notes |
|-------|---------------------|------------------------|----------------|
| **Framework** | **Next.js** (React framework) | `14.x` (or latest LTS) | Provides static generation, ISR, API routes, and seamless Vercel deployment. |
| **Language** | **JavaScript** (ES2023) | N/A | Aligns with user skill set; no TypeScript to keep timeline short. |
| **UI Library** | **React** (core) | `18.x` | Required by Next.js; supports hooks and concurrent features. |
| **Styling** | **Tailwind CSS** | `3.x` | Utility‑first CSS, fast to prototype, no extra CSS files. |
| **State Management** | **React Context + useReducer** | N/A | Simple client‑side state for favorites; no heavy libraries needed. |
| **Data Fetching** | **Native `fetch`** (or `next/fetch`) | N/A | Built‑in, no extra bundle size; works with ISR. |
| **HTTP Client** | **None** (do **not** use Axios, superagent, etc.) | N/A | Keeps bundle minimal and aligns with Next.js data‑fetching patterns. |
| **API** | **TMDB (The Movie Database) API** | v3 (REST) | Free tier sufficient for browsing; respects rate limits. |
| **Storage** | **localStorage** (browser) | N/A | Persists favorites client‑side; no backend DB required. |
| **Testing** | **Jest** + **React Testing Library** | `29.x` / `14.x` | Unit & component tests; optional for personal project. |
| **Linting/Formatting** | **ESLint** (recommended config) + **Prettier** | latest | Enforce code quality. |
| **Build & Deploy** | **Vercel Hobby** (free tier) | N/A | Direct integration with Next.js; supports ISR and edge functions. |
| **Version Control** | **Git** (GitHub) | N/A | Standard source control. |

### What **NOT** to use  

- **Axios** or any third‑party HTTP client.  
- **Redux / MobX** – overkill for a simple favorites list.  
- **Server‑side databases** – favorites are stored client‑side.  
- **Next.js 13 “app” directory** – stick with the stable **pages** directory for simplicity (or use the new app router only if comfortable).  
- **Paid Vercel plans** – Hobby tier is sufficient for personal use.  

---  

## 2. Architecture Overview  

```
User Browser
   │
   ▼
Next.js Front‑end (pages / components)
   │
   ├─ Static Generation (SSG) for popular movie lists (ISR revalidation every 12 h)
   ├─ API Routes (serverless) → TMDB REST API (fetch)
   │
   ▼
TMDB Public API (rate‑limited, free tier)
   │
   ▼
Responses (JSON) → Rendered HTML/React components
   │
   ▼
Client‑side localStorage
   └─ Favorites list persisted across sessions
```

- **Static Generation (SSG) + Incremental Static Regeneration (ISR)** is used for pages that list movies (e.g., “Popular”, “Now Playing”).  
- **API Routes** act as thin proxies to TMDB, adding the API key server‑side and handling rate‑limit errors gracefully.  
- **Favorites** are managed entirely in the browser via `localStorage`; a React Context provides a global favorites store.  
- **Vercel Hobby** hosts the static assets and serverless functions; usage stays well within the free tier limits (≤ 100 GB bandwidth, ≤ 125 k serverless invocations per month).  

---  

## 3. Key Technical Decisions  

| Decision | Rationale |
|----------|-----------|
| **Next.js 14 (pages router)** | Familiar to most React developers; easier to set up ISR without learning the new app router. |
| **Native `fetch`** | No extra dependency, works in both serverless functions and client code. |
| **ISR interval = 12 h** | Balances fresh movie data with Vercel free‑tier limits. |
| **Client‑side favorites (localStorage)** | Eliminates need for a backend, satisfies “personal project” scope, and works offline. |
| **Tailwind CSS** | Rapid UI prototyping, minimal CSS bloat, no need for custom design system. |
| **Vercel Hobby** | Direct Git integration, zero‑config builds for Next.js, sufficient bandwidth for personal use. |
| **No TypeScript** | Reduces setup time; JavaScript is sufficient for a one‑month personal project. |
| **API route proxy** | Keeps TMDB API key out of the client bundle and allows central error handling. |
| **Rate‑limit handling** | API routes will catch `429` responses and return a friendly UI message; retry logic can be added client‑side if needed. |
| **Testing limited to core components** | Optional; focus remains on delivering functional UI within timeline. |

---  

## 4. Project Structure  

```
/my-movie-browser
│
├─ .github/                # GitHub Actions (optional CI)
│
├─ public/                 # Static assets (favicon, images)
│
├─ src/
│   ├─ pages/              # Next.js pages (SSR/SSG)
│   │   ├─ index.js        # Home – popular movies (ISR)
│   │   ├─ movies/
│   │   │   └─ [id].js     # Movie detail page (SSR)
│   │   └─ api/
│   │       └─ tmdb/       # Proxy routes to TMDB
│   │           ├─ popular.js
│   │           └─ movie.js
│   │
│   ├─ components/         # Reusable UI components
│   │   ├─ MovieCard.jsx
│   │   ├─ MovieList.jsx
│   │   ├─ Header.jsx
│   │   └─ FavoriteButton.jsx
│   │
│   ├─ context/            # React Context for favorites
│   │   └─ FavoritesContext.jsx
│   │
│   ├─ hooks/              # Custom hooks (e.g., useFavorites)
│   │   └─ useFavorites.js
│   │
│   ├─ lib/                # Helper utilities (fetch wrapper, TMDB URLs)
│   │   └─ tmdb.js
│   │
│   ├─ styles/             # Tailwind config & globals
│   │   └─ globals.css
│   │
│   └─ utils/              # Misc helpers (localStorage wrapper)
│       └─ storage.js
│
├─ .eslintrc.js            # ESLint config
├─ .prettierrc             # Prettier config
├─ tailwind.config.js      # Tailwind configuration
├─ next.config.js          # Next.js config (ISR settings)
├─ package.json
└─ README.md
```

---  

## 5. Dependencies  

```json
{
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "tailwindcss": "^3.4.0"
  },
  "devDependencies": {
    "eslint": "^8.57.0",
    "eslint-config-next": "^14.0.0",
    "prettier": "^3.2.5",
    "jest": "^29.7.0",
    "@testing-library/react": "^14.0.0",
    "@testing-library/jest-dom": "^6.2.0"
  }
}
```

---  

## 6. Architecture Diagrams  

### Movie Tracker System Architecture  

```mermaid
undefined
```

### User Journey for Adding a Favorite Movie  

```mermaid
undefined
```

---  

*All decisions above are **binding** for any AI coding agents working on this repository.*  

---
*Generated by CollabLearn on 2026-01-18*