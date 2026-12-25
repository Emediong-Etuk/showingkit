# ShowingKit

A multi-page field kit for renters and first-time buyers. Listing photos hide leaks, flex bedrooms, and fake parking. ShowingKit turns a 15–20 minute walkthrough into a same-day **Walk / Negotiate / Offer** brief.

This is a demo: mock auth, seeded showings (Troutman, East Village, Silver Lake, Balham), city habitability heuristics. Advisory only — not a licensed inspection.

## What it does

1. File a showing from listing text and photos.
2. Get a timed room-by-room script with exact shots.
3. Upload visit stills, broker quotes, gut sliders.
4. Diff listing vs visit, score risk, estimate a dollar range, stamp a one-page brief plus three texts to send the listing agent.

## Stack

TanStack Start, React Router (file routes), Tailwind v4, Zustand. Data stays in the browser.

## Run locally

Requires **Node 20+**. In the repo root:

```bash
npm install
npm run dev
```

Open [http://localhost:8080](http://localhost:8080). Demo login: **Continue as demo user**.

If you see `spawn vite ENOENT` or `failed to run vite: not found`, dependencies are not installed. Run `npm install` in this folder (not a parent folder), then `npm run dev` again.

## Routes

Public: `/` `/how-it-works` `/features` `/pricing` `/cities` `/guides` `/sample-brief` `/faq` `/about` `/legal/*` `/login` `/signup`

App: `/app` `/app/showings` `/app/showings/new` `/app/showings/:id/{script,evidence,brief,texts}` `/app/compare` `/app/templates` `/app/dealbreakers` `/app/calendar` `/app/glossary` `/app/settings`

## How it was built

**1. The base.** The project uses TanStack Start with file-based routes, Tailwind and a set of shared interface components. Public pages and app pages have separate layouts.

**2. The knowledge.** City rules, room-by-room shot lists, a glossary and long guides were written as data files, so the advice can be changed without touching the screens.

**3. The "agent" is a set of rules.** [`src/lib/agent.ts`](src/lib/agent.ts) doesn't call an AI model. It looks for risky listing words such as "flex" or "garden level", then builds the timed route, the brief and the messages from the city rules and your deal-breakers. The same visit always gives the same brief.

**4. The visit flow.** Filing a showing, following the script, adding evidence and reading the brief share one store that is saved in the browser.

**5. Realistic examples.** Four sample homes let visitors see a finished brief straight away. Their pictures are drawings bundled with the app, so they always load.

## License

Private demo. Not for production legal advice.
