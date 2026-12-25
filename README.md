# E-Cell DTU Venture Fellows — E-SUMMIT '27

Full-stack **Next.js (App Router) + React + strict TypeScript + Tailwind CSS + built-in `node:sqlite`** application for the E-Cell DTU Venture Fellows Program ahead of **E-SUMMIT '27: Renaissance** (5–7 February 2027).

## Requirements

- **Node.js `>= 22.5.0`** (uses built-in `node:sqlite` — no native database driver required)

## Run Locally

```bash
npm install
npm run build
npm start
```

Or run the dev server:

```bash
npm run dev
```

Open:
- **Landing page:** `http://localhost:3000/`
- **Live leaderboard & College EPL:** `http://localhost:3000/leaderboard`
- **Fellow portal (CA login):** `http://localhost:3000/portal`
- **Verified Impact Dossier:** `http://localhost:3000/verify/EVF-2047`
- **Admin console:** `http://localhost:3000/admin`

## Environment Variables

Copy `.env.example` to `.env.local` for local overrides. In production (`NODE_ENV=production`), `ADMIN_PASSWORD` is **required** to sign in to `/admin`.

```env
ADMIN_PASSWORD=<strong-password>
NEXT_PUBLIC_SITE_URL=https://your-domain.example
```

## Scripts

- `npm run dev` — start Next.js dev server
- `npm run typecheck` — strict TypeScript check (`tsc --noEmit`)
- `npm run lint` — ESLint check (`eslint .`)
- `npm run build` — production build
- `npm start` — start production server
