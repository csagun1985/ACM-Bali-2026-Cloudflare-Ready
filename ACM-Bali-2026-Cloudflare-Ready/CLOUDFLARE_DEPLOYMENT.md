# Cloudflare deployment

This repository is configured for **Cloudflare Workers** with static assets,
Cloudflare D1, R2 and the Workers Images binding.

## Upload to GitHub

1. Create an empty GitHub repository.
2. Upload the contents of this folder to the repository root. Do not upload the
   enclosing ZIP file as a single repository file.
3. Commit the files to the `main` branch.

## Connect GitHub to Cloudflare

In Cloudflare, create or connect a Worker using **Workers & Pages → Create →
Import a repository**, then select the GitHub repository.

Use these build settings:

- Production branch: `main`
- Root directory: `/`
- Build command: `npm run build`
- Deploy command: `npm run deploy:cloudflare:built`
- Node.js version: `22.13.0` or later

Wrangler 4.92 is locked in `package-lock.json`. On the first deployment it can
provision the D1 database and R2 bucket declared in
`wrangler.deploy.jsonc`. The deploy command then applies the included D1
migrations.

## Optional Team Leader PIN

To enable Team Leader Mode, add a secret named `TEAM_LEADER_PIN` in the
Worker's Cloudflare settings. Do not commit the PIN to GitHub.

## Local verification and deployment

Install the locked dependencies and run the complete verification suite:

```bash
npm ci
npm test
```

To deploy from a computer already authenticated with Cloudflare:

```bash
npm run deploy:cloudflare
```

## Expected build output

The build produces:

- `dist/server/index.js` — Cloudflare Worker entry point
- `dist/client/` — static assets
- `dist/.openai/drizzle/` — D1 migration bundle used by the site build

The deploy configuration uses the source migrations in `drizzle/` when running
`wrangler d1 migrations apply DB --remote`.
