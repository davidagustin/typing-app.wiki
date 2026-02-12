# Deployment

TypeCode is deployed on Cloudflare Workers for global edge performance.

---

## Prerequisites

- Node.js 18+
- npm 9+
- A [Cloudflare account](https://dash.cloudflare.com/sign-up) (free tier works)
- [wrangler CLI](https://developers.cloudflare.com/workers/wrangler/) (included as a dev dependency)

---

## Local Development

```bash
git clone https://github.com/davidagustin/typing-app.git
cd typing-app
npm install
npm run dev
```

The development server starts at `http://localhost:5173` with hot module replacement.

---

## Production Build

```bash
npm run build
```

This generates:
- `build/client/` -- Optimized client bundle (JS, CSS, assets)
- `build/server/` -- Cloudflare Workers server bundle (SSR)

---

## Deploy to Cloudflare Workers

```bash
npm run deploy
```

This runs `wrangler deploy`, which:
1. Uploads the build output to Cloudflare
2. Configures the Worker with settings from `wrangler.json`
3. Makes the app available at your Workers subdomain

### Configuration

The `wrangler.json` file controls deployment:

```json
{
  "name": "typing-app",
  "main": "./workers/app.ts",
  "compatibility_date": "2025-10-08",
  "compatibility_flags": ["nodejs_compat"],
  "observability": { "enabled": true },
  "upload_source_maps": true
}
```

Key settings:
- `name` -- The Worker name (determines the `*.workers.dev` subdomain)
- `compatibility_date` -- Controls which Workers runtime features are available
- `nodejs_compat` -- Enables Node.js API compatibility in the Workers runtime
- `observability` -- Enables logging and tracing in the Cloudflare dashboard
- `upload_source_maps` -- Uploads source maps for debugging production errors

---

## Preview Deployments

Deploy a preview version without affecting production:

```bash
npx wrangler versions upload
```

Then promote to production after verification:

```bash
npx wrangler versions deploy
```

---

## All Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Start local dev server with HMR |
| `npm run build` | Build for production |
| `npm run preview` | Build and preview locally |
| `npm run deploy` | Deploy to Cloudflare Workers |
| `npm run check` | Type check + build + dry-run deploy |
| `npm run typecheck` | TypeScript type verification |
| `npm run cf-typegen` | Generate Cloudflare + React Router types |

---

## Architecture Notes

### Why Cloudflare Workers?

- **Edge SSR** -- HTML is rendered at the nearest data center to the user
- **Global distribution** -- 300+ data centers worldwide
- **No cold starts** -- Workers use V8 isolates, not containers
- **Free tier** -- 100,000 requests/day on the free plan
- **Source maps** -- Production errors include original TypeScript line numbers

### Why SSR?

Even though TypeCode is primarily a client-side interactive app, SSR provides:
- Faster first paint (HTML arrives pre-rendered)
- Better SEO (search engines see full content)
- Bot detection (via `isbot` library) prevents unnecessary rendering
