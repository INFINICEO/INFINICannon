# INFINI — Kitchen Reference
*What exists, how it's configured. Static reference — read before touching anything.*
*Last updated: April 2026*

---

## Service Map

| Service | Purpose | Account / Org | Status |
|---------|---------|---------------|--------|
| Cloudflare | Hosting, DNS, Workers, CDN | INFINI Marketing (one account) | ✅ Live |
| GitHub | Source control, CI/CD | INFINICEO org (private) | ✅ Live |
| Supabase | Database, auth, edge functions | Per project (hybrid) | ✅ Live (INFINI X) |
| Railway | Node app hosting (Payload CMS) | INFINI account | ✅ Live (infinimarketing.com) |
| AI Proxy | Anthropic routing, model selection | CF Worker | ✅ Live |
| Anthropic | Claude API | INFINI account | ✅ Live |

---

## Cloudflare

**One account. All clients. Per-client zones and Pages projects.**

### Zones (domains managed)
| Domain | Type | Points to |
|--------|------|-----------|
| infinimarketing.com | Zone | Railway (proxied) |
| ai.infinimarketing.com | CF Pages | INFINI X (INFINI-X repo, main branch) |
| ai-proxy.infinimarketing.com | CF Worker | infini-ai-proxy Worker |
| next.infinimarketing.com | CNAME | Railway (staging, DNS propagating) |

### Pages Projects
| Project | Repo | Prod Branch | Preview Branch |
|---------|------|-------------|----------------|
| INFINI X | INFINICEO/INFINI-X | main | dev |
| infinimarketing.com | INFINICEO/infiniweb | main | dev |

### Workers
| Worker | Repo | Purpose |
|--------|------|---------|
| infini-ai-proxy | INFINICEO/infini-ai-proxy | Anthropic API routing, model selection, usage tracking |

### Secrets
Stored in CF Workers secrets (not in code, not in GitHub):
- AI proxy: Anthropic API key, model config
- Set via: `wrangler secret put KEY_NAME`

### Pattern for new client projects
- New Pages project per client under the same CF account
- New DNS zone if client brings their own domain
- Point client domain → CF Pages project via CNAME + proxied

---

## GitHub

**Org: INFINICEO (private). All repos here.**

### Repos
| Repo | Purpose | Stack |
|------|---------|-------|
| INFINI-X | 9-app internal OS | React 18 + TS + Tailwind + Supabase |
| infini-ai-proxy | AI proxy Worker | Cloudflare Workers + TypeScript |
| infiniweb | infinimarketing.com | Next.js 15 + Payload 3 |

### Branch Pattern (all repos)
```
dev   → CF Pages preview URL (staging)
main  → CF Pages / Railway production (live)
```
- All work lands on `dev` first
- Merge `dev` → `main` to go live
- Never push directly to `main`

### CI/CD
- Base workflow: `deploy.yml` (GitHub Actions) — built, not yet in all client repos
- Triggers: push to `dev` → preview build, push to `main` → production build
- Org-level secrets: **not yet set** (TODO before first client repo)

### Org-level secrets needed (set once, used by all repos)
```
CF_API_TOKEN       — Cloudflare API token (Pages:Edit permission)
CF_ACCOUNT_ID      — Cloudflare account ID
```

---

## Supabase

**Hybrid model — tier determines whether client gets shared or dedicated project.**

### Tier Pattern
| Tier | Supabase |
|------|----------|
| Foundation | None (static sites) |
| Growth | Shared INFINI project (future) |
| Business Platform | Dedicated project per client |

### Live Projects
| Project | Ref | Used for |
|---------|-----|---------|
| INFINI X | yqpzjsheyjbdpbdukieo | Internal OS — 9 apps |

### Standard Setup (Business Platform)
- Auth: email/password + Google OAuth
- RLS: enabled on all tables from day one
- Edge functions: deployed via Supabase MCP or deploy workflow
- Branch: `dev` edge functions → staging, `main` → production

### Pending
- Supabase tax ID missing (account-level admin task)

---

## Railway

**Used for Node apps that need a persistent server (Payload CMS, background jobs).**
*CF Pages is serverless — use Railway when you need a real server.*

### Live Projects
| Project | Repo | Branch | Purpose |
|---------|------|--------|---------|
| infinimarketing.com | INFINICEO/infiniweb | main | Next.js 15 + Payload 3 + Postgres |

### Configuration
- Auto-deploy: push to `main` → Railway auto-deploys
- Database: Railway Postgres (Payload CMS data)
- Staging subdomain: next.infinimarketing.com → Railway URL (via CF DNS, propagating)

### Pending
- R2 backups: not yet wired (bucket creation + API token outstanding)
- Payload first user: not yet created

---

## AI Proxy

**Routes all AI requests through one controlled endpoint. Never call Anthropic directly from client-side code.**

- Live: `https://ai-proxy.infinimarketing.com`
- Repo: `INFINICEO/infini-ai-proxy`
- CI/CD: push to `main` → auto-deploys via Cloudflare Worker CI
- Models: Haiku 4.5 (fast/cheap), Sonnet 4.6 (default), Opus (heavy reasoning)
- Usage tracked via D1 + KV

### How to call it
```typescript
const response = await fetch('https://ai-proxy.infinimarketing.com/v1/messages', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-Client-ID': 'your-client-id'  // identifies which project
  },
  body: JSON.stringify({
    model: 'fast' | 'smart' | 'claude-sonnet-4-6',
    messages: [...]
  })
})
```

---

## infinimarketing.com

**The agency's own site. Separate from INFINI X.**

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 15 (App Router) |
| CMS | Payload 3 |
| Database | Railway Postgres |
| Hosting | Railway (server) + CF (proxy/DNS) |
| Repo | INFINICEO/infiniweb |

### Phase Status
- **Phase 1** ✅ — Scaffold live at next.infinimarketing.com
- **Remaining before Phase 2:**
  - [ ] Wire R2 backups (create bucket → API token → backup cron)
  - [ ] Create Payload first admin user
  - [ ] Confirm next.infinimarketing.com DNS resolves

---

## Secrets Management

**No 1Password currently. Two locations:**

| Location | What lives there | How to set |
|----------|-----------------|------------|
| CF Workers secrets | Worker env vars (API keys, tokens) | `wrangler secret put KEY_NAME` |
| GitHub Actions secrets | CI/CD vars (CF API token, account ID) | Repo or org → Settings → Secrets |

**Rule:** No secrets in code. No secrets in `.env` committed to repo. `.env.example` with placeholder values only.

---

## What's Not Built Yet

| Item | Needed for | Priority |
|------|-----------|----------|
| GitHub org-level secrets | All CI/CD workflows | Before first client repo |
| R2 backups wired | infinimarketing.com DR | Before Phase 2 |
| Payload first user | infinimarketing.com CMS | Before content work |
| Growth tier template repo | Growth client projects | Before first Growth client |
| Foundation tier SOP | Joomla/WP projects | Low — separate workflow |
| Seekwize repo + setup | First Business Platform client | Next project |
