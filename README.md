

<div align="center">
  
<img src="logo2.svg" alt="Yatri360 Logo" width="100" />

### *Plan Together. Travel Smarter. Split Expenses Fairly.*

A full-stack group travel planning and expense-splitting platform built with React, Vite, Express, and MongoDB. Organize multi-destination trips, create day-by-day itineraries, manage shared budgets, split expenses accurately, track settlements, and share live locations — all in one collaborative workspace.

<br/>

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white)

![Stars](https://img.shields.io/github/stars/Aditya-deshmukh-1410/Yatri360?style=for-the-badge&logo=github)
![Forks](https://img.shields.io/github/forks/Aditya-deshmukh-1410/Yatri360?style=for-the-badge&logo=github)
![Last Commit](https://img.shields.io/github/last-commit/Aditya-deshmukh-1410/Yatri360?style=for-the-badge&logo=github)
![Contributors](https://img.shields.io/github/contributors/Aditya-deshmukh-1410/Yatri360?style=for-the-badge&logo=github)

</div>

---

<div align="center">

**Create Trip** → **Invite Members** → **Plan Itinerary** → **Track Expenses** → **Split Costs** → **Settle Payments**

</div>

---

## 🌍 What is Yatra360?

Planning a group trip involves coordinating destinations, organizing activities, tracking shared expenses, and managing payments between travelers.

Yatra360 brings these activities together in one platform.

It allows users to create multi-destination trips, collaborate through invitation codes, organize day-by-day itineraries, record shared expenses, calculate individual contributions, track settlements, and optionally share live locations through an interactive map.

## 🚀 Features

| Module | What it does |
|---|---|
| **Authentication & Sessions** | Email/password registration and login using Argon2id password hashing, rate-limited endpoints, HTTP-only cookie sessions and optional Google Sign-In. |
| **Trip Management** | Create trips with multiple destinations, manage travel dates, and organize trip members. |
| **Role-Based Sharing** | Generate single-use, 24-hour expiring invitation codes. Joined members receive `viewer` permissions while trip creators retain `owner` write permissions. |
| **Day-by-Day Itinerary** | Create, edit and track itinerary stops using day numbers, locations, 24-hour timings and visit statuses. |
| **Expense Management** | Record shared expenses in whole paise across travel, stay, food, activities and other categories. |
| **Expense Splitting** | Support equal, custom, percentage and shares-based splits using exact `BigInt` remainder allocation. |
| **Budget Tracking** | Monitor trip budgets with `unset`, `under`, `at-limit` and `over` statuses. |
| **Settlements** | Record member-to-member repayments and track outstanding balances. |
| **Live Location Sharing** | Opt-in location sharing displayed on an interactive Leaflet map, with MongoDB TTL-based expiration. |
| **Trip Notes** | Maintain trip-specific notes using browser `localStorage`. |
| **Packing Checklist** | Manage packing items separately for each trip. |
| **Theme Preferences** | Save light and dark theme preferences in browser `localStorage`. |

## 💡 The Real-World Problem It Solves

Group trips often involve multiple people coordinating travel plans and sharing expenses. Managing everything through separate chats, spreadsheets and manual calculations can become confusing.

| Problem | How Yatra360 solves it |
|---|---|
| Trip information is scattered across chats | Provides a shared trip workspace. |
| Difficult to coordinate multiple destinations | Supports multi-destination trip planning. |
| Daily activities are difficult to organize | Provides day-by-day itinerary management. |
| Confusion about who paid for what | Maintains shared expense records. |
| Manual expense calculations can be inaccurate | Supports multiple splitting methods with precise paise calculations. |
| Outstanding payments are difficult to track | Provides member-to-member settlement tracking. |
| Travelers need better coordination | Provides optional live location sharing. |
| Packing and personal notes are easily forgotten | Provides trip-specific notes and packing checklists. |

---

## 🧭 How It Works

<details>
<summary><b>1. Create a Trip</b></summary>

Create a trip with its name, travel dates and one or more destinations.
</details>

<details>
<summary><b>2. Invite Members</b></summary>

Generate an invitation code that allows other travelers to join the trip as viewers.
</details>

<details>
<summary><b>3. Plan the Itinerary</b></summary>

Organize destinations and activities by day, with timings and visit statuses.
</details>

<details>
<summary><b>4. Record Shared Expenses</b></summary>

Add expenses, select participating members and choose an appropriate splitting method.
</details>

<details>
<summary><b>5. Track Settlements</b></summary>

Record repayments between members and monitor outstanding balances.
</details>

<details>
<summary><b>6. Share Live Locations</b></summary>

Opt in to location sharing and view participating travelers on an interactive map.
</details>

---

## 💰 Expense Splitting

Yatra360 supports four expense-splitting methods:

| Method | Description |
|---|---|
| **Equal Split** | Divides the expense equally among selected members. |
| **Custom Split** | Allows individual members to have specific amounts. |
| **Percentage Split** | Divides the expense using percentage allocations. |
| **Shares Split** | Calculates amounts according to assigned shares. |

**Expense categories:**

- Travel
- Stay
- Food
- Activities
- Other

**Precision and accuracy:**

- Expenses are recorded in whole paise.
- `BigInt` is used for exact remainder allocation.
- This avoids floating-point precision issues during expense distribution.
- Expenses support soft deletion.

**Budget statuses:**

`unset` · `under` · `at-limit` · `over`

---

## 📍 Live Location Sharing

Yatra360 includes optional live location sharing through an interactive Leaflet map.

- Members can opt in to location sharing.
- Shared coordinates are displayed on the trip map.
- Location records use a MongoDB TTL index of 90 seconds.
- Location updates are ordered using sequence numbers.

Location sharing is optional.

---

## 🔐 Authentication & Security

Yatra360 implements the following authentication and data-handling mechanisms:

- Argon2id password hashing.
- Rate-limited authentication endpoints.
- HTTP-only session cookies (`yatra360.sid`).
- MongoDB-backed session persistence using `connect-mongo`.
- Single-use invitation codes stored as SHA-256 hashes.
- Invitation codes expire after 24 hours.
- Optional Google OAuth 2.0 with PKCE.
- Automatic expiration of live-location records using MongoDB TTL indexes.

---

## 🛠️ Tech Stack

**Frontend**

- React 19
- Vite 8
- Tailwind CSS v4
- Motion
- Lucide React
- Leaflet
- Radix UI / shadcn
- oxlint

**Backend**

- Node.js (CommonJS)
- Express.js 5
- Mongoose 9
- Express Session
- Connect Mongo
- Argon2
- Google Auth Library
- Express Rate Limit

**Database**

- MongoDB
- Mongoose schemas and models
- MongoDB TTL indexes

**Architecture**

- Full-stack MERN architecture
- RESTful APIs using Express.js
- Session-based authentication
- MongoDB-backed session persistence
- Modular frontend and backend structure

---

## 🏗️ Project Structure

```text
Yatra360/
│
├── client/                         # React + Vite frontend
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js              # API proxy configuration
│   │
│   └── src/
│       ├── main.jsx                # Theme initialization & AuthGate
│       ├── App.jsx                 # Main application workspace
│       │
│       ├── components/             # UI and feature components
│       │   ├── AuthGate
│       │   ├── TripMap
│       │   ├── TripExpenses
│       │   └── ...
│       │
│       └── lib/                    # Shared utilities and hooks
│
├── server/                         # Express + Mongoose backend
│   ├── index.js                    # Express app and server setup
│   ├── package.json
│   │
│   ├── models/                     # MongoDB schemas
│   │   ├── User
│   │   ├── Trip
│   │   ├── Expense
│   │   ├── Settlement
│   │   ├── ItineraryStop
│   │   └── TripLocation
│   │
│   └── routes/                     # API route handlers
│       ├── auth.js
│       ├── budget.js
│       ├── expenses.js
│       ├── itinerary.js
│       ├── locations.js
│       └── settlements.js
│
└── README.md
```

**Request flow:**

Frontend (React) → Express REST API → Authentication & Session Middleware → Route Handlers → Mongoose Models → MongoDB

---

## ⚙️ Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- MongoDB (local or hosted)
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Aditya-deshmukh-1410/Yatri360.git

cd Yatri360
```

### 2. Configure the Server

Create a `.env` file inside the `server/` directory.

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

**Important:**

- `MONGODB_URI` is required on startup.
- `SESSION_SECRET` must contain at least 32 UTF-8 bytes.
- Google OAuth variables are required only when using Google Sign-In.
- Never commit your actual `.env` file or credentials.
- In production (`NODE_ENV=production`), the backend serves the built `client/dist` bundle directly.

### 3. Install Dependencies

Install backend dependencies:

```bash
cd server
npm install
```

Install frontend dependencies:

```bash
cd ../client
npm install
```

### 4. Run the Backend

Open a terminal:

```bash
cd server
node index.js
```

The backend listens on:

```text
http://localhost:10000
```

### 5. Run the Frontend

Open another terminal:

```bash
cd client
npm run dev
```

The frontend runs at:

```text
http://localhost:5173
```

The Vite development server proxies `/api` requests to `http://localhost:10000`.

---

## 📜 Available Scripts

Run these commands inside `client/`:

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Build the production bundle into `client/dist`. |
| `npm run lint` | Run oxlint. |
| `npm run preview` | Preview the production build. |

**Backend startup:**

```bash
cd server
node index.js
```

---

## 🔌 API Overview

| Prefix / Endpoint | Purpose |
|---|---|
| `GET /api/health` | Database connectivity health check. |
| `/api/auth` | Register, login, logout, current session (`/me`) and Google OAuth. |
| `/api/trips` | List/create trips, join via invite (`/join`), manage dates, invitations and members. |
| `/api/trips/:tripId/budget` | Retrieve or update trip budget. |
| `/api/trips/:tripId/expenses` | List, create and soft-delete trip expenses. |
| `/api/trips/:tripId/settlements` | List and record member repayments. |
| `/api/trips/:tripId/itinerary` | List, create, edit and update itinerary stop statuses. |
| `/api/trips/:tripId/locations` | Start, update, fetch and stop live location sharing. |

---

## 🖼️ Screenshots

### 1. Sign Up
![Sign up](images/Yatra360%20Jaipur%20Signup%20Experience.png)

### 2. Sign In
![Sign in](images/Yatra360%20Hawa%20Mahal%20Sign-In.png)

### 3. Trip Dashboard and Budget
![Trip dashboard](images/Yatra360%20Kerala%20Escape%20Dashboard.png)

### 4. Invite a Traveler
![Invite code](images/Yatra360%20invite.png)

### 5. Join a Trip
![Join a trip](images/Yatra360%20join.png)

### 6. Day-wise Itinerary
![Itinerary](images/Yatra360%20Kerala%20Itinerary%20Dashboard.png)

### 7. Live Location Map
![Live location map](images/Yatra360%20Kerala%20Trip%20Map.png)

---

## 🧪 Testing
 
There is no automated test suite yet. Workflows to verify manually:
 
- [x] Register, sign in and sign out
- [x] Create a trip and set dates
- [x] Invite a member and join with the code
- [x] Add, edit and update itinerary stops
- [x] Add expenses with each split method
- [x] Set a budget and record a settlement
- [x] Start and stop live location sharing
 
## ⚠️ Known Limitations
 
- No automated tests.
- Trip notes are stored in browser `localStorage`, so they do not sync across devices or members.
- Invited members have view-only access.
- Invitation codes are single-use and expire after 24 hours.
- Location accuracy depends on the device and browser.


## 🤖 Code0 Usage Experience

### 1. Reviewing Expense-Splitting Logic
- **How Code0 helped:** Assisted in reviewing expense-splitting calculations, including equal distribution and handling of remaining amounts.
- **What I verified:** Reviewed a ₹100 expense split among 3 travelers to understand how the total amount is distributed.
- **Outcome:** Improved understanding of split calculations and identified areas where rounding and remainder handling needed attention.

### 2. Checking API Validation and Error Handling
- **How Code0 helped:** Reviewed expense and settlement API routes to identify potential validation issues and improve error handling.
- **What I verified:** Examined how the APIs handle invalid inputs, such as empty fields and negative expense amounts.
- **Outcome:** Identified validation improvements to make API requests more reliable and prevent invalid expense entries.

### 3. Debugging the Traveler Count
- **How Code0 helped:** Assisted in tracing traveler-count logic across trip details and membership data.
- **What I verified:** Reviewed how traveler information is retrieved and displayed across different dashboard sections.
- **Outcome:** Improved understanding of traveler-count handling and identified potential inconsistencies between displayed counts.

## 🤝 Contributing

Contributions and suggestions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Commit your changes.
5. Open a pull request.

---
