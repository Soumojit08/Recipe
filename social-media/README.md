# social-media

This project was created with [Better Fullstack](https://github.com/Marve10s/Better-Fullstack), a modern TypeScript stack that combines React, Vite SPA, Express, TS-REST, and more.

## Features

- **TypeScript** - For type safety and improved developer experience
- **React + Vite** - Client-routed React SPA powered by Vite
- **TailwindCSS** - CSS framework
- **shadcn/ui** - UI components
- **Express** - Fast, unopinionated web framework
- **Node.js** - Runtime environment
- **Prisma** - TypeScript-first ORM
- **PostgreSQL** - Database engine
- **Authentication** - Better Auth
- **Turborepo** - Optimized monorepo build system

## Getting Started

First, install the dependencies:

```bash
pnpm install
```

## Database Setup

This project uses PostgreSQL with Prisma.

1. Make sure you have a PostgreSQL database set up.
2. Update your `apps/server/.env` file with your PostgreSQL connection details.

3. Apply the schema to your database:

```bash
pnpm run db:push
```

Then, run the development server:

```bash
pnpm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser to see the web application.
The API is running at [http://localhost:3000](http://localhost:3000).

## Project Structure

```
social-media/
├── apps/
│   ├── web/         # Frontend application (React + Vite SPA)
│   └── server/      # Backend API (Express, TS-REST)
├── packages/
│   ├── api/         # API layer / business logic
│   ├── auth/        # Authentication configuration & logic
│   └── db/          # Database schema & queries
```

## Available Scripts

- `pnpm run dev`: Start all applications in development mode
- `pnpm run build`: Build all applications
- `pnpm run dev:web`: Start only the web application
- `pnpm run dev:server`: Start only the server
- `pnpm run check-types`: Check TypeScript types across all apps
- `pnpm run db:push`: Push schema changes to database
- `pnpm run db:studio`: Open database studio UI

## You can use better-fullstack cli to create this

You can reproduce this setup with the following command:

- `pnpm create better-fullstack@latest social-media --frontend react-vite --backend express --runtime node --database postgres --orm prisma --api ts-rest --auth better-auth --payments stripe --email resend --file-upload uploadthing --effect none --css-framework tailwind --ui-library shadcn-ui --shadcn-base radix --shadcn-style nova --shadcn-icon-library lucide --shadcn-color-theme neutral --shadcn-base-color neutral --shadcn-font inter --shadcn-radius small --ai none --state-management zustand --forms react-hook-form --validation zod --testing jest --animation framer-motion --realtime socket-io --job-queue bullmq --logging none --observability none --caching upstash-redis --cms none --search none --file-storage r2 --addons turborepo --examples none --db-setup neon --web-deploy none --server-deploy none --ai-docs claude-md agents-md --no-git --package-manager pnpm --install`
