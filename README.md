# Pennywise — Budget Tracker

A polished MERN mini project for keeping an eye on income, expenses, and monthly budgets. The React dashboard talks to an Express API, which stores transactions in MongoDB Atlas.

## Features

- Dashboard with balance, income, expense, and savings cards
- Monthly spending chart and category budget breakdown
- Add and delete transactions, search, and type filters
- Export visible transactions to CSV
- Responsive layout with demo data when the API is unavailable

## Stack

- React + Vite + Recharts
- Node.js + Express + Mongoose
- MongoDB Atlas
- Vercel (frontend) and Render (API)

## Run locally

1. Install Node.js 20 or newer.
2. Install the root and app dependencies:

   ```sh
   npm install
   npm install --prefix client
   npm install --prefix server
   ```

3. Copy `server/.env.example` to `server/.env` and set `MONGODB_URI` to an Atlas connection string. Copy `client/.env.example` to `client/.env` if the API is not at `http://localhost:5000`.
4. Start both apps with `npm run dev`.

The Vite frontend runs at `http://localhost:5173`; the API runs at `http://localhost:5000`. The API exposes `GET /api/health` and CRUD routes under `/api/transactions`.

## Deployment

### Render API

Use the included `render.yaml` Blueprint (or create a Node web service with root directory `server`, build command `npm install`, and start command `npm start`). Set `MONGODB_URI` to your Atlas connection string and `CLIENT_URL` to the deployed Vercel origin.

### Vercel frontend

Import the repository into Vercel. `vercel.json` configures the Vite build and output directory. Set `VITE_API_URL` to the public Render service URL, then redeploy.

### MongoDB Atlas

Create a database user with read/write access to the `pennywise` database and add the Render service's outbound IP ranges to the Atlas network access list. Keep credentials in Render environment variables; never commit `.env` files.

## Environment variables

See `server/.env.example` and `client/.env.example` for the local settings. `MONGODB_URI` and production origins are configured directly in the hosting dashboards.
