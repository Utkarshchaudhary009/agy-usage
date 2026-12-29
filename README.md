# agy-usage

Cloud dashboard for tracking Antigravity coding agent quota and usage across multiple Google accounts.

Live site: [agy-usage.vercel.app](https://agy-usage.vercel.app)

## Features

- Multi-account Google OAuth linking and encrypted token refresh (`src/app/api/auth/google/`, `src/lib/google/`).
- Live quota polling and historical usage charts built with Recharts (`(dashboard)/page.tsx`, `(dashboard)/history/`).
- Scheduled and manual wakeup runs backed by Inngest (`src/lib/inngest/functions/`, `(dashboard)/wakeup/`).
- Clerk authentication for dashboard access (`/sign-in`, `/sign-up`).
- Supabase database storage and Upstash Redis rate limiting (`supabase/`, `src/lib/api/rate-limit.ts`).

## Stack

- Next.js 16 and React 19
- Clerk for authentication
- Supabase (database only)
- Inngest for scheduled quota polling and wakeup jobs
- Upstash Redis and `@upstash/ratelimit`
- Radix UI, Tailwind CSS 4, Recharts, and Sonner
- Biome for linting and formatting, Bun (`bun@1.3.14`) as package manager

## API routes

- `/api/health`
- `/api/auth/google/link` and `/api/auth/google/callback`
- `/api/accounts/[id]` and `/api/accounts/[id]/refresh-token`
- `/api/quota` and `/api/quota/history`
- `/api/wakeup/config`, `/api/wakeup/history`, and `/api/wakeup/trigger`
- `/api/inngest`

## Environment variables

Copy `.env.local.example` to `.env.local` and supply your own values:

- Clerk: `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `NEXT_PUBLIC_CLERK_SIGN_IN_URL`, `NEXT_PUBLIC_CLERK_SIGN_UP_URL`
- Supabase: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SERVICE_ROLE_KEY`
- Google OAuth: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `NEXT_PUBLIC_APP_URL`
- Token encryption: `COOKIE_ENCRYPTION_KEY` (32-byte hex string)
- Inngest: `INNGEST_EVENT_KEY`, `INNGEST_SIGNING_KEY`
- Upstash Redis: `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`

## Local development

```sh
bun install
bun run dev
```

Note that `package.json` defines `prebuild` and `postbuild` scripts that temporarily copy `.env.local.example` to `.env.local` during `bun run build` and remove it afterward. Set real variables through your hosting environment when deploying.

## Checks

```sh
bun run lint
bun run build
```

Format with `bun run format` or auto-fix lint issues with `bun run lint:write`.
