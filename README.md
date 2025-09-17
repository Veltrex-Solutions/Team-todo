# Veltrex Shared Todo

A pnpm monorepo for the shared todo application.

## Structure

- `apps/web` - Next.js 15 web application
- `packages/ui` - Shared UI components
- `packages/db` - Database utilities and schemas

## Local Development

1. Install dependencies:
   ```bash
   pnpm i
   ```

2. Start the development server:
   ```bash
   pnpm dev
   ```

The web app will be available at http://localhost:3000

## Available Scripts

- `pnpm dev` - Start development server for web app
- `pnpm build` - Build the web app for production
- `pnpm start` - Start the production server
- `pnpm lint` - Run linting across all packages
- `pnpm test` - Run tests across all packages
