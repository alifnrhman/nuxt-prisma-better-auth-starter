# Nuxt + Prisma + Better Auth Starter

A Nuxt 4 boilerplate with authentication ready to go — **Prisma 7 (PostgreSQL)** + **Better Auth** (email & password). Leans on Nuxt/Nitro auto-imports to keep boilerplate minimal.

## Stack

| | |
|---|---|
| Framework | [Nuxt 4](https://nuxt.com) |
| ORM | [Prisma 7](https://www.prisma.io) (Rust-free client + `@prisma/adapter-pg` driver adapter) |
| Auth | [Better Auth](https://www.better-auth.com) |
| Database | PostgreSQL |
| UI | [@nuxt/ui](https://ui.nuxt.com), Tailwind CSS v4 |
| Runtime | [Bun](https://bun.sh) |

## Setup

### 1. Install dependencies

```bash
bun install
```

### 2. Configure environment

Copy `.env.example` to `.env`, then fill it in:

```bash
cp .env.example .env
```

```dotenv
DATABASE_URL="postgresql://user:password@localhost:5432/nuxt_boilerplate?schema=public"
BETTER_AUTH_SECRET=""   # generate: openssl rand -base64 32
BETTER_AUTH_URL="http://localhost:3000"
```

### 3. Set up the database

Make sure PostgreSQL is running and `DATABASE_URL` is valid, then run the migration:

```bash
bun run db:migrate
```

This creates the `user`, `session`, `account`, and `verification` tables.

### 4. Start the dev server

```bash
bun run dev
```

Open `http://localhost:3000`.

## Scripts

| Script | Purpose |
|---|---|
| `bun run dev` | Dev server at `http://localhost:3000` |
| `bun run build` | Production build |
| `bun run preview` | Preview the production build locally |
| `bun run db:migrate` | Create & apply migrations (`prisma migrate dev`) |
| `bun run db:reset` | Reset the database — drop, re-migrate, re-seed (destructive) |
| `bun run db:studio` | Open Prisma Studio |

> The Prisma client is generated automatically via `postinstall` (`nuxt prepare && prisma generate`).

## Structure

```
├── nuxt.config.ts             # Modules, CSS, color mode (default: light)
├── prisma/
│   ├── schema.prisma          # Models: User, Session, Account, Verification
│   └── generated/client/      # Prisma client (gitignored, generated output)
├── prisma.config.ts           # Prisma 7 config (schema, migrations, datasource url)
├── server/
│   ├── utils/
│   │   ├── prisma.ts          # PrismaClient singleton + PrismaPg adapter → auto-imported as `prisma`
│   │   └── auth.ts            # Better Auth instance → auto-imported as `auth`
│   └── api/auth/[...all].ts   # Better Auth request handler
└── app/
    ├── app.vue                # Root: <UApp> → <NuxtLayout> → <NuxtPage>
    ├── layouts/
    │   └── default.vue        # Default layout (header + content slot)
    ├── pages/
    │   └── index.vue          # Home page ("/")
    ├── utils/
    │   └── auth-client.ts     # Vue client → auto-imported as `authClient`, `signIn`, etc.
    └── assets/css/main.css    # Tailwind + Nuxt UI entry
```

### Auto-imports

- `prisma` & `auth` in `server/utils/` → available across all server (Nitro) code, no `import` needed.
- `authClient`, `signIn`, `signUp`, `signOut`, `useSession` in `app/utils/` → available in components/pages.

## Authentication

All auth endpoints are handled at `/api/auth/*` by Better Auth. Example sign up:

```bash
curl -X POST http://localhost:3000/api/auth/sign-up/email \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123","name":"Test"}'
```

On the client (components/pages):

```vue
<script setup lang="ts">
// authClient auto-imported from app/utils/auth-client.ts
const { data: session } = await authClient.useSession(useFetch)

async function login() {
  await signIn.email({ email: "test@example.com", password: "password123" })
}
</script>
```

To add other methods (OAuth, etc.), edit `server/utils/auth.ts`. See the [Better Auth docs](https://www.better-auth.com/docs).

## UI

Built on [@nuxt/ui](https://ui.nuxt.com) v4 with Tailwind CSS v4.

- **Color mode** defaults to **light** and does not follow the system preference (`colorMode` in `nuxt.config.ts`). Users can still toggle it explicitly via `useColorMode()`.
- **Toasts** work out of the box — `<UApp>` in `app.vue` mounts the toaster, so just call `useToast()`:

  ```ts
  const toast = useToast()
  toast.add({ title: "Saved", description: "Your changes are saved", color: "success" })
  ```

## Notes

- **Regenerating the schema via the Better Auth CLI**: `better-auth cli generate` loads `auth.ts` outside of Nitro, so the auto-imported `prisma` isn't resolved. If you need to regenerate, temporarily add `import { prisma } from "./prisma"` to `server/utils/auth.ts` while running the CLI, or edit the models in `schema.prisma` by hand.
- **Prisma 7**: the datasource `url` is supplied via `prisma.config.ts`, not in the schema's `datasource` block.
