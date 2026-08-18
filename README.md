# Wantace Roof Estimator

A production-shaped full-stack roof estimating application built for the Wantace assignment.

## Stack
- React + Vite frontend
- Node.js + Express API
- MongoDB + Mongoose persistence
- JWT-based owner authentication

## Features
- Database-driven multi-step public estimator
- Server-side estimate calculation
- Lead capture with answers and estimate range
- Owner login and owner dashboard
- Owner can edit labels, rates, multipliers and activate/deactivate questions
- Changes are immediately reflected by the public estimator without a frontend redeploy
- No pricing rules or estimator questions are hardcoded in the React UI

## Project structure

```text
client/   React public estimator + owner UI
server/   Express API, MongoDB models, calculation service
```

## Requirements
- Node.js 20+
- MongoDB database (local MongoDB or MongoDB Atlas)

## Local setup

1. Install dependencies:

```bash
npm run install:all
```

2. Copy the environment template:

```bash
copy server\\.env.example server\\.env
```

On macOS/Linux use `cp server/.env.example server/.env`.

3. Set `MONGODB_URI`, `JWT_SECRET`, `OWNER_EMAIL`, and `OWNER_PASSWORD` in `server/.env`.

4. Start both apps:

```bash
npm run dev
```

Frontend: http://localhost:5173
API: http://localhost:4000

5. Seed the supplied client configuration:

```bash
npm --prefix server run seed
```

The seed command is safe to run against a new database. It creates/updates the configuration and does not create duplicate seed leads.

## Test owner login
Use the owner email/password from your environment variables. Do not commit real credentials.

## Deployment

### Backend (Render/Railway)
Create a Node web service from the `server` directory.

Build command: `npm install`
Start command: `npm start`

Environment variables:
- `MONGODB_URI`
- `JWT_SECRET`
- `OWNER_EMAIL`
- `OWNER_PASSWORD`
- `CLIENT_ORIGIN` (your deployed frontend URL)
- `PORT` (optional; hosting provider usually supplies it)

### Frontend (Vercel)
Create a Vite app from the `client` directory.

Build command: `npm run build`
Output directory: `dist`

Set `VITE_API_URL` to the deployed backend URL, for example `https://your-api.example.com/api`.

## API overview
- `GET /api/config` - active estimator configuration
- `POST /api/estimate` - calculate an estimate from current database configuration
- `POST /api/leads` - validate and store a lead
- `POST /api/auth/login` - owner login
- `GET /api/admin/config` - owner configuration
- `PUT /api/admin/config` - owner configuration update
- `GET /api/admin/leads` - captured leads

## Calculation
The server calculates:

`base = roofArea × materialRate`

`adjusted = base × pitchMultiplier × storiesMultiplier`

`tearOff = roofArea × tearOffRate`

`subtotal = adjusted + tearOff + permitFee`

`low = subtotal × (1 - rangeSpreadPct/100)`

`high = subtotal × (1 + rangeSpreadPct/100)`

The waste factor is applied to roof area before material pricing. The formula and assumptions are documented in `DECISIONS.md`.

## Notes
This assignment intentionally keeps the architecture small and explainable. Stretch goals are not included because a finished core product is more valuable than partially finished extras in a 24-hour exercise.
