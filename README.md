# LabBridge Agent

Interactive STEM lab diagnostic co-pilot with a Series vs. Parallel Circuit Bench, localized Socratic Tutor, and Teacher Action Card.

## Prerequisites

- **Node.js `v22.12.0` or newer** (required by `@google/genai`, `vite`, and `rolldown`, and used by `npm start` to run `server.ts` natively)
- A **Gemini API key** (`GEMINI_API_KEY`)
- *(Optional)* **Docker** for containerized production builds

## Local Setup & Development

1. **Install dependencies:**
   ```bash
   npm install --legacy-peer-deps
   ```
   > `--legacy-peer-deps` is required because `vite` declares an optional peer dependency on a newer `esbuild` version than pinned in `package.json`.
   > On Windows PowerShell, if `npm.ps1` is blocked by execution policy, use `npm.cmd` instead of `npm`.

2. **Configure environment variables:**
   Copy `.env.example` to `.env` and set your Gemini API key:
   ```env
   GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```
   This starts the Express backend and Vite dev middleware at `http://localhost:3000`.
   Health check endpoint: `GET http://localhost:3000/api/health`.

## Production Build & Run (Local)

1. **Build the client bundle into `dist/`:**
   ```bash
   npm run build
   ```

2. **Start the production server:**
   - **macOS / Linux:**
     ```bash
     NODE_ENV=production PORT=8080 npm start
     ```
   - **Windows PowerShell:**
     ```powershell
     $env:NODE_ENV="production"; $env:PORT="8080"; npm.cmd start
     ```

   When `NODE_ENV=production`, `server.ts` serves the built static assets from `dist/` and listens on `process.env.PORT` (or `3000` if `PORT` is unset).

## Run with Docker

1. **Build the production image:**
   ```bash
   docker build -t labbridge-agent .
   ```

2. **Run the container:**
   ```bash
   docker run --rm -p 8080:8080 -e GEMINI_API_KEY="YOUR_GEMINI_API_KEY" labbridge-agent
   ```
   Or pass your local `.env` file:
   ```bash
   docker run --rm -p 8080:8080 --env-file .env labbridge-agent
   ```
   The container sets `NODE_ENV=production` and `PORT=8080` by default (you can override `-e PORT=...` as needed) and serves the app at `http://localhost:8080`.

## Available Scripts

- `npm run dev` — Start Express + Vite dev server on port `3000` (`tsx server.ts`)
- `npm run build` — Build frontend assets to `dist/` (`vite build`)
- `npm start` — Run server (`node server.ts`)
- `npm run lint` — Type-check with TypeScript (`tsc --noEmit`)
- `npm run preview` — Preview built Vite bundle (`vite preview`)

