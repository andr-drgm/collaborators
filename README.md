# Collaborators

**A GitHub bounty marketplace: turn open-source issues into USDC rewards.**

Post a USDC bounty on any public GitHub issue. Contributors solve it with a pull request. When the PR is merged, a bot verifies the fix and the escrowed USDC is released automatically to the contributor's connected Solana wallet — no manual payout, no middleman.

- **For bounty posters:** fund an issue once, the escrow holds the reward until a merged PR closes it.
- **For contributors:** find bounties, submit a PR, get paid in USDC when it merges.
- **Live app:** https://collaborators.build

## How it works

1. **Log in with GitHub** — sign in via Privy; your GitHub identity is linked to your account.
2. **Link your Solana wallet** — connect Phantom, Solflare, or use the embedded wallet Privy creates for you. This is where USDC rewards are paid.
3. **Browse bounties** — search GitHub issues carrying USDC bounties, across any public repository.
4. **Solve with a pull request** — work the issue, open a PR that references it.
5. **Get paid automatically** — the GitHub bot tracks the PR; once it is merged and verified, the escrowed USDC is released to your connected wallet.

Bounty posters create a bounty on an issue and the USDC is escrowed up front, so a merged solution is guaranteed to be paid.

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 15 (App Router, Turbopack), React 19, TypeScript |
| Auth & wallets | Privy (GitHub login, embedded Solana wallets) |
| Blockchain | Solana — `@solana/web3.js`, `@solana/spl-token` (USDC) |
| Database | Prisma 6 + PostgreSQL |
| GitHub integration | Octokit, GitHub App webhooks (signature-verified) |
| Styling | Tailwind CSS |
| Tooling | pnpm, Husky pre-commit hooks (`pnpm lint`), Vercel-ready |

## Project structure

```
src/
  app/
    api/
      auth/privy/          # Privy auth session
      bounties/            # CRUD for bounties, my bounties, solved bounties
      bounties/submissions/ # bounty solution submissions
      github/
        webhook/           # GitHub webhook: PR merges, issue events (signatures enforced)
        search/issues/     # search GitHub issues carrying bounties
        issues/details/    # issue details
        commits/           # commit tracking
        bot/installation/  # GitHub App installation
      projects/            # project pages, assignment, social approval
      user/me/             # current user
    (pages)                # dashboard, bounty board, project views
prisma/
  schema.prisma            # data model
  migrations/              # SQL migrations
```

Key API routes: `POST /api/bounties` (create), `GET /api/bounties` (list), `GET /api/bounties/[id]`, `GET /api/bounties/my`, `GET /api/bounties/solved`, `POST /api/bounties/submissions`, `POST /api/github/webhook`.

## Getting started

### Prerequisites

- Node.js 18+ and pnpm
- A PostgreSQL database (local or hosted)
- A GitHub account (for OAuth and the GitHub App webhook)
- A Solana wallet for testing payouts (devnet is fine for local work)

### Installation

```bash
git clone https://github.com/andr-drgm/collaborators.git
cd collaborators
pnpm install
```

Husky installs the pre-commit hook automatically (`pnpm lint` runs before each commit).

### Configuration

```bash
cp .env.example .env.local
```

Fill in `.env.local` with:

- **Privy** app credentials — see [PRIVY_SETUP.md](PRIVY_SETUP.md) for the full Privy setup.
- **GitHub OAuth App** credentials and callback URL (`http://localhost:3000/api/auth/callback/github` for local dev).
- **GitHub webhook secret** — required; webhook signatures are enforced.
- **Solana** RPC endpoint and escrow configuration.
- **Database** connection string for Prisma/PostgreSQL.

### Run it

```bash
pnpm dev      # start the dev server at http://localhost:3000
pnpm build    # prisma generate && next build
pnpm start    # run the production build
pnpm lint     # lint
```

## GitHub webhook

The bot listens on `POST /api/github/webhook`. It tracks pull requests against bountied issues and verifies merges, which triggers the USDC release. Configure the webhook on the GitHub App with the secret from your `.env.local`; signature verification is enforced, so requests without a valid signature are rejected.

## Contributing

Contributions are welcome — this repository itself runs on the bounty model above:

1. Find an open issue (issues with a USDC bounty are listed on https://collaborators.build).
2. Fork the repo, create a branch, make your change.
3. Open a pull request referencing the issue it solves.
4. When the PR is merged and verified by the bot, the escrowed USDC is released to your connected wallet.

For code changes, run `pnpm lint` before committing; the pre-commit hook enforces it. Documentation-only changes need no test run, but keep the copy aligned with the actual implementation in this repo.

## Support

- **Issues:** report bugs or request features via GitHub Issues.
- **Discussions:** ask questions in GitHub Discussions.
- **App:** https://collaborators.build

## License

No `LICENSE` file is currently present in this repository. The previous README claimed MIT, but no license file exists — treat the code as all rights reserved until the maintainer adds one.

---

**Collaborators** — transform your contributions. Build your reputation. Get rewarded.
