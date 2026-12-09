# Portfolio SEO strategy — 2026-12-08

**Evidence base (Measured in-repo):** Booking Broom `docs/seo-audits/2026-11-15/digests/*`, `2026-09-13/portfolio-backlog.md`, `2026-11-15/portfolio-backlog-status.md`, plus live HTTP/HTTPS/DNS probes on 2026-12-08.  
**Not available on disk:** Live Google Search Console / Bing 28-day clicks·impressions·query rows (Convex `siteSearchMetrics` / OmniSearch D1). Re-sync Booking Broom `/seo` (Google + Bing, 28 days) after deploys to attach traffic deltas to this backlog.

**Scope:** All seeded cleaning brands (14 properties). Empty redeploy commits pushed 2026-12-08 to trigger Workers/Vercel builds for prior HTTPS/`llms.txt` code.

---

## 1. Portfolio scoreboard (technical audit + live ops)

| Domain | Nov-15 jev | Live 2026-12-08 | Priority |
|--------|------------|-----------------|----------|
| cleaningwinterhaven.com | 93 A | HTTPS 308→https OK; CF Managed robots still Disallow AI bots | Schema/trust; CF robots ops |
| celebrationcleaning.com | 92 A | **DNS empty / NXDOMAIN** | Ops: restore DNS |
| apopkacleaning.com | 90 A | HTTPS 301 OK | Quote noindex + trust |
| windermerecleaning.com | 86 B | HTTPS 301 OK | Schema + book noindex |
| Most Workers brands (Boca, Kissimmee, Davenport, Haines, Sanford NC, …) | 60 C (HTTPS cap in Nov audit) | HTTPS 301 OK after code+redeploy | Schema, CTR titles, CF robots |
| cleaningweekly.com | 60 C | **HTTP still 200 (no redirect)** | Worker HTTPS fix (implemented) |
| sanfordcleaning.com / deltonacleaning.com | 60 C | **DNS empty / NXDOMAIN** | Ops: Dynadot/CF DNS |
| cleaninglakeland.com | 60 C | **HTTP/HTTPS 410 Gone** | Ops: DNS/CF cutover |

Interpret the Nov “60 C” scores as **pre-deploy HTTPS caps**, not current content quality. Content/trust levers remain the growth path once crawl/HTTPS/DNS are green.

---

## 2. Opportunity framework (mapped without live GSC queries)

Until 28-day GSC query export is available, treat each lever as follows:

| Bucket | Portfolio signal | Action |
|--------|------------------|--------|
| Index / crawl | DNS NXDOMAIN, 410, CF Managed robots without Sitemap, quote `?service=` duplicate titles | Restore DNS; disable/fix Managed robots; noindex query variants |
| CTR / rich results | Missing `LocalBusiness` type; service `provider` without PostalAddress | Add `@type` + address (city/region only — service-area policy) |
| Striking distance / trust | Thin hubs, weak E-E-A-T language | Deepen blog/guides hubs; local quotable facts |
| Demand pages | City×service / guides matrix already large | Expand only after GSC shows impressions without a dedicated URL |

**Top portfolio themes (from digests):**

1. **Ops blockers dominate view potential** — Sanford FL, Deltona, Celebration DNS; Lakeland 410; Weekly missing HTTP→HTTPS.
2. **Schema gaps suppress local rich results** — Celebration, Boca, Sanford FL, Weekly, Winter Haven, Windermere, Deltona flagged without `LocalBusiness` (or provider address).
3. **Duplicate title / thin calculator URLs** — Apopka/Kissimmee/Windermere `?service=` variants.
4. **CF AI Managed robots** — origin `robots.ts` Allows AI bots; Managed layer Disallows (Winter Haven observed live) and can drop `Sitemap:`.
5. **Trust/content** — guides/blog hubs and service pages still score low on expertise/specificity.

---

## 3. Per-site Keep / Change / Add / Update

### Sanford Cleaning (FL) — `sanfordcleaning.com`
- **Keep:** Entity graph, guides corpus, booking flows.
- **Change:** Restore DNS (operator). Add `LocalBusiness` to ProfessionalService `@type` (done). Provider PostalAddress on Service schema (done). Internal links `/free-custom-quote` → `/custom-quote` (done).
- **Add:** After DNS: GSC property verify + sitemap submit in BB `/seo`.
- **Update:** Redeploy Worker (empty commit pushed).

### Deltona Cleaning
- **Keep:** Site graph architecture.
- **Change:** DNS restore (operator). Add `LocalBusiness` to primary `@type` (done).
- **Add:** Post-DNS sitemap submit.
- **Update:** Redeploy.

### Haines City Cleaning
- **Keep:** LocalBusiness already present; deepened blog pattern.
- **Change:** Confirm HTTPS live (301 OK). CF Managed robots Allow (operator).
- **Add:** GSC sync after CF robots fix.
- **Update:** Redeploy.

### Celebration Cleaning
- **Keep:** Strong on-page/AEO baseline when online.
- **Change:** DNS restore (operator). `ProfessionalService` + `LocalBusiness` (done).
- **Add:** Post-DNS Bing/GSC match.
- **Update:** Redeploy (Vercel/Worker).

### Cleaning Winter Haven
- **Keep:** Highest jev score; HTTPS OK.
- **Change:** Add `LocalBusiness` (done). **Operator:** CF AI Crawl Control → use origin robots / Allow retrieval bots so `Sitemap:` and GPTBot Allow surface.
- **Add:** Optional `/guides` index listing the existing guide.
- **Update:** Redeploy.

### Cleaning Weekly
- **Keep:** Recurring positioning, schema catalog.
- **Change:** HTTPS via custom `worker.ts` (done — deploy required). `LocalBusiness` + address on ProfessionalService (done). `robots.txt` notes `llms.txt` (done).
- **Add:** `/guides` index when demand justifies.
- **Update:** Deploy Worker with new `main`.

### Cleaning Davenport
- **Keep:** LocalBusiness on layout.
- **Change:** Provider address on service JSON-LD (done). HTTPS verified 301.
- **Add:** Deepen `/blog` hub further if GSC shows hub impressions with low CTR.
- **Update:** Redeploy; CF robots ops.

### Apopka Cleaning
- **Keep:** Strong homepage title/H1 pattern.
- **Change:** `?service=` quote → `noindex,follow` (done). Provider address on services (done).
- **Add:** More quotable local facts on `/guides` hub.
- **Update:** Redeploy.

### Cleaning Kissimmee
- **Keep:** LocalBusiness homepage.
- **Change:** Quote/book `?service=` noindex (done). Provider address (done).
- **Add:** Trust copy on thin service pages as GSC highlights them.
- **Update:** Redeploy.

### Windermere Cleaning
- **Keep:** Luxury positioning; H1 fix already shipped.
- **Change:** Include `LocalBusiness` in business `@type` (done). Book `?service=` noindex (done).
- **Add:** More guide depth if impressions appear on non-brand queries.
- **Update:** Redeploy.

### Cleaning Boca Raton
- **Keep:** Entity graph + Palm Beach geo cleanup.
- **Change:** `LocalBusiness` on ProfessionalService (done). Provider address (done). `/custom-quote` link sweep (done). HTTPS 301 OK.
- **Add:** Guides hub specificity pass.
- **Update:** Redeploy; CF robots ops.

### Cleaning Sanford (NC)
- **Keep:** LocalBusiness pattern; NC-specific reviews.
- **Change:** HTTPS 301 OK. CF robots ops.
- **Add:** Cross-link cost posts ↔ services (backlog item 22) when editing content next.
- **Update:** Redeploy.

### Cleaning Lakeland
- **Keep:** Brand tokens, matrix architecture in code.
- **Change:** Blog hub deepened with local facts + internal links (done). Live site **410** until DNS/CF account cutover (operator — see `lakeland-go-live.md`).
- **Add:** After go-live: GSC property + sitemap submit; BB Deploys account ID.
- **Update:** Deploy only after DNS points at Worker.

---

## 4. Ops checklist (operator)

| Step | Owner | Status |
|------|-------|--------|
| Restore DNS for sanfordcleaning.com, deltonacleaning.com, celebrationcleaning.com | Dynadot/CF | **Blocked** — NXDOMAIN |
| Lakeland DNS + CF account + KV outbox | Ops | **Blocked** — 410 Gone |
| CF AI Crawl Control: origin robots / Allow retrieval bots (all Workers zones) | CF dashboard | Open — Winter Haven still Managed Disallow |
| Always Use HTTPS on zones | CF | Mostly OK except Weekly until Worker deploy |
| Booking Broom `/seo` → Sync now (Google 28d + Bing) + Submit sitemaps | Manager | After DNS/deploys |
| Deploy Cleaning-Weekly with new `worker.ts` main | CI/`pnpm deploy` | Code ready |

---

## 5. Implementation waves (this session)

### Wave 0 — Ops / indexing
- Documented DNS/410/CF robots blockers above.
- Empty redeploy commits pushed to all 13 cleaning repos (2026-12-08).
- Weekly HTTPS Worker entry added (needs deploy).

### Wave 1 — Quick wins (code shipped locally)
- `LocalBusiness` on homepage/service graphs: Celebration, Boca, Sanford FL, Weekly, Winter Haven, Windermere, Deltona.
- Service `provider` PostalAddress: Boca, Sanford FL, Apopka, Kissimmee, Davenport; Weekly ProfessionalService address.
- `noindex,follow` on `?service=` quote/book: Apopka, Kissimmee, Windermere.
- Boca/Sanford `/free-custom-quote` → `/custom-quote` internal links.
- Weekly `robots.txt` → `llms.txt` pointer.

### Wave 2 — Content
- Lakeland `/blog` hub expanded with Polk County specificity + service links.
- Further guide/blog deepening deferred to sites with confirmed GSC impression demand after sync.

### Wave 3 — Measurement closeout
- Re-check HTTPS after Weekly deploy.
- After operator DNS/CF: BB Sync + sitemap submit; attach real 28d query opportunities to a follow-up `gsc-queries.json` export.
- Status board below.

---

## 6. Status board

| Item | State |
|------|-------|
| Empty redeploy commits (13 sites) | **Done** (pushed) |
| LocalBusiness / provider address schema | **Done** (code) |
| Quote/book `?service=` noindex | **Done** (code; Weekly SSR book too) |
| Weekly HTTPS Worker wrapper | **Done** (code; deploy pending) |
| Winter Haven Worker HTTPS | **Done** (code; deploy pending) |
| Boca/Sanford custom-quote link sweep | **Done** (code) |
| Lakeland blog hub deepen | **Done** (code) |
| robots.txt → llms.txt pointer (all Next sites) | **Done** (code) |
| Keyword-rich homepage H1s (weak brand-only) | **Done** (code) |
| CF Managed AI robots | **Operator-blocked** (Winter Haven still Managed Disallow live) |
| DNS: Sanford FL, Celebration | **Recovered** live 2026-12-08 |
| Deltona | Intermittent timeouts live |
| Lakeland live cutover | **Operator-blocked** (parking “getting ready” page) |
| Live GSC 28d query strategy layer | **Blocked** on BB `/seo` sync export |

### Round checks 2026-12-08 (post empty-redeploy)

- HTTPS redirects OK on most Workers brands; **Weekly still HTTP 200** until Worker deploy.
- Origin robots/sitemaps/llms mostly 200 where DNS works; Winter Haven still serves **Cloudflare Managed** robots with GPTBot Disallow.
- Live HTML still missing new `LocalBusiness` / H1 copy until this commit deploys.

---

## 7. Next 14 days (after ops green)

1. Deploy Weekly Worker; verify `curl -I http://cleaningweekly.com` → 301 https.
2. Fix DNS + CF robots; resubmit sitemaps in Booking Broom.
3. Export 28d Google (and Bing) top queries from `/seo` into `docs/seo-audits/2026-12-08/gsc-28d.json`.
4. Re-rank Wave 2 content by **impressions × (expected CTR − actual CTR)** and position 4–20 striking distance.
5. Only then add new city×service or guide URLs where demand exists without a landing page.
