<img src="assets/icon.svg" width="64" height="64" alt="">

# openDiscord

Open-source community platform you can host yourself. *Communities belong to everyone.*

**The official hosted instance at opendiscord.app is offline and no longer accepts registrations.**
[Self-hosting](#self-host) remains available and does not depend on the official instance.
See [support](SUPPORT.md) for what to do if you have a question.

> **Project status: maintenance mode.** Communities with private channels and role permissions, realtime chat with
> mentions, unread state, replies, reactions, pins, threads, Markdown, search, images and files, voice and
> video channels with screen sharing (optional LiveKit), presence, notifications (in-app, desktop, Web Push),
> blocking, AutoMod, anti-raid controls, bots, webhooks and a public API, community export/import, GDPR
> export and deletion, 2FA and passkeys — all covered by automated tests ([roadmap](docs/ROADMAP.md)).
> Home with friends and profile status, custom emoji and stickers, public channels and discovery.
> **1:1 and group DMs, including DM attachments, are end-to-end encrypted.** Voice media uses
> end-to-end encryption on supported browsers; unsupported browsers refuse calls. Community text
> and its attachments are readable by the operator ([privacy](docs/PRIVACY.md)). No independent
> security or cryptographic integration audit has been completed. See [beta readiness](docs/OPEN-BETA-READINESS.md).

## Stack

Next.js (App Router) · PostgreSQL 18 + Drizzle · Better Auth · Tailwind CSS + shadcn/ui ·
Server-Sent Events over Postgres LISTEN/NOTIFY · Docker Compose + Caddy · optional LiveKit (voice/video),
S3-compatible storage (attachments) and Web Push

## Self-host

```sh
cp .env.example .env   # set DOMAIN, POSTGRES_PASSWORD, BETTER_AUTH_SECRET
docker compose up -d --build
```

Point your domain's DNS at the server; Caddy obtains TLS certificates automatically.
Ports 80 and 443 must be free on the host. Migrations run on every start via the one-shot `migrate` service.
Backups, upgrades and security notes: [docs/SELF-HOSTING.md](docs/SELF-HOSTING.md).

## Develop

```sh
docker compose -f compose.dev.yaml up -d      # Postgres 18 on 127.0.0.1:5433 (DEV_DB_PORT to change)
cp apps/web/.env.example apps/web/.env
pnpm install
pnpm db:migrate
pnpm dev                                      # http://localhost:3000
```

| Command | Purpose |
| --- | --- |
| `pnpm test` | Vitest unit and integration tests (need the dev database) |
| `pnpm build && pnpm test:e2e` | Playwright against the production build (desktop + mobile, axe a11y checks) |
| `pnpm typecheck` / `pnpm lint` | Static checks |
| `pnpm db:generate` | Create a migration after editing `apps/web/src/db/app-schema.ts` |
| `pnpm --filter web auth:schema` | Regenerate Better Auth tables after changing auth plugins |

## Documentation

[Instance administration](docs/INSTANCE-ADMINISTRATION.md) · [API](docs/API.md) · [Architecture](docs/ARCHITECTURE.md) · [Decisions](docs/DECISIONS.md) · [Threat model](docs/THREAT-MODEL.md) ·
[Privacy](docs/PRIVACY.md) · [Roadmap and gap analysis](docs/ROADMAP.md) · [Self-hosting](docs/SELF-HOSTING.md) ·
[Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md)

## License

[AGPL-3.0](LICENSE). If you run a modified version as a network service, you must offer its
source to your users.
