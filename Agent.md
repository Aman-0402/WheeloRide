# WheeloRide: agent rules, map and progress

Read this first, then open only the files your task touches.

## Rules

1. **Commit and push to `origin/main` after every change**, without waiting to be asked.
2. **No co-author.** No `Co-Authored-By` line or any other co-author or tool attribution in commits.
3. Add an entry to "Progress" below with every change, and keep "Still to do" current.
4. Keep `noindex`. No real business's name, prices or photos, no invented reviews presented as real. No payment on the site.
5. This repository is public: no secrets, no real lead data, no `.env` file.
6. **Every source file keeps its copyright notice** (the `/*! … */` block at the top; an HTML comment in `index.html`). Put the same block on every new file. Never remove it.
7. Format and lint: `npm run lint` must show no errors.
8. **Frontend only.** No server. The Django API of the original project is replaced by the demo data layer in `src/api/mock/`. If an idea needs a real server, build the frontend part and list the rest under "Still to do".
- The footer ends with the domain line: "On a real site you buy your own domain, in your own name and with your own ID, for the years you choose. The domain, its renewals and any legal matter about it are yours, not ours." (same meaning as `DOMAIN_NOTE` in the freelancer repo's `src/content/packages.ts`; owner's words, 2026-12-31). Keep it in the footer of every page and in any new demo built from this one.

## Goal

A frontend-only sample website for vehicle rental companies, with an admin dashboard that really works on browser-stored sample data.
Started from the frontend of the owner's earlier Wheelo project (React and Django); only the frontend was kept.

- Live: https://aman-0402.github.io/WheeloRide/
- Code: https://github.com/Aman-0402/WheeloRide
- Stack: React 19, Vite 8, Tailwind CSS 4, react-router (hash routes, so it works on GitHub Pages), TanStack Query, react-hook-form, zod, framer-motion.

## Map

- `src/pages/public`, `src/pages/admin`: the pages. `src/components`: layout and pieces.
- `src/api/public.js`, `src/api/admin.js`: the same calls as before. `src/api/axios.js` gives both clients the demo adapter.
- `src/api/mock/db.js`: the sample data and its storage (localStorage key `wheeloride-demo-v3`). Change the sample content here.
- `src/api/mock/adapter.js`: answers each API call with the shapes the Django API sent (pages of `results`, errors as `{ field: [messages] }`). Admin sign-in is `admin` / `wheelo123`.
- `src/api/mock/art.js`: the vehicle and banner pictures, drawn in code (SVG). There are no photos.
- `src/three/`: the 3D showroom. `build.ts` (cars, bikes and scooters) is copied from the owner's Ustaad demo; `big.ts` adds a traveller van and a coach; `site.ts` lists the shapes and paints; `view.ts` is the turntable viewer. `src/components/public/showroom/` holds the React piece (`Showroom.jsx`, loaded lazily) and `use3D.js` (wide screen and WebGL only; phones keep the drawings). Each sample vehicle has a `model` and `color` in `db.js`. three.js is its own chunk (`vendor-three` in `vite.config.js`), loaded only when a vehicle page opens on a wide screen.

## Progress

- **Start (2026-12-28):** frontend copied from the owner's Wheelo repo (React and Django). Demo data layer and adapter added so it runs without a server. Hash routing, relative base path, sample notices, copyright notices, license and README added.
- **Fixed while moving it:** public reviews showed nothing (the page read `content`, `name` and `role` but the API sends `body`, `author_name` and `location`); admin Settings crashed on load (it expected a list, the API sends an object); the category filter used a name the API did not filter on; the admin edit form lost description, specs and category (the list sent a short shape); an unrelated map pin and a stock photo link were replaced; lint errors cleared.
- **Metallic paints:** five metal colours (gold, champagne, copper, gunmetal, blue steel) in `PAINTS` (`metal: true`); metal paint raises metalness and reflection, and a warm glint light drifts round the model like the sun (`view.ts`).
- **3D hero (2026-12-29):** on wide screens the home hero shows a big 3D vehicle on the right (`HeroStage.jsx`) that changes with the slide (gold SUV, champagne van, copper cruiser); phones keep the drawn banner.
- **Wide-screen fixes (2026-12-29):** the 3D canvas now has its own CSS size (it drew zoomed and blank at 125% screen scaling); hero controls sit in the flow under the buttons, not over them; every section text edge lines up with the 1450px container (padding lives inside the cap).
- **Width:** public content is capped at 1450px (`max-w-[1450px]`), tested 320 to 2560px with no sideways scroll.
- **Home showroom (2026-12-29):** `HomeShowroom.jsx` on the home page, wide screens only: one 3D stage, a list of the fleet to pick from, paint colours, loaded when scrolled near.
- **Upgrade (2026-12-29):** road-driving opening (once per session, skipped with reduced motion), bigger type, art-led category tiles, trip finder, facts strip, price-for-N-days box on each vehicle, richer drawings, and a real 3D showroom with paint colours on the vehicle page (wide screens). Phone hero keeps the drawing in a band above the text.

## Still to do

- A real backend (Django or other) is out of scope for the sample. A client project would add one.
