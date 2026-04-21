# INFINI — New Project SOP
*How to spin up a new client project on the kitchen floor.*
*Seekwize is the first run through this SOP. Flag anything that breaks.*
*Last updated: April 2026*

---

## Before You Start

### One-time prerequisites (do these once, not per project)
These must be done before any client project can be spun up. If they're already done, skip.

- [ ] GitHub org-level secrets set: `CF_API_TOKEN` and `CF_ACCOUNT_ID` (INFINICEO org → Settings → Secrets)
- [ ] Cloudflare API token created with Pages:Edit + Workers:Edit permissions
- [ ] R2 backups wired on infinimarketing.com (confirms backup pattern works before client projects)

### Confirm the tier
The tier determines which steps apply.

| Tier | Stack | This SOP? |
|------|-------|-----------|
| Foundation | Joomla / WP on Scala/SiteGround | ❌ Separate SOP |
| Growth | Astro + CF Pages | ✅ Steps 1–5 only |
| Business Platform | Next.js/React + Supabase + CF Pages | ✅ All steps |

---

## Step 1 — GitHub Repo

1. Go to github.com/INFINICEO → New repository
2. Name: `infini-[clientslug]` (e.g. `infini-seekwize`)
3. Private, no template
4. Create repo
5. Clone locally, create two branches:
   ```bash
   git checkout -b dev
   git push origin dev
   git checkout -b main
   git push origin main
   ```
6. Set `main` as default branch (repo → Settings → Branches → Default)
7. Add branch protection on `main`: require PR, no direct push
8. Copy base CI/CD workflow into repo:
   ```
   .github/
     workflows/
       deploy.yml   ← copy from infini-ai-proxy or base template
   ```
9. Add repo-level secrets (Settings → Secrets → Actions):
   ```
   CF_API_TOKEN
   CF_ACCOUNT_ID
   CF_PAGES_PROJECT_NAME   ← the CF Pages project name (set in Step 2)
   ```

---

## Step 2 — Cloudflare Pages

1. CF Dashboard → Workers & Pages → Create → Pages
2. Connect to GitHub → INFINICEO org → select `infini-[clientslug]`
3. Configure:
   - Production branch: `main`
   - Preview branch: `dev`
   - Build command: depends on framework (e.g. `npm run build`)
   - Build output: `dist` (Astro) or `.next` (Next.js)
4. Note the Pages URL: `[project-name].pages.dev`
5. Go back to GitHub repo → add `CF_PAGES_PROJECT_NAME` secret = the exact project name from CF

---

## Step 3 — DNS

If client has their own domain:

1. CF Dashboard → Add a Site → enter client domain → Free plan
2. Client updates nameservers at their registrar to Cloudflare's (CF will show the values)
3. Once active, add DNS record:
   ```
   Type: CNAME
   Name: @ (or www)
   Target: [project-name].pages.dev
   Proxy: ON (orange cloud)
   ```

If using a subdomain of infinimarketing.com (staging/internal):
1. CF Dashboard → infinimarketing.com zone → DNS
2. Add CNAME: `[clientslug]` → `[project-name].pages.dev` → Proxied

---

## Step 4 — Environment Variables

In CF Pages → project → Settings → Environment Variables.

Set for both **Production** and **Preview** environments:

```
# All tiers
VITE_AI_PROXY_URL = https://ai-proxy.infinimarketing.com
VITE_CLIENT_ID    = [clientslug]   ← identifies this project to the AI proxy

# Business Platform only
VITE_SUPABASE_URL      = https://[ref].supabase.co
VITE_SUPABASE_ANON_KEY = [anon key]
```

**Never put secret keys (service role, private API keys) in CF Pages env vars.** Those go in Workers secrets or stay server-side.

---

## Step 5 — First Deploy Verification

1. Push a commit to `dev` branch
2. Check CF Pages → project → confirm preview build triggers and succeeds
3. Visit the preview URL — confirm it loads
4. Merge `dev` → `main` (via PR)
5. Confirm production build triggers and succeeds
6. If custom domain: visit the domain — confirm it resolves
7. Check CF Pages → Functions for any Worker errors

**Growth tier stops here.** Steps 6–7 are Business Platform only.

---

## Step 6 — Supabase (Business Platform only)

1. supabase.com → New project
2. Name: `infini-[clientslug]`
3. Region: `us-east-1` (or closest to client)
4. Note: Project ref, URL, anon key, service role key
5. Go back to CF Pages env vars → add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`
6. In Supabase → Authentication → Providers → enable Google OAuth
   - Add Google client ID + secret (from Google Cloud Console)
   - Redirect URL: `https://[your-domain]/auth/callback`
7. Run base migrations (copy from INFINI-X migration pattern):
   - `profiles` table
   - `user_roles` table
   - RLS policies on all tables
8. Create first admin user:
   - Supabase → Authentication → Users → Invite
   - Or: run seed SQL for dev

---

## Step 7 — AI Proxy Registration (Business Platform only)

Register the new client with the AI proxy so usage is tracked separately:

1. Open `INFINICEO/infini-ai-proxy` → `src/clients.ts` (or equivalent config)
2. Add entry:
   ```typescript
   '[clientslug]': {
     name: 'Client Name',
     tier: 'business_platform',
     allowedModels: ['fast', 'smart'],
     monthlyBudget: 100  // USD, hard cap
   }
   ```
3. Push to `main` → proxy auto-deploys

---

## Step 8 — Handoff Checklist

Before telling anyone the project is live:

- [ ] `dev` branch builds clean
- [ ] `main` branch builds clean
- [ ] Custom domain resolves (if applicable)
- [ ] Auth flow works end-to-end (if applicable)
- [ ] AI proxy responds from this project's client ID
- [ ] Supabase RLS tested: anon key returns 401 on protected tables
- [ ] R2 backups configured (Business Platform)
- [ ] Repo README updated with project-specific setup notes
- [ ] CF Pages project name added to INFINI Kitchen Reference

---

## Seekwize — First Run Notes

Seekwize is the first Business Platform client project. It will stress-test this entire SOP.

**Known at start:**
- Client: Ernest Davis, Houston
- Product: B2B referral / matchmaking platform
- Tech: React + Supabase + CF Pages + AI proxy
- Auth: Google SSO (Apple/Microsoft in future)
- Beta scope: Buy module only, concierge MVP, 45-day target
- Pricing tiers: $99.99/mo · $199/mo · $1,099/mo
- Deal: Revenue share + INFINI retainer + case study rights

**Not yet done:**
- Technical spec (build before writing code)
- Clickable demo/prototype (show Ernest before building)
- Ernest sign-off on spec + deal terms

**Repo name when ready:** `infini-seekwize`

---

## When Something Breaks

This SOP is a living document. First time through will reveal gaps.

When a step fails:
1. Note exactly what broke and at which step
2. Fix it
3. Update this SOP before continuing

The goal: by the time Seekwize ships, every step is verified and the next project is 2x faster.
