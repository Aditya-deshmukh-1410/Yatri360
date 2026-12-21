# Yatra360

Yatra360 is a full-stack group travel planning and expense-splitting web application built with React, Vite, Express, and MongoDB. It helps travelers organize multi-destination trips, plan day-by-day itineraries, track shared budgets and expenses in paise, share live locations on an interactive map, and collaborate via invite codes.

## Features

- **Authentication & Sessions**
  - Email/password registration and login using Argon2id password hashing and rate-limited endpoints (`server/routes/auth.js`).
  - Optional Google Sign-In via OAuth 2.0 with PKCE.
  - HTTP-only cookie sessions (`yatra360.sid`) persisted in MongoDB via `connect-mongo`.
- **Trip Management & Role-Based Sharing**
  - Create trips with one or more destinations, manage trip dates (`YYYY-MM-DD`), and add trip members.
  - Generate single-use, 24-hour expiring invite codes (stored as SHA-256 hashes) so others can join as `viewer`s while the creator retains `owner` write permissions.
- **Day-by-Day Itinerary**
  - Add, edit, and track itinerary stops by day number, place, 24-hour `HH:MM` start/end times, and status (`planned`, `visited`, `skipped`).
  - Idempotent stop creation (`requestId`) and optimistic concurrency control (`expectedVersion`) on updates.
- **Group Expense Splitting, Settlements & Budget**
  - Record expenses in whole **paise** across categories (`travel`, `stay`, `food`, `activities`, `other`).
  - Supports `equal`, `custom`, `percentage`, and `shares` split methods using exact `BigInt` remainder allocation.
  - Soft-delete expenses, record member-to-member settlements, and monitor trip budget status (`unset`, `under`, `at-limit`, `over`).
- **Live Location Sharing**
  - Opt-in live location sharing rendered on a Leaflet map (`client/src/components/TripMap.jsx`).
  - Coordinates are stored with a 90-second MongoDB TTL index (`TripLocation`) and ordered by sequence number.
- **Local Workspace Tools & Theme**
  - Per-trip notes (`yatra360:notes:<tripId>`), packing checklists (`yatra360:packing:<tripId>`), and light/dark theme preference (`yatra360-theme`) stored in browser `localStorage`.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, Vite 8, Tailwind CSS v4, Motion, Lucide React, Leaflet, Radix UI / shadcn, `oxlint` |
| **Backend** | Node.js (CommonJS), Express 5, Mongoose 9, MongoDB, `express-session`, `connect-mongo`, `argon2`, `google-auth-library`, `express-rate-limit` |

## Project Structure

```text
Yatra360/
├── client/                     # React + Vite frontend
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js          # Proxies /api to http://localhost:10000
│   └── src/
│       ├── main.jsx            # Theme initialization & AuthGate wrapper
│       ├── App.jsx             # Main workspace (Overview, Itinerary, Expenses, Tracking, Checklist)
│       ├── components/         # UI & feature components (AuthGate, TripMap, TripExpenses, etc.)
│       └── lib/                # Balance calculation & location-sharing hooks
└── server/                     # Express + Mongoose backend
    ├── index.js                # Express app, session setup, trip routes, production static serving
    ├── package.json
    ├── models/                 # Mongoose schemas (User, Trip, Expense, Settlement, ItineraryStop, TripLocation)
    └── routes/                 # API routers (auth, budget, expenses, itinerary, locations, settlements)
```

## Getting Started

### Prerequisites

- Node.js
- MongoDB instance (local or hosted)

### 1. Configure the Server

Create `server/.env` with the required environment variables:

```env
MONGODB_URI=mongodb://localhost:27017/yatra360
SESSION_SECRET=replace-with-a-random-string-of-at-least-32-bytes
PORT=10000
NODE_ENV=development

# Required only if using Google Sign-In
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GOOGLE_REDIRECT_URI=http://localhost:10000/api/auth/google/callback
FRONTEND_URL=http://localhost:5173
```

> **Note:** `SESSION_SECRET` must be at least 32 UTF-8 bytes, and `MONGODB_URI` is required on startup (`server/index.js`). In production (`NODE_ENV=production`), `server/index.js` serves the built `client/dist` bundle directly.

### 2. Install Dependencies

Install dependencies separately in `server/` and `client/`:

```bash
cd server && npm install
cd ../client && npm install
```

### 3. Run in Development

Start the backend server (listens on `PORT`, defaulting to `10000` in `server/index.js`):

```bash
cd server
node index.js
```

Start the Vite dev server (proxies `/api` requests to `http://localhost:10000` per `client/vite.config.js`):

```bash
cd client
npm run dev
```

### Available Client Scripts

From `client/package.json`:

- `npm run dev` — Start Vite development server
- `npm run build` — Build production bundle into `client/dist`
- `npm run lint` — Run `oxlint`
- `npm run preview` — Preview the production build

## API Overview

| Prefix / Endpoint | Purpose |
| --- | --- |
| `GET /api/health` | Database connectivity health check |
| `/api/auth` | Register, login, logout, current session (`/me`), Google OAuth (`/google`, `/google/callback`) |
| `/api/trips` | List/create trips, join via invite (`/join`), dates, invites, members |
| `/api/trips/:tripId/budget` | Get or update trip budget |
| `/api/trips/:tripId/expenses` | List, create, and soft-delete trip expenses |
| `/api/trips/:tripId/settlements` | List and record member repayments |
| `/api/trips/:tripId/itinerary` | List, create, edit, and update status of itinerary stops |
| `/api/trips/:tripId/locations` | Start, update, fetch, and stop live location sharing |
