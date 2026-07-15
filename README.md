# Nodebrowser

Nodebrowser is a visual workflow builder for browser automation. Compose reusable workflows on a canvas, run them in managed Browserbase sessions with Stagehand, and inspect each step as it executes.

Nodebrowser is the next version of [Nodebase](https://github.com/drewsephski/nodebase).

## Features

- Visual, collaborative workflow canvas powered by React Flow and Liveblocks
- Browser actions for opening URLs, acting on pages, observing elements, and extracting data
- Autonomous browser-agent steps for multi-step tasks
- Trigger.dev execution with live step status, outputs, timing, and cancellation
- Browserbase session recordings and in-app replay
- Workflow input interpolation for passing one node's output into another
- Organization-based authentication and access with Clerk
- Neon Postgres persistence through Drizzle ORM
- Optional email steps powered by Resend

## Stack

- Next.js 16 and React 19
- TypeScript and Tailwind CSS
- Stagehand and Browserbase
- Trigger.dev
- React Flow and Liveblocks
- Clerk
- Neon and Drizzle ORM
- Sentry

## Getting started

### Prerequisites

- Node.js 20 or newer
- A Neon database
- Clerk, Trigger.dev, Liveblocks, and Browserbase accounts
- A Resend account if you want to use email steps

### Installation

```bash
git clone https://github.com/drewsephski/nodebrowser.git
cd nodebrowser
npm install
cp .env.example .env.local
```

Fill in the required values in `.env.local`, then prepare the database:

```bash
npm run db:migrate
```

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Environment variables

The complete list is documented in [`.env.example`](./.env.example). The core services require:

- Clerk publishable and secret keys
- Neon pooled and unpooled database URLs
- Trigger.dev secret key
- Liveblocks public and secret keys
- Browserbase API key

Sentry and Resend configuration is optional unless you use their related features.

## Development

```bash
npm run lint
npm run typecheck
npm run build
```

Database schema changes are managed with Drizzle:

```bash
npm run db:generate
npm run db:migrate
```

## Adding workflow nodes

Workflow node definitions live in `features/workflows/nodes/`. Each new action node needs:

1. An executor implementation.
2. An entry in `node-executors.ts`.
3. A manifest entry in `node-registry.ts`.

The workflow canvas and run task are registry-driven and pick up registered nodes automatically.
