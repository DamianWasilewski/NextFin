# NextFin

A demo digital bank built with Next.js. All customers, accounts and money are fictional, and no real bank or payment provider is involved.

> **Status:** early development. The project setup is in place, and features are being added step by step.

## Tech stack

- [Next.js 16](https://nextjs.org) (App Router, Cache Components) and React 19
- TypeScript in strict mode
- Tailwind CSS 4
- ESLint and Prettier

## Run it locally

**You need** [Node.js](https://nodejs.org) 20.9 or newer, with npm.

1. Clone the repository and install the dependencies:

   ```bash
   git clone https://github.com/DamianWasilewski/NextFin.git
   cd NextFin
   npm ci
   ```

2. Create your local environment file:

   ```bash
   cp .env.example .env.local
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000).

## Environment variables

[`.env.example`](.env.example) contains placeholders for services that will be added later. **The app does not use any of them yet**, so it runs without changing the values.

| Variable                 | Purpose                                         |
| ------------------------ | ----------------------------------------------- |
| `DATABASE_URL`           | PostgreSQL connection string                    |
| `BETTER_AUTH_SECRET`     | Secret for signing sessions                     |
| `BETTER_AUTH_URL`        | Base URL of the app, used for authentication    |
| `NBP_API_URL`            | Exchange rates from the National Bank of Poland |
| `PARTNER_BANK_API_URL`   | Simulated partner bank API                      |
| `PAYMENT_WEBHOOK_SECRET` | Secret for verifying simulated payment webhooks |

Keep real values in `.env.local`, which Git ignores.

## Scripts

| Command                | What it does                                |
| ---------------------- | ------------------------------------------- |
| `npm run dev`          | Starts the development server               |
| `npm run build`        | Creates a production build                  |
| `npm start`            | Runs the production build                   |
| `npm run lint`         | Checks the code with ESLint                 |
| `npm run format`       | Formats the code with Prettier              |
| `npm run format:check` | Checks formatting without changing files    |
| `npm run typecheck`    | Generates route types and checks TypeScript |

## Project structure

```text
src/
  app/         routes, layouts and pages
  features/    code grouped by business feature
  db/          database schema and access
  lib/         shared utilities
```
