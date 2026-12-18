# Kirby Zero to 100 SEO: Launch Playbook

This skill is a standalone engine for launching a brand-new site from zero authority to an established entity, based on Charles Floate's Ep 1136 "Zero to 100" methodology. It scaffolds a non-indexed staging workspace and generates a velocity-matched off-site playbook.

## Limitations (When NOT to use)
*   **Do not use** for established sites. For ongoing link acquisition, use [kirby-off-page-seo](../../kirby-off-page-seo/SKILL.md).
*   **Do not use** for deployment staging or EMDs. Use [kirby-seo-deployment](../../kirby-seo-deployment/SKILL.md).
*   **Do not use** if the site is already indexed. This methodology relies on a specific "Day 1" forced-index spike.

## Module Index

- **Module 1: AIO Parasite Incubation & The 5-Year Longevity Playbook (Charles Floate E1193)** -> Read `./module_1_aio_incubation_longevity.md` (§1.1 incubation gap, §1.2 AIO incubation strategy, §1.3 longevity maintenance loops, §1.4 handover to owned domain, §1.5 guardrails, §1.6 Day-1 Source Context & strict platform-exploit prohibitions; paired with [`kirby-source-context-topical-architect`](../../kirby-source-context-topical-architect/SKILL.md) for Wanted/Unwanted Entity Boundaries & [`kirby-linkable-microsite-factory`](../../kirby-linkable-microsite-factory/SKILL.md) for standalone utility link magnets)
- **Module 2: Launch Milestone Calibration to Google's Empirical Timing Benchmarks (Illyes Oct 2026)** -> Read `./module_2_launch_milestone_calibration.md` (§2.2 calibrated milestone table, §2.3 Stage 3 timing recalibration, §2.4 Stage 4 authority-bypass threshold, §2.6 3-month subfolder maturation & editorial-capacity pacing)

## Stage 1: Interactive Intake

Prompt the user for the following 4 pieces of information (if not running in `-y` or non-interactive mode. If non-interactive, use best-guess defaults from context):
1. **Brand Name & Core Offering** (Used to slugify the path: apply NFKC normalization, then strictly match regex `^[a-z0-9]([a-z0-9-]{0,63})$`. Reject empty or traversal paths like `../`). **Bare `[Brand Name]` Page-1 SERP Homonym Collision Audit (Kasra Dash V1):** Before locking a fresh brand name or registering its domain, run an incognito bare `[Brand Name]` Google search and inspect all 10 Page-1 organic slots plus any Knowledge Panel. Distinguish entity disambiguation / homonym collisions (unrelated software, dictionary terms, or legacy businesses occupying Page-1 slots) from zero branded query demand. If entrenched homonyms dominate Page 1, flag the entity-disambiguation cost and recommend adding a category modifier or selecting a distinct brand string before proceeding.
2. **Target Audience & Core Competitors**
3. **Launch Scale Target** (e.g., 10-page MVP vs. 1,000-page programmatic build)
4. **Target Location or Target Domain**

**Idempotency & Rerun Policy:** If the target workspace directory (always use absolute paths to avoid bare `./` traversal risks) already exists, pause and ask the user whether to `resume` (skip existing files), `clobber` (overwrite), or `abort`. Even in non-interactive mode, `clobber` requires explicit user confirmation to prevent data loss. Default to `resume` if no input is provided.

> **Freeze Check:** Always check **`status.search.google.com`** live — if a Google core or spam update is actively rolling out (or within **7 full days** after rollout completion), defer the Day 1 forced-index spike until after the settle window or as an explicit user-accepted exception; staging/scaffolding remains allowed (`../../kirby-seo-telemetry/SKILL.md` Module 16 / `../../kirby-seo-deployment/SKILL.md` Module 7 §7.6).

## Canonical `agent-kb` Ground Truth
Pull live rules via `agent-kb` MCP before diverging from defaults:
- `kb_get("seo.core_updates.dec2026_entity_and_topical_map")` — Pruned Topical Map (3 top-1% metro/same-climate XML sitemaps, 5-part context brief, 4 auto-gates, Institutional Lockout) and Dec 2026 `sole_trader_to_ltd_gap`/`warranty_gt_company_age` claim fixes.
- `kb_get("seo.local.location_pages_and_shingling")` — 8-word shingle floor (`>=60%` unique & `<25%` shingle), 5-min collapse check, and 60d post-index triage.
- `kb_get("seo.ops.tiered_links_pr_and_entity_defense")` — CPC-first 80/20 Tiered Link Pyramid (`T3 -> T2 ONLY`, aim external links at T2), Phone Lock, and GBP account isolation.
- `kb_get("seo.technical.indexation_and_architecture")` — Indexation ratio (`>=90%`/`<=60%`), TTFB `<600ms`, `>=50%` dead-weight throttle, and subfolder isolation.

### 1.1 Primary Association Lock-In (Pre-Launch Gate — decide BEFORE Day 1)

*Source: Charles Floate (LLM Mastery). Net-new doctrine for this skill — no canonical twin.*

* **The Rule:** Anchor the brand to **one primary entity association** during launch (e.g., PressWiz = "link building marketplace", not broad "SEO services") before expanding to secondary services. Core topical pages publish on-site with the Day 1 flip (within the Stage 2 Top 5 cap), but external citations and guest posts focus **exclusively** on reinforcing the single primary association.
* **The 10x Reversal Cost:** Misclassification (e.g., an email management tool absorbed as an "email newsletter" tool) takes a reported ~10x the effort to correct due to model caching and reinforcement weights (directional, single-source).
* **Research Gate (mandatory):** Before scaffolding Stage 2, decide the primary association from competitor-category gaps and the intended revenue core — this is the single highest-leverage launch decision, and the doctrine cuts both ways: locking the *wrong* association is itself the 10x mistake. In non-interactive mode, derive the association from intake context and record it as `ASSUMED` for later human confirmation.
* **Output:** Record the chosen primary association + 2 rejected alternates in `/semantics/semantic_triples.md` so later stages cannot silently drift.

## Stage 2: On-Site Groundwork (Workspace Scaffolding)

Create the `[brand-slug]-launchpad/` directory (using absolute paths). **Before creating any files, explicitly echo the resolved absolute path to the user.** Populate it:

*   **`/architecture/`**
    *   `site_structure.md`: Define the URL taxonomy and navigation tree, including a Day-1 `robots.txt` blueprint that keeps **`OAI-SearchBot`** and **`PerplexityBot`** explicitly `Allow: /` from Day 1 alongside `Googlebot` so LLM search engines can crawl and cite the site immediately post-flip.
    *   `topical_map.md`: Build a **Pruned Topical Map** (`kb_get("seo.core_updates.dec2026_entity_and_topical_map")`) rather than generic keyword brainstorming:
        1. **Top-1% Cross-Market Sitemaps:** Never copy weak local neighbors — pull XML sitemaps from **3 dominant top-1% metro or same-climate operators** (e.g., expanding a 7-page stub to a 51-page blueprint across 7 pillars).
        2. **5-Part Context Brief:** Feed Claude + RankOS MCP or Firecrawl a structured brief covering: (a) what we do, (b) where we serve, (c) who we serve, (d) **hard exclusions** (services explicitly NOT offered), and (e) **known-for differentiators** (each earning a dedicated page).
        3. **4 Automated Quality Gates:** (1) run `/test-404-check` soft-404 probe (must return HTTP `404`), (2) strip thin testimonial URLs from sitemaps, (3) prune out-of-scope rival pages, and (4) run HITL edge-case Y/N review plus live orphan-page and broken navbar logo-link audit.
        4. **Institutional Lockout Filter:** Before drafting any informational page, check Page 1 — if Page 1 is held by **DR80+ national bodies, `.gov`, NHS, or Reddit**, discard the informational post and pivot to a `[town] + [service] + [differentiator]` commercial booking page.

*   **`/semantics/`**
    *   `schema.json`: Write valid JSON-LD markup representing the entity. Use `LocalBusiness` if a location is provided, otherwise `Organization`, inside one unified `@graph`; schema is an identifier and consistency aid, not a ranking lever (directional, single-source). Never add `Offer` or `AggregateOffer` nodes on service, lead-gen or local pages (conservative default, directional and unverified; genuine ecommerce product offers follow `../../kirby-aiseo-skill/SKILL.md` §2.49). **Must substitute all placeholders (no `example.com`).** **Strict Schema Guardrail:** Never attach `AggregateRating` or `Review` JSON-LD to the business's own reviews or to third-party or aggregated review counts on self-corroboration or `Organization`/`LocalBusiness` nodes (violates Google's self-serving review snippet guidelines). **Phone Lock & Registry Claim Parity:** Place the **real local phone number** (never a call-tracking line replacing NAP) immediately beside the brand and founder name in visible copy + `schema.json`, complete `sameAs` across Yelp, Apple Business Connect, GBP, and Facebook pointing back to the core domain, and mirror Companies House / official-registry `foundingDate`, `founder`, and `sameAs` to prevent Dec 2026 claim exclusions (`sole_trader_to_ltd_gap` — explicitly state *"Trading since Y; Ltd since Y"* + document founder career on `/about`; `warranty_gt_company_age` — cap guarantee to verifiable track record OR back with a named insurance-backed guarantee provider linked on the service page).
    *   `semantic_triples.md`: Define the subject-predicate-object entity relationships.

*   **`/content/`**
    *   *Warning:* Do not blindly generate 1,000 files. Cap generation at the **Top 5 core pages**. Name the primary entity and intent in the first 50-70 words and use semantic HTML5 (directional, house guardrail). Output the remainder of the topical map as `content_manifest.csv` and prompt the user for confirmation before bulk creation.
    *   **3-Page Operational Trust Split & Top-5 Launch Cap Reconciliation (`kb_get("seo.ai_search.about_and_faq_architecture")`):** Within the Top-5 core page cap, anchor root `/about/` (`<title>` + `<h1>` = **`About [Exact Brand Name]`**, never nested `/company/about/`, with the **6 Verifiable Proof Blocks** in plain HTML — founding year, team/tenure, plain-text insurance cap & statutory IDs, job-level proof, outbound-linked awards/registries to prevent `[Brand] + awards` fan-out backfire, and a **2-sentence founder origin story**) and fold `/trust` + `/facts` + starter conversation-mined FAQs into `/about/#trust` and `/about/#facts` so file count stays `<= 5`. Once graduating past the Top-5 cap (with explicit user approval per the §2.2 Hard Approval Gate), split cleanly into the **3-Page Operational Trust Split** — root `/about` (external trust), `/faq` (conversation-mined audience qualification & objections in plain-HTML single-sentence brand-named BLUF; note Google retired `FAQPage` rich results **May 7, 2026**), and `/facts` / `/brand-facts` SSOT (zero contradictory figures across the three, `OAI-SearchBot` and `PerplexityBot` unblocked from Day 1, **NO `AggregateRating` JSON-LD**):
        1. **On-Domain Self-Corroboration Hub (`/about/#trust`, or `/trust` with approval — Kasra Dash V4 #1 Tier):** Answers *"Can you trust [Brand]?"* with dated operational numbers, explicit QC/vetting steps, clear guarantees with honest exclusions/limits (reconciling `sole_trader_to_ltd_gap` and `warranty_gt_company_age` against official registries), verified third-party review consensus in plain text with outbound verification links (**NO `AggregateRating` JSON-LD**), and skeptical trust FAQs.
        2. **SSOT `"My Business Facts"` Section/Page (`/about/#facts`, or `/facts` with approval — Kasra Dash V5):** Machine-readable single source of truth and internal LLM prompt anchor listing canonical company facts, **Phone Lock** real local phone, pricing tiers, SLAs, Companies House founding date/founder career timeline, plain-text accreditations, and exact model/feature specs (`OAI-SearchBot` and `PerplexityBot` unblocked from Day 1; mirror headline **numerical tie-breakers** across **5+ independent third-party domains**).
    *   **V5 6 LLM Extraction Rules & Pre-Flip Quality Screens:** For all core `.md` stubs, enforce the **6 LLM Extraction Rules** (1. mirror exact query fan-out phrasing in `H2`/`H3` headings; 2. use verbatim product/model/competitor names; 3. zero invented claims or unverified superlatives; 4. include explicit competitor concessions where rivals win; 5. match or beat the factual depth of currently cited sources; 6. write in direct, plain English without filler) and screen every stub against:
        *   **Rank-and-Rent Tells (V2):** Reject stock-photo-only stubs or anonymous lead-gen framing; pair launch assets with real founder/team attribution, authentic product/job-site visuals, and branded-search induction.
        *   **Logo-Swap Lookalike Test:** Verify layout, heading structure, and copy skeletons pass [`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) Module 7 §7.3.
        *   **Above-the-Fold Viewport-Match Test:** Ensure the primary conversion mechanism (booking widget, interactive calculator, `tel:` action, transparent pricing anchor, and plain-text trust proof) is immediately visible in the initial viewport per [`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §1.9.

### 2.1 Comparison-Page Launch Staging (Self-Contained Twin of `kirby-aiseo-skill` Module 2 §2.40)

> **Self-contained duplicate (twin).** The doctrine block below replicates `kirby-aiseo-skill` Module 2 §2.40 verbatim per the duplication policy; update both twins in the same change. The application layer after it is launch-specific and not part of the canonical block.

**Doctrine block (verbatim from canonical):**

* **Listicle Demotion:** Standard "top 10" listicles saw significant demotions in recent core updates due to programmatic AI-spam saturation. Deprecate thin listicle generation as a default format.
* **Comparison Pages ("X vs. Y") are the premier format for shifting LLM consensus** — a single syndicated comparison article can shift a Google AI Overview for its head term. Integrates with §2.6 (mandatory competitor context) and §2.10 (high-intent comparison hubs).
* **The 99%/1% Consensus Rule:** Mirror 99% of established SERP consensus in the comparison to satisfy algorithmic consensus filters, then position the brand as the superior solution within the remaining 1%. Weak 1% differentiation degrades into me-too content — the differentiator must be a checkable fact (price, SLA, accreditation), not adjectives.
* **Caution (defamation exposure):** Comparison claims must be verifiable and current. Attribute disputed claims to their source; avoid asserted superiority on subjective dimensions.

**Application layer — launch staging:**

* *Reference note:* `§2.6` / `§2.10` inside the doctrine block above refer to `kirby-aiseo-skill` Module 2 sections (comparison architecture and high-intent hubs), not to this file's stage numbering.
* **On-site (within the Stage 2 Top 5 cap):** stage **one** flagship comparison page — not one per money page — in honest "X vs. Y" hub format where the brand appears as *one option among competitors* with checkable facts (price, SLA, accreditation). Never self-award: 85% of AI brand citations for commercial and transactional queries reportedly originate from third-party domains (reported, single-source, unverified), and first-party "we win" comparisons are discounted as self-reviews. Reuse a deprecated listicle slot; do not add file count.
* **The Incumbent Ad-Spend Intercept Play (Day-1 Launch Sequence — Rob Hoffman):** Target the Day-1 flagship comparison slot as a **`[Category Incumbent] Alternatives` Hub** (`/blog/[incumbent]-alternatives` or `/[incumbent]-alternatives`) aimed directly at the category's largest VC-backed ad-spender (the competitor spending the most on paid acquisition with the highest enterprise pricing floor, annual lock-in, or hidden platform fees — e.g., a $15,000/mo minimum or $192,000 Year-1 contract floor). When mid-market prospects click the incumbent's paid ads and experience pricing or contract shock, they immediately pivot to Google and ChatGPT searching `"[Incumbent] alternatives"` (unbranded discovery, since a brand-new domain has zero search volume for `"[New Brand] vs [Incumbent]"`). Staging an honest, review-backed alternatives hub against the top ad-spender on Day 1 — structured per [kirby-aiseo-skill](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.50 (above-the-fold Quick Answer BLUF, selectable HTML `<table>` with `<33d` pricing verification timestamp, transparent first-person bias disclosure, and *"When [Incumbent] May Still Be the Better Fit"* symmetry) — allows a brand-new domain to piggyback on the incumbent's multi-million-dollar ad spend and capture immediate high-intent, bottom-of-funnel demo/conversion traffic from Day 1, before expanding into 1v1 `"[New Brand] vs [Competitor]"` spokes in Tier 2/3.
* **Off-site (where consensus actually shifts):** the syndicated third-party comparison placement reinforcing the §1.1 primary association belongs to Stage 3.2 velocity-matched links and [kirby-off-page-seo](../../kirby-off-page-seo/SKILL.md) — do not invent outreach here.
* **Guardrail:** Any comparison page that positions the brand as superior requires explicit user confirmation before publishing (defamation caution in the doctrine block; claims must be verifiable and current).

### 2.2 Controlled Launch Sequencing & The Programmatic "Mountain Pattern" Safeguard

*Source: The SEO Meta Study (Krešimir Ćorluka; Zenodo DOI: 10.5281/zenodo.22768160) discussed in The Edward Show Ep. 1191/1207.*

* **The Anti-Shotgun Sequencing Law:** Dumping 500–1,000 programmatic pages on Day 1 on a fresh domain ("Shotgun Launching") is reported (single-source, unverified) to overwhelm crawler allocation, trigger template fail-rate alarms (`Crawled - currently not indexed` via [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 8), and trigger low-differentiation spam flags ([`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 7); staged rollouts are reported to reduce catastrophic template de-indexing risk.
* **The 3-Tier Launch Horizon:**
  1. **Tier 1 (Day 1–30 — The Core Bastion):** Deploy only the core authoritative pages (Homepage, primary money page, one flagship comparison page per §2.1, `/contact/`, and `/about/` integrating `/trust` + `/facts` — or dedicated `/trust` + `/facts` pages, which take the total past the Top-5 cap and need explicit user approval per the §2.2 Hard Approval Gate, with `OAI-SearchBot`/`PerplexityBot` unblocked from Day 1, zero `AggregateRating` JSON-LD on third-party reviews, and passing Rank-and-Rent, Logo-Swap Lookalike [`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) Module 7 §7.3, and Above-the-Fold Viewport-Match [`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §1.9 gates). Establish the §1.1 primary entity association and allow Googlebot and AI search crawlers to map clean site architecture.
  2. **Tier 2 (Day 31–90 — The 90-Day Stabilization Window):** Monitor indexation and crawl queues. Newly launched core pages that have just started getting impressions are frozen for the window (directional, single-source; not a Google rule): only changes already filed in `seo_changelog.json` plus defect fixes (broken pages, factual or legal errors, security), per the `FREEZE` entry in [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 15 §15.2. Single-variable modifications logged in `seo_changelog.json` apply only to non-frozen pages. Never expand page count until Tier 1 pages demonstrate stable crawl frequency and striking-distance rankings.
  3. **Tier 3 (Month 4+ — Controlled Expansion):** Only after the domain establishes baseline trust, begin rolling out programmatic or long-tail clusters in batches of 25–50 pages, each batch needing explicit user approval per the §2.2 Hard Approval Gate.
* **The "Mountain Pattern" Safeguard for Programmatic Pages:**
  * When generating programmatic directories (location landing pages or product catalogs), never publish thin boilerplate templates with only city names or SKU numbers swapped.
  * Every programmatic page must satisfy the **4-Point Mountain Verification Gate**:
    1. **Unique Data Density:** Passes the [`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 7 Rule 1 gate (**`>=60%` unique post-strip body content AND `<25%` 8-word shingle overlap** after stripping nav, footer, and forms; verified by the `kirby-local-seo` Module 7 §7.5 Swap Test, watching for the AI paraphrase paradox and 5-minute collapse check), built from truly unique local or product data (local project photos per in-situ standards, local staff bylines, or unique technical datasheets).
    2. **Context Saturation:** Embed explicit attribute and constraint matrices ([`kirby-decision-engine-optimization`](../../kirby-decision-engine-optimization/SKILL.md) Module 7) answering pre-sale edge-case queries.
    3. **Zero Orphan Pages:** Every programmatic page must be inlinked from category hub structures with crawlable HTML links ([`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 19).
    4. **Hard Approval Gate:** Any generation of page files beyond the Stage 2 Top 5 cap, automated or manual, halts for explicit human approval before those page files are written. The Stage 2 `content_manifest.csv` is the approval artifact and is not gated. In non-interactive mode, write the manifest only and do not generate beyond-cap pages.

## Stage 3: The "Zero to 100" Off-Site Playbook

The core mechanic is to build the *entire* site in a **non-indexed staging environment**, then flip it live on "Day 1" and force-index via GSC sitemaps alongside the entity-stacking bundle below (paced, not bunched into one burst, per §3.1). Generate the playbook and save it explicitly to `[brand-slug]-launchpad/execution_playbook.md` with this strict timing:

### 3.1 Entity Stacking & Forced Indexing (Day 1-3)
*   Provide a checklist for social profiles, citations, reference sites, and directories. Aim to get these live early (the 1-3 day target is a pacing goal, not a requirement); do not bunch them into one burst, because burst velocity is a reported spam-classifier signal (directional, single-source).
*   **Unique Attribute-Led Directory Bio Template (Kasra Dash V3):** Never paste identical boilerplate bios across directories. Enforce this 4-line modular structure that rotates the opening attribute hook per directory while keeping entity facts locked:
    `[Attribute + ICP + Outcome] / [1-sentence hard-number proof] / [Service Areas or Core Capabilities] / [Identical NAP & Canonical URL]`
*   Offer indexing requests (via GSC) only within the confirmation guardrail below; mass request-indexing is quota-bound and footprint-risky (see `kirby-seo-timing-benchmarks` Reference 05). `sameAs` is not an indexing method (directional, single-source): it is an identifier aid that lists only live, indexed profiles the brand owns and can verify.
*   **Guardrail:** You MUST require explicit user confirmation before executing any "massive trust-signal blast" or "forced indexing" actions. When asking, say that burst velocity is a reported spam-classifier signal (directional, single-source) and offer a staggered citation schedule over the first weeks as the alternative.

### 3.2 CPC-First 80/20 Tiered Link Pyramid & Velocity Guardrail (Month 1+)
*Canonical `agent-kb` node: `kb_get("seo.ops.tiered_links_pr_and_entity_defense")`.*
*   **CPC-First Tier 1 Selection & 80/20 Split:** Select Tier 1 commercial money pages by **Google Ads CPC** (e.g., `$70+` CPC proves real commercial buyer value) rather than raw keyword search volume; allocate **80% of build/link effort to commercial money pages and 20% to supporting silos**.
*   **Strict Tiered Link Routing (`T3 -> T2 ONLY`):**
    *   Route **Tier 3 long-tail supporting content strictly into Tier 2 mid-funnel hubs ONLY** — never link Tier 3 pages directly into Tier 1 money pages.
    *   **Aim external backlinks at Tier 2 mid-funnel assets** (rather than hammering Tier 1 or the homepage flatly), letting clean internal links pass filtered equity upward into Tier 1.
*   **Velocity & Leave-Alone Discipline:** Scale link velocity strictly with site footprint (e.g., 10 pages -> ~5 links, 100 pages -> ~20 links, 1,000 pages -> ~150 links; never blast 100 links at a fresh homepage). Over-publishing or over-linking trips spam filters — once a clean commercial asset ranks and earns, leave it alone instead of churning it.
*   Provide strategies for reverse-engineering competitor link overlap (filtering rival referring domains with `DR >= 20`, `traffic >= 1k`, and clean 2-year history).

### 3.3 AI Visibility
*   Detail tactics to trigger brand consensus in ChatGPT, Claude, and AI Overviews. Evaluate visibility using **3–5x multi-run Synthesis Recommendation Share probing** (plus multi-turn follow-ups) rather than single-prompt checks, calibrated to engine lag windows (**Google AIO: 2–4 weeks** vs. **ChatGPT Search / Thinking: 60–120 days**).
*   **AIO Parasite Incubation:** While the fresh domain sits out the sandbox and AI Overview quarantine, capture head-query AI Overview citations on parasite platforms and bridge the traffic to the owned domain — full strategy, 5-year longevity maintenance, and handover timing in `./module_1_aio_incubation_longevity.md`.

### 3.4 Fresh-Domain AI Overview Blackout (Condensed Routing Note — *not* a twin; full doctrine: `kirby-aiseo-skill` Module 1 §1.20)
*   Freshly registered domains hit a reported **24–72 hour anti-spam holding period** in Google AI Overviews (first documented on exact-match domains; treat as directional for any fresh domain), followed by **1–2 weeks** of indexation; AIO citations normalize **2–4 weeks** after the Day 1 flip (directional, single-source). Scoped to Google AI Overviews only — ChatGPT Search / Thinking (§3.3) is not quarantine-gated, though it carries a **60–120 day** consensus and indexation lag window.
*   **Measurement blackout:** do not judge an AIO reading before the end of week 2, and treat weeks 3-4 as the settling window (see `./module_2_launch_milestone_calibration.md` §2.2); earlier readings measure the quarantine and indexation ramp, not the content. Do not delay the Day 1 flip waiting out the window.

## Stage 4: Advanced Expansion

*   Once the root domain hits 10k monthly organic traffic (the baseline threshold), satellite microsites and parasite SEO become an option for long-tail coverage, subject to the guardrail below and `../../kirby-saas-syndicate/SKILL.md` (its dispatcher Stage 3). Satellites need real content of their own (Mountain Pattern safeguard, §2.2). Each satellite must also pass `../../kirby-seo-deployment/SKILL.md` Module 7 §7.3: each satellite must be a genuine standalone property disclosed as yours; do not build a network, and do not vary hosting, templates or markup to mask common ownership.
*   **Parasite handover:** If parasite assets were used, at the baseline threshold execute the incubation→ownership reversal from `./module_1_aio_incubation_longevity.md` §1.4 (parasite assets become citations; maintenance budget shifts to the owned domain).
*   **Guardrail:** You MUST require explicit user confirmation before executing any "satellite microsites" or "parasite SEO" tactics to ensure compliance with terms of service and risk tolerance.

## Execution Rules
- **Cross-Skill Routing:** For off-page execution details, see the [kirby-off-page-seo](../../kirby-off-page-seo/SKILL.md) skill. For deployment rules, refer to [kirby-seo-deployment](../../kirby-seo-deployment/SKILL.md). For the canonical doctrine behind §2.1 (comparison pages), §3.4 (fresh-domain quarantine), and entity trinity work, refer to [kirby-aiseo-skill](../../kirby-aiseo-skill/SKILL.md). For launch-calendar expectations, verify all Stage 3–4 milestones against the calibrated table in `./module_2_launch_milestone_calibration.md` (benchmark source: [kirby-seo-timing-benchmarks](../../kirby-seo-timing-benchmarks/SKILL.md)).
- **Hollow Shell Rule:** The full logic lives here in `00_dispatcher.md`. Never alter `../SKILL.md`.
