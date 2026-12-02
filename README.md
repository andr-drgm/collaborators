<p align="center">
  <img src="public/logo.svg" alt="Collaborators logo" width="96" />
</p>

<h1 align="center">Collaborators</h1>

<p align="center">
  <strong>Put a USDC bounty on any GitHub issue — get paid when your pull request merges.</strong>
</p>

<p align="center">
  <a href="https://collaborators.build">collaborators.build</a>
</p>

---

Collaborators is a bounty marketplace for open-source work. A maintainer or sponsor attaches a **USDC bounty** to a public GitHub issue; a contributor solves the issue with a pull request and registers that PR as a solution. When the PR is merged, a signed GitHub webhook verifies the merge against the registered submission, marks the bounty solved, and credits the bounty amount to the solver's Collaborators account.

There is no separate job board to monitor and no invoice to chase: the issue, the PR, and the payout record all live in one flow.

## How it works

### For bounty posters (maintainers & sponsors)

1. **Sign in with GitHub.** Authentication is handled by [Privy](https://privy.io); an embedded Solana wallet is created for you automatically on login if you don't already have one.
2. **Find an issue.** From the dashboard's **Search Issues** tab, search GitHub issues across public repositories (your own repos included under **My Issues**).
3. **Attach a bounty.** Set a USDC amount for the issue. One bounty per issue; the bounty is `ACTIVE` as soon as it's created.
4. **Review pull requests as usual.** Solutions arrive as normal GitHub PRs — nothing about your review workflow changes.
5. **Merge to solve.** Merging the PR that a contributor registered as their solution closes the loop automatically (see *What happens on merge* below).

### For contributors (solvers)

1. **Sign in with GitHub** via Privy and make sure your GitHub account is linked — submissions are matched against your GitHub username, so this step is required before you can submit.
2. **Browse the Active Bounties tab** in the dashboard and pick an issue.
3. **Do the work and open a pull request** in the bountied repository, the way you normally would.
4. **Register your PR as a solution** ("Submit Solution") with its GitHub PR URL. Rules enforced by the API:
   - the PR must live in the same repository as the bounty;
   - you can't submit to your own bounty;
   - one submission per contributor per bounty.
5. **Get credited on merge.** When a maintainer merges your PR, the webhook verifies that the merged PR's number and author match your submission, marks the bounty `SOLVED`, approves your submission, and credits the bounty amount to your Collaborators account balance.

### What happens on merge (the webhook flow)

`POST /api/github/webhook` receives GitHub events and is the backbone of the marketplace:

- Every payload is verified against `GITHUB_WEBHOOK_SECRET` (HMAC-SHA256). The endpoint **fails closed**: an invalid signature — or a missing secret — is rejected with `401`.
- `ping` events register the repository in the bot-installation tracker.
- `issues` events keep bounty state in sync (for example, closing an issue with no merged PR cancels its active bounty).
- `pull_request` events with `action: closed` and `merged: true` look for a pending submission whose PR number **and** author match the merged PR. The match runs in a transaction with an idempotency guard, so a redelivered webhook can never credit a solver twice.
- On a match: the bounty becomes `SOLVED`, the submission becomes `APPROVED` and verified, and the solver's balance is credited with the bounty amount.

## Features

- **USDC bounties on GitHub issues** — one bounty per issue, enforced by a database uniqueness constraint.
- **GitHub-native solving** — solutions are ordinary pull requests; no separate patch submission format.
- **Merge-verified crediting** — signature-verified webhooks, PR-author matching, and idempotent, exactly-once crediting.
- **Frictionless onboarding** — GitHub sign-in through Privy with an embedded Solana wallet created on login; external wallets can be linked as well.
- **A dashboard built around the workflow** — Search Issues, My Issues, Active Bounties, and My Bounties tabs, plus bot-installation status for your repositories.
- **Submission safeguards** — server-side PR-URL parsing (the PR number is derived from the URL, never trusted from the client), same-repo enforcement, and amount validation on bounty creation.

## Tech stack

Everything below is taken from `package.json` and the source tree — no aspirational entries.

| Layer | Technology |
| --- | --- |
| Framework | [Next.js](https://nextjs.org) 15.3.9 (App Router, Turbopack dev server) |
| UI | [React](https://react.dev) 19.1.9, TypeScript 5.8 |
| Styling & motion | [Tailwind CSS](https://tailwindcss.com) v4, [GSAP](https://gsap.com) 3.13, [OGL](https://github.com/oframe/ogl) 1.0 (WebGL) |
| Auth & wallets | [Privy](https://privy.io) — `@privy-io/react-auth` 3.3, `@privy-io/server-auth` 1.32 (GitHub login, embedded Solana wallets) |
| Blockchain | Solana — `@solana/web3.js` 1.98, `@solana/spl-token` 0.4 (devnet is the default chain in the Privy config; mainnet is also configured) |
| Database | PostgreSQL via [Prisma](https://www.prisma.io) 6 (`@prisma/client` 6.18) |
| GitHub | `@octokit/core` 7, GitHub webhooks |
| Tooling | pnpm, ESLint 9, Husky 9 pre-commit hook (`pnpm lint`) |
| Deployment | Vercel (`vercel.json`: `prisma generate && prisma db push && next build`) |

## Getting started

### Prerequisites

- **Node.js 20 LTS** (the repo's type definitions target Node 20; Next.js 15 requires ≥ 18.18)
- **pnpm**
- **PostgreSQL** — a local instance or any hosted Postgres you can reach with a connection string
- **A Privy application** — create one at [privy.io](https://privy.io) and note its App ID and App Secret

### 1. Clone and install

```bash
git clone https://github.com/andr-drgm/collaborators.git
cd collaborators
pnpm install
```

`pnpm install` also runs `prisma generate` (postinstall) and installs the Husky git hooks (`prepare`).

### 2. Configure environment variables

> **Note:** this repository does not currently ship an `.env.example` file. Create `.env.local` in the project root with the variables below — these are the ones the codebase actually reads.

| Variable | Required | Used for |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string (Prisma) |
| `NEXT_PUBLIC_PRIVY_APP_ID` | Yes | Privy app ID — used by both the client provider and the server auth client |
| `PRIVY_APP_SECRET` | Yes | Privy app secret (server-side token verification) |
| `GITHUB_WEBHOOK_SECRET` | Yes, for webhooks | HMAC secret for `/api/github/webhook`; the endpoint rejects all events if it is unset |
| `GITHUB_TOKEN` or `GITHUB_ACCESS_TOKEN` | No | Fallback token for GitHub API calls (see `PRIVY_SETUP.md`) |

```bash
# .env.local
DATABASE_URL="postgresql://user:password@localhost:5432/collaborators"
NEXT_PUBLIC_PRIVY_APP_ID="your-privy-app-id"
PRIVY_APP_SECRET="your-privy-app-secret"
GITHUB_WEBHOOK_SECRET="a-long-random-string"
```

### 3. Configure Privy

In the Privy dashboard for your app:

1. Enable **GitHub** as a login method (it is the only method enabled in `src/app/PrivyProviders.tsx`).
2. Under GitHub settings, enable **"Return OAuth tokens"** — without it, GitHub API calls return empty data or fail.
3. Enable **embedded wallets** for **Solana**, with "create on login for users without wallets".
4. Add `localhost:3000` (and your production domain) to the allowed domains.

Full walkthrough: [`PRIVY_SETUP.md`](PRIVY_SETUP.md).

### 4. Set up the database

```bash
pnpm prisma migrate dev   # applies the migrations in prisma/migrations
```

(`pnpm prisma db push` also works for a quick local schema sync — it's what the Vercel build uses.)

### 5. Run the dev server

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000). The dev server runs Next.js with Turbopack.

### Available scripts

| Script | What it does |
| --- | --- |
| `pnpm dev` | Start the dev server (`next dev --turbopack`) |
| `pnpm build` | `prisma generate && next build` |
| `pnpm start` | Start the production server |
| `pnpm lint` | Run ESLint (also runs automatically as a pre-commit hook) |

## GitHub webhook setup

To make merge-to-solved automation work for a deployment, add a webhook to the repositories you want tracked:

1. Repository **Settings → Webhooks → Add webhook**.
2. **Payload URL:** `https://<your-deployment>/api/github/webhook`
3. **Content type:** `application/json`
4. **Secret:** the same value as your `GITHUB_WEBHOOK_SECRET`. This is **required**, not optional — unverifiable events are rejected.
5. **Events:** choose "Let me select individual events" and enable **Issues** and **Pull requests**.

### Testing the webhook flow locally

The repo ships a smoke check that seeds a bounty and a submission against a **local** database, then sends signed webhook events and asserts the bounty is solved and the solver credited exactly once — including webhook redelivery and the issue-closed-before-merge ordering:

```bash
DATABASE_URL="postgresql://user:password@localhost:5432/collaborators" \
GITHUB_WEBHOOK_SECRET="your-secret" \
BASE_URL=http://localhost:3000 \
node scripts/check-webhook.mjs
```

The script refuses to run against a non-local `DATABASE_URL`.

## API overview

Route handlers live under `src/app/api`. Requests that act as a user require a Privy access token (`Authorization: Bearer <token>`).

| Endpoint | Description |
| --- | --- |
| `GET /api/bounties` | List bounties (`?status=ACTIVE|SOLVED|EXPIRED|CANCELLED`, `limit`, `offset`) |
| `POST /api/bounties` | Create a bounty on a GitHub issue |
| `GET /api/bounties/[id]` | Fetch a single bounty |
| `GET /api/bounties/my` | Bounties posted by the current user |
| `GET /api/bounties/solved` | Solved bounties |
| `POST /api/bounties/submissions` | Register a PR as a solution for a bounty |
| `GET /api/bounties/submissions` | List submissions (yours, or for a given `bountyId`) |
| `POST /api/github/webhook` | GitHub webhook receiver (signature-verified) |
| `GET /api/user/me` | Current user's profile, including wallet address and balance |
| `GET /api/github/issues`, `/api/github/search/issues`, `/api/github/user/issues` | GitHub issue lookup and search used by the dashboard |
| `POST /api/github/bot/installation` | GitHub bot installation tracking |

The data model behind these routes — `User`, `Bounty`, `BountySubmission`, `BotInstallation` — is defined in [`prisma/schema.prisma`](prisma/schema.prisma). Bounty lifecycle: `ACTIVE → SOLVED / EXPIRED / CANCELLED`; submission lifecycle: `PENDING → APPROVED / REJECTED`.

## Project structure

```text
.
├── prisma/
│   ├── schema.prisma          # User, Bounty, BountySubmission, BotInstallation, …
│   └── migrations/            # Database migrations
├── public/                    # Static assets (logo, icons)
├── scripts/
│   └── check-webhook.mjs      # Local smoke check for the webhook bounty flow
├── src/
│   ├── app/
│   │   ├── page.tsx           # Landing page
│   │   ├── dashboard/         # Marketplace dashboard (Search Issues / My Issues /
│   │   │                      #   Active Bounties / My Bounties)
│   │   ├── PrivyProviders.tsx # Privy provider + Solana chain configuration
│   │   └── api/               # Route handlers: bounties, github, user, projects, auth
│   ├── components/            # Dashboard components, UI primitives, bot status
│   ├── hooks/                 # usePrivyAuth and related hooks
│   ├── lib/
│   │   ├── privy.ts           # Server-side Privy verification + user sync
│   │   └── github-webhook.ts  # Webhook signature verification
│   ├── services/github.ts     # GitHub API service (Octokit)
│   └── utils/
├── PRIVY_SETUP.md             # Step-by-step Privy configuration guide
├── MIGRATION_SUMMARY.md       # Notes on the dashboard's move to the bounty marketplace
└── vercel.json                # Deployment configuration
```

## Contributing

Contributions are welcome — including through the bounties posted on this repository's own issues.

1. Fork the repository and create a branch for your change.
2. Install dependencies with `pnpm install` (this also sets up the Husky pre-commit hook, which runs `pnpm lint`).
3. Make your change, and run `pnpm lint` and `pnpm build` before pushing.
4. Open a pull request describing what changed and why. If your PR solves a bountied issue, register it as a solution on [collaborators.build](https://collaborators.build) as described in *For contributors* above.

## License

No license file is currently included in this repository, so no open-source license is granted by default. All rights are reserved by the project owner unless a license is added.

## Support

- **Privy configuration problems:** see [`PRIVY_SETUP.md`](PRIVY_SETUP.md), including its troubleshooting section (the "Return OAuth tokens" setting is the most common gotcha).
- **Bugs and feature requests:** open a GitHub issue.
