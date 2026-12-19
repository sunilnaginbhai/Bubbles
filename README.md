# Bubbles · Next.js starter

An early workspace for exploring sign-in, background jobs and reusable UI components. The landing page still shows the starter design.

## Project structure

- [Database schema](./db/schema.ts) defines the Drizzle data model.
- [Background functions](./lib/inngest/functions.ts) define Inngest jobs.
- [Interface components](./components/ui/) contain reusable controls.

## Run locally

Install with `npm ci`. Copy `.env.example` to `.env` and configure the services you plan to use. Run `npm run dev` for Next.js and `npm run inngest:dev` in a separate terminal when working on background jobs.
