# Ashshash (আশ্বাস) handoff

Ashshash is a frontend-only prototype of a microloan repayment platform for NGO branches in Bangladesh. Team JnU_Noobs built it for Round 1 of Aethermind 2026, Track 2.4 (FinTech and Financial Inclusion). "Aethermind" is the competition; "Ashshash" is the project.

Start with [README.md](README.md) for the product overview, demo accounts, walkthrough, AI disclosure and implementation status. This file covers what a developer needs to pick the code up.

## Run and build

Requires Node.js 20.19+ or 22.12+. Run these from the repository root:

| Task | Command | Result |
|---|---|---|
| Install | `npm ci` | Exact versions from `package-lock.json` |
| Develop | `npm run dev` | `http://127.0.0.1:5174/` |
| Build | `npm run build` | Static files in `dist/` |
| Preview the build | `npm run preview` | `http://127.0.0.1:4174/` |

If Windows PowerShell blocks `npm`, use `npm.cmd`. There is no automated test suite or linter.

## Deploy to Vercel

| Setting | Value |
|---|---|
| Framework preset | Vite |
| Root directory | Repository root |
| Install command | `npm ci` |
| Build command | `npm run build` |
| Output directory | `dist` |
| Environment variables | None |

No `vercel.json` is needed. Routes use the URL hash (for example `#/manager`), so the server only ever serves `index.html` and static files.

## Where things are

| Path | Responsibility |
|---|---|
| `src/main.jsx` | Entry point and stylesheet imports |
| `src/App.jsx` | App shell, hash routing, role navigation, theme |
| `src/demo.js` | Fictional data, `update()` ledger rules, totals, PAR30, session and storage |
| `src/landing.jsx` | Home page and sign-in |
| `src/borrower.jsx` | Borrower installment, passbook and help |
| `src/officer.jsx` | Collections, offline outbox, follow-up and shift |
| `src/manager.jsx` | Branch overview, handover and close, exceptions, approvals, PAR30, settings |
| `src/ngoAdmin.jsx` | Head-office overview, branches, staff, rules, exceptions, reports, audit |
| `src/dialogs.jsx` | Forms, drawers, receipts and confirmations |
| `src/export.js` | `.xlsx` and `.csv` builder, sample import data and validation |
| `src/i18n.js` | Bangla, bilingual and English text helpers |
| `src/ui.jsx` | Shared interface components and icons |
| `src/story/` | Guided role stories, which run the app in an embedded frame |
| `src/*.css` | `styles.css` (base), `overview.css` (dashboards), `landing.css` (home page) |
| `public/` | Logos and self-hosted fonts |
| `pitch/` | Round 1 deck, video and thumbnail |

## Good to know

- **State:** the ledger lives in `localStorage` under `ashshash:round-1-v4`, and the session under `ashshash:session-v4`. If you change the shape of the saved state, change the version check in `readStored()` too.
- **Theme key:** the saved theme uses the older name `aethermind:theme` in both `index.html` and `src/App.jsx`. It is kept so returning visitors do not lose their preference.
- **Stories:** frames opened with `?embed=1` use a private in-memory ledger and never change a visitor's saved demo.
- **Demo passcodes** in `src/demo.js` are public and fictional. Browser-side sign-in is not security; a real product needs server-side authentication and permissions.
- **Simulated:** wallet payments, SMS, offline mode, staff invitations and AI risk flags. See [Implementation status](README.md#implementation-status) for the full list and smaller limits.

## Older material

- `verification/` holds comparison captures from an early design. They do not show the current interface.
- `PROJECT_DOCUMENTATION.pdf` records the original plan, including a Next.js and Supabase backend. The later [pitch deck](pitch/ashshash-pitch-deck.pdf) proposes Java Spring Boot and PostgreSQL. Neither backend has been built.
