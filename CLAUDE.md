# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Admin dashboard for "Supermercado Siete" built with Create React App (React 17). It displays product and user data fetched from a backend API running at `http://localhost:3000`.

## Commands

```bash
npm start        # Dev server on PORT=8001 (set in .env)
npm run build    # Production build → /build/
npm test         # Jest + React Testing Library (watch mode)
```

The start script uses `--openssl-legacy-provider` for Node 17+ compatibility (already set in `package.json`).

## Architecture

**Entry point chain:** `public/index.html` → `src/index.js` (ReactDOM.render + BrowserRouter) → `src/components/App.js` → `src/components/SideBar.js`

`SideBar.js` owns the entire layout shell (sidebar nav + `<Switch>`) and is the single place where routes are defined.

**Routes:**

| Path | Component |
|---|---|
| `/` | `ContentWrapper` (dashboard home) |
| `/GenresInDb` | `GenresInDb` |
| `/LastMovieInDb` | `LastMovieInDb` |
| `/ContentRowMovies` | `ContentRowMovies` |
| `/BuscoProductos` | `BuscoProductos` |
| `/BuscoUsuarios` | `BuscoUsuarios` |
| `*` | `NotFound` (404) |

**Dashboard home composition** (`ContentWrapper`):
```
ContentWrapper
├── TopBar
├── ContentRowTop
│   ├── ContentRowProductos   ← fetches product count
│   ├── ContentRowUsuarios    ← fetches user count
│   ├── ContentRowCenter
│   │   ├── LastMovieInDb     ← featured product
│   │   └── GenresInDb        ← category grid
│   └── Chart                 ← static product table
└── Footer
```

## API Integration

All API calls target `http://localhost:3000` (hard-coded, no environment variable). Endpoints used:

- `GET /api/productos` — product list and count
- `GET /api/users` — user list and count

Data fetching uses `fetch()` inside `useEffect`. Components fall back to mock/empty data on error. Image URLs are also constructed from `http://localhost:3000/img/`.

## Styling

- CSS is **not modular** — global styles live in `src/assets/css/app.css` (SB Admin 2 admin template)
- Bootstrap 4.3.1, Font Awesome 5.12.1, and Google Fonts (Nunito) are loaded via CDN in `public/index.html`
- Bootstrap utility classes are used directly in JSX; no CSS-in-JS

## Key Conventions

- All components are functional with hooks (`useState`, `useEffect`, `useRef`)
- React Router v5 API: `<Switch>`, `<Route>`, `<Link>`, `useHistory`
- Component and file names are a mix of Spanish (`BuscoProductos`, `BuscoUsuarios`) and English (`LastMovieInDb`, `NotFound`) — follow the existing name of the feature area when adding new components
- `src/components/Productos.js` exists but is unused (duplicate of `BuscoProductos.js`) — do not use it as a reference
- `SmallCard.js` is the reusable stat card component used for count displays
