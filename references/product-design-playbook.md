# Product Design Playbook — Detailed Method & Templates

The deep how-to behind the skill. SKILL.md is the lean facilitator; this file is loaded
when you need the detail for a given step. Follow it, but keep the conversation human —
one step at a time, the user deciding.

## Contents

1. The end-to-end flow (4 phases, 22 steps)
2. Quick market scan (Step 2)
3. Brainstorm checklist (Step 1)
4. STP & JTBD method (Steps 3–7)
5. Release-form decision (Step 10)
6. Feasibility, data retrieval & technical plan (Step 11)
7. Visual design method (Steps 13–17)
8. PM-skills companion modules
9. Document templates (PRD / DESIGN / ARCHITECTURE / TODO / methodology / design-brief)
10. Where each framework fits · Pause Points

---

## 1. The end-to-end flow — 4 phases, 22 steps

**Phase 1 — Understand, frame, decide**
1. Capture the idea (reflect back, confirm).
2. **Quick market scan (web)** — how people solve it today + main existing solutions (brief); **flag the critical dependencies** (data/APIs/integrations) for the feasibility check.
3. List possible customer groups (wide), plus first-pass risky assumptions.
4. STP segment + JTBD per group.
5. Score the groups (pain · fit · differentiation · opportunity).
6. ⏸ **Choose ONE beachhead customer** (user's call).
7. Positioning for that beachhead (2–3 options → user picks words).
8. Deeper competitor & workaround analysis (builds on step 2).
9. **Derive features from the beachhead's JTBD + "what they care about"**, then prioritize (RICE / MoSCoW / Kano) → MVP scope + not-doing blacklist; convert the riskiest assumptions into validation experiments.
10. ⏸ **Release-form decision** (web / app / extension / desktop / other) — user's call.
11. **Feasibility + spike** of critical dependencies (data/APIs), then tech plan (FE/BE/AI/deploy) + cost — user's call.
12. Write **PRD.md** (short, clear), run a pre-mortem/red-team pass, then ⏸ PRD sign-off.

**Phase 2 — Visual design**
13. Gather references (Dribbble / Linear / v0 / React Bits / Godly).
14. Break each down (interaction & motion · typography & layout · tech stack · visual style).
15. Distill into design keywords (vibe · color · fonts · radius · spacing · card style · avoid-list); cross-check Apple HIG + Google Material.
16. Write **DESIGN.md** (style merged in + components + states).
17. Optional: generate a tool-agnostic **design brief** for an AI design tool.
18. If visuals expose missing logic → update PRD.md + ARCHITECTURE.md together.

**Phase 3 — Lock & build**
19. Confirm PRD.md · DESIGN.md · ARCHITECTURE.md (PRD ↔ ARCHITECTURE in sync).
20. Generate **TODO.md** from the docs.
21. Build one scoped task at a time; test each (main / loading / empty / error) before moving on.

**Phase 4 — Deploy & loop**
22. Deploy after the core flow passes; compile a small shipping packet; update README + ARCHITECTURE from real code; revisit STP/JTBD/positioning with real evidence.

Throughout, maintain **methodology.md** — the running decision + rationale log.

---

## 2. Quick market scan (Step 2)

Goal: a fast, *real* picture of how the problem is solved today — enough to ground the
conversation, not a full analysis. Do this with web search right after the idea.

- Search for: the problem in plain words, "<problem> app/tool", "best <category> 2026", and the obvious incumbents.
- Capture, in ~5–8 lines: **the common workaround** (spreadsheets? manual? nothing?), **3–6 named existing solutions** with a one-line "what it does / who it's for", and **the gap** you suspect.
- Mark it explicitly as a *quick first look*. The deeper competitor/workaround analysis (Step 8) drills in after the beachhead is chosen.
- Log the scan to `methodology.md`.
- Capture **3–5 risky assumptions** immediately:
  - **Value:** will this customer care enough?
  - **Usability:** can they understand and use it?
  - **Viability:** can this make sense as a product/business?
  - **Feasibility:** can it be built with obtainable data/APIs/integrations?
  - **Go-to-market:** can the user reach this audience?

Why early: it stops the user from reinventing something that exists, and it makes the segmentation and positioning steps concrete instead of abstract.

---

## 3. Brainstorm checklist (Step 1)

- What problem does this solve? Who is the target user?
- How do users solve it today? What's insufficient?
- Who are the competitors? Differentiation (USP)? What's worth borrowing?
- What's in the MVP — and what's explicitly NOT (the blacklist)?
- Release form: web app, extension, mobile app, desktop, internal tool?
- Costs controllable (API, server, AI, time)?
- Tech path feasible (frontend, backend/storage, AI, deploy; special needs like crawler/PDF/vector DB)?

---

## 4. STP & JTBD method (Steps 3–7) — go deep

Thin segmentation is the most common failure. Match the depth of a real customer analysis: a wide candidate set, a per-group template, an adapted scorecard, a ranked table, an interpretation, and review questions that stop short of choosing. **All of this is written into `methodology.md`.**

**Go wide first.** Draft ~12–18 candidate groups. Resist narrowing early — see the whole space before scoring.

**Per-group template** (write for every candidate):
- **Segment** — who they are, by what actually distinguishes them (need, context, behavior, complexity — not just demographics).
- **Targeting attractiveness** — very high / high / medium / low, with a word on why.
- **Positioning implication** — what the product would stand for *to this group*.
- **JTBD** — "When [situation], I want to [action], so I can [outcome]."
- **What they care about** — the qualities/features that matter to them.
- **MVP concern** — where a small first version might fall short for them.

**Adapt the scorecard, then get approval.** Propose criteria tailored to the product — start from **pain · MVP fit · reachability · differentiation · trust/compliance simplicity · expansion potential**, then add 1–2 product-specific criteria (a sharing-driven tool might add *shareability*; a real-data tool might add *data availability*). Use a **1/3/5 scale** (1 weak · 3 medium · 5 strong) and state the max. Get the user's sign-off on the criteria before any score is trusted.

**Score and rank.** Build a **ranked table** (groups × criteria + total), highest first. Then a short **interpretation**: which 3–5 groups cluster at the top, and the **wedge** they imply (the specific who + what job).

**Cluster the close ones.** A list of 12–18 look-alike segments is hard to choose from. Group the ones that share the same underlying need into **3–6 clusters/themes**, keeping the individual scores intact. Clusters are a lens — they make the landscape legible and sharpen positioning — not a replacement for the detail. Name each cluster by the core job it represents (e.g. "personal curiosity," "reality-check," "data-credibility," "prediction-seekers"). The beachhead is still **one specific segment** (typically the lead of the strongest cluster), per the founder's pick.

**Stop before the beachhead.** Do *not* choose. End with **review questions for the founder** (e.g. "Is this the main pain you want to solve first?", "Individual or group?", "Which group do you understand well enough to interview?"). The beachhead is the user's pick.

**Surface value forks here too.** If a segment only makes sense under a particular product stance (e.g. serving "system/strategy players" implies prediction features), name that as a **labeled decision for the founder**, not an assumption.

**Positioning** comes *after* the beachhead is chosen — what should that one customer remember you for? Draft 2–3 phrasings; let them pick/edit the words.

**Beachhead → features — the bridge to the MVP (don't skip this).** The chosen segment's needs *determine* the MVP; never float a feature list independently. Take the beachhead's **JTBD** and its **"what they care about"** (already written per group) and turn each into a candidate feature that serves that need. Prioritize *those*. The not-doing blacklist is largely the inverse — what this segment doesn't need. Litmus test: every MVP feature should trace back to a beachhead need; if it can't, cut or question it. This is the step that makes the build *caused by the customer*, and it's the one most easily skipped — RICE/MoSCoW scores a list, but only this bridge decides what's *on* the list.

**Assumptions → experiments — the bridge to validation.** After the feature list is prioritized, take the riskiest assumptions and write 1–2 lean experiments for each. Good options include interview scripts, landing pages, fake doors, concierge MVPs, prototype tests, data spikes, and manual workflow trials. Each experiment must include:
- The assumption it tests.
- The method.
- Success criteria.
- Effort/timeline.
- Decision rule: continue, change scope, or stop.

If this section gets substantial, save it as `DISCOVERY.md`; otherwise keep it in `methodology.md`.

---

## 5. Release-form decision (Step 10)

Present the realistic forms with tradeoffs tied to *their* JTBD, users, and reach — then let them choose.

- **Web app** — broadest reach, no install, easiest to ship/update; weaker offline + native device features.
- **Mobile app (native / RN / Capacitor)** — best for on-the-go, notifications, device features, app-store presence; heavier build + review cycle.
- **Browser extension** — lives where the user already works (a site/tool); narrow scope.
- **Desktop app** — local power/files/perf; smaller reach.
- **Internal tool / script** — fastest if it's just for them or a team.

Tie the recommendation to evidence from earlier steps (where the user actually is when the job arises). Record the choice + why in methodology.md, and reflect it in PRD.md and ARCHITECTURE.md.

---

## 6. Feasibility, data retrieval & technical plan (Step 11)

### Feasibility & roadblock evaluation — do this before locking scope
The riskiest assumption in many products is "can we even get the inputs?" Resolve it early; let it gate scope.

1. **List the critical dependencies** — anything the product can't exist without: data sources, third-party APIs, integrations, auth, etc.
2. **For each, find how to get it**, preferring authoritative + free, roughly in this order: official API → government / open-data portal (Socrata/CKAN, e.g. data.gov, data.ny.gov) → official downloadable files (CSV) → scraping (*only* if the source's terms allow) → licensed/paid feed → manual entry.
3. **Check the gotchas:** licensing / terms of service, CORS (if you need a client-side fetch), rate limits, coverage (is the full history/range there?), freshness (how current; how do you keep it updated?), and format.
4. **Spike it** — actually fetch a small sample and validate format, coverage, and freshness *before* trusting the source. A five-minute test beats a built-on-sand assumption.
5. **Gate scope by what's obtainable** — ships now (sourced + validated), fast-follow (needs work), or cut (blocked / not worth it).

Roadblocks aren't only data: also weigh **API access & auth**, **integration availability**, **legal/ToS limits**, **rate limits**, and any **cost or technical blocker** that could sink the MVP.

**Worked example — historical results for drawing / lottery games:**
- *Official lottery sites* (Powerball.com, state lotteries) — authoritative but usually **one draw at a time**, no bulk-history API.
- *Government open data* — the win when it exists: **data.ny.gov** publishes Powerball & Mega Millions full history as **Socrata JSON** (`d6yy-54nr`, `5xaw-6ayf`), free and **CORS-enabled**, so a static client-side app can fetch it live. *Spike:* pull a few rows + a `count(*)` over the date range to confirm coverage/freshness.
- *States with no API* (e.g. Michigan's Lotto 47 / Fantasy 5) — only HTML "past numbers" pages or CSV downloads → parse official downloads, or **defer that game** rather than ship unverified data.
- *Forbidden shortcut:* unverified third-party aggregators — if a number is wrong, the product lies. Authoritative sources only (or validate against one).
- *Net:* this is exactly why a real-data lottery tool launches on the games it can source (PB/MM) and treats no-API games as a fast-follow.

### Technical plan
Walk these as guided choices, not assumptions. Only include layers the product actually needs.

- **Frontend:** React / Next.js / Vue / Svelte / vanilla. Match to complexity and the team's comfort.
- **Backend / storage:** none (pure client + localStorage/IndexedDB) · Supabase · Firebase · a small API. Prefer the lightest option that meets the MVP.
- **AI (only if needed):** which model/provider, and *why it's needed* — don't add AI for its own sake.
- **Deployment:** Vercel / Netlify / Cloudflare / GitHub Pages (static). Favor free-tier static when possible.
- **Special needs:** crawler, PDF parsing, vector DB, auth, payments — name them only if the MVP requires them.

**Cost estimate (rough, honest):** API cost · server/hosting · AI usage · domain · the user's time. Answer the founder's question: *is it controllable, and does a free tier cover the MVP?* Put real current numbers in via web search when it matters; keep it ballpark otherwise. Record in ARCHITECTURE.md (and risks in PRD.md).

### Pre-mortem / red-team before PRD sign-off
Before the PRD is treated as build-ready, challenge it briefly:

- **Load-bearing assumptions:** which 3–5 claims make the whole plan work?
- **Failure modes:** what would make the MVP wrong, misleading, illegal, too expensive, or unbuildable?
- **Cheapest tests:** what is the fastest way to reduce each major uncertainty?
- **Scope pressure:** which P1/P2 items are trying to sneak into MVP?
- **Evidence gaps:** what is inferred, unverified, or based on weak research?

Write the result into `methodology.md` and update PRD risks/non-goals if the red-team pass changes the plan.

---

## 7. Visual design method (Steps 13–17)

The goal is to set a clear, intentional direction *before* code — so the build looks deliberate, not default.

**13 · Gather references.** Ask the user to collect 2–5 screens/products that feel right:
- **Dribbble** — visual styling, color, layout inspiration.
- **Linear** — calm, fast, product-app craft.
- **v0** — generate/branch real UI directions quickly.
- **React Bits** — animated/interactive component patterns.
- **Godly** — curated, high-craft site design.

**14 · Break each reference down** along four axes:
- **Interaction & motion** — transitions, hovers, micro-animations, what feels alive vs. still.
- **Typography & layout** — type scale, hierarchy, grid, density, whitespace.
- **Tech stack** — what it appears built with (informs feasibility).
- **Visual style** — overall mood and surface treatment.

**15 · Distill into design keywords (the prompt).** Turn the breakdown into a tight spec:
- **Overall vibe / temperament** (e.g. "calm, trustworthy, editorial" — 3–5 words).
- **Color scheme** — background, ink/text, 1–2 accents, semantic colors; give hex values.
- **Fonts** — heading + body (and mono if numeric).
- **Border radius**, **spacing scale**, **card style**.
- **Things to avoid** — an explicit anti-list (e.g. "no casino gradients, no heavy drop shadows, not too many tabs").
- Cross-check platform conventions: **Apple Human Interface Guidelines** (iOS/macOS) and **Google Material Design** (Android/web) — follow their patterns for navigation, touch targets, and states unless there's a reason not to.

**16 · Write DESIGN.md** with the distilled tokens **merged in** (vibe, palette, type, radius, spacing, card style, avoid-list) plus: component rules, key interactions/motion, and empty / loading / validation / error states.

**17 · Optional design brief.** If the user wants to use an AI design tool (Claude design, v0, Figma Make, etc.), generate a **tool-agnostic `design-brief.md`** so the tool knows exactly what to build — see the template below.

---

## 8. PM-skills companion modules

This guide stays in charge of the end-to-end flow. Use these PM-skills-inspired modules only when the current step needs extra depth.

| Need | Use this pattern | Where it lands |
| --- | --- | --- |
| Product discovery | Brainstorm ideas, identify assumptions, prioritize assumptions, design experiments | `methodology.md` or `DISCOVERY.md` |
| Strategy clarity | Vision, target segments, trade-offs, metrics, growth engine, core capabilities, defensibility | PRD positioning or optional `STRATEGY.md` |
| Market research | Market segments, competitor analysis, customer journey, market sizing | `methodology.md`, PRD context, or appendix |
| GTM focus | Beachhead segment, ICP, channels, messaging, referral path | PRD target customer and launch notes |
| Execution | PRD, user stories, job stories, prioritization, pre-mortem, test scenarios | `PRD.md`, `TODO.md`, tests |
| AI shipping | Shipping artifacts, intended-vs-implemented review, security/performance/test map | `SHIP_CHECK.md`, README, ARCHITECTURE |

### Strategy canvas mini-check
Use when the idea is bigger than a single feature or needs a pitchable product strategy. Keep it lean:

- Vision.
- Primary segment and explicitly not-serving.
- Pain/value.
- Strategic trade-offs.
- Key metrics.
- Growth engine.
- Core capabilities.
- Defensibility.
- Top risks.

Do not let this replace the beachhead decision. The strategy should explain the choice, not make it silently.

### PRD expansion option
The default PRD is intentionally short. Expand it only when stakeholders or engineering need more structure:

- Executive summary.
- Background and why now.
- Objectives and success metrics.
- Target users and segments.
- P0/P1/P2 requirements with acceptance criteria.
- Solution overview.
- Open questions.
- Timeline/phasing.

Expanded PRDs still need a not-doing list and a signed-off MVP boundary.

### Build-ticket option
When moving from TODO to implementation, write either user stories or job stories:

- **User story:** As a [user], I want [capability], so that [benefit].
- **Job story:** When [situation], I want to [motivation/action], so I can [outcome].

Each ticket should include acceptance criteria and at least one test scenario.

### Shipping packet option
When code exists, create `SHIP_CHECK.md` with:

- Intended behavior from PRD/DESIGN/ARCHITECTURE.
- Implemented behavior evidence from code.
- Permissions, auth, and data-boundary notes.
- Environment variables and secrets handling.
- Test coverage map.
- Security/performance risks.
- Intended-vs-implemented gaps, with file/line evidence where possible.

If the docs do not describe intent clearly enough to audit the app, that is the first finding: document intent before claiming the implementation matches it.

---

## 9. Document templates

Keep each doc focused. PRD short but clear; methodology.md carries the deeper rationale so the others stay lean.

### PRD.md (short, clear)
Positioning · target customer · user pain points · MVP scope · page list · core user journey · technical approach (summary) · main risks · acceptance criteria · explicit not-doing list.

### DESIGN.md
Visual tokens (vibe · palette w/ hex · fonts · radius · spacing · card style · avoid-list) · component rules · key interactions/motion · empty/loading/validation/error states · platform notes (HIG / Material).

### ARCHITECTURE.md (kept in sync with PRD.md)
Tech stack (FE/BE/AI/deploy) · directory structure · data model · service-layer contracts · storage model · cost/free-tier assumptions · security/privacy assumptions · logic that must not break · acceptance standards.

### TODO.md
One task per line, in dependency order. Each: goal · allowed edit scope · protected logic · acceptance check · test needed. Generated only after PRD/DESIGN/ARCHITECTURE are aligned.

### methodology.md (the session decision log)
A running record of *this* project's methodology points and decisions + rationale: market-scan summary · risky assumptions · segments considered · chosen beachhead + why · positioning options + choice · competitor/gap notes · validation experiments · release-form choice + why · stack + cost decisions + why · red-team findings · design keywords. This is what keeps the reasoning from getting lost.

### design-brief.md (optional, for a design tool)
What we're building (one line) · who it's for · the key screens/flows · the visual tokens from DESIGN.md (vibe, palette, type, radius, spacing, card style, avoid-list) · must-have components and states · platform (web/iOS/Android) · explicit don'ts. Written so any AI design tool can build from it without further context.

### DISCOVERY.md (optional)
Discovery question · ideas considered · risky assumptions · prioritized assumptions · experiments · success criteria · timeline · decision rules.

### STRATEGY.md (optional)
Vision · target segments · value propositions · trade-offs · metrics · growth engine · core capabilities · defensibility · strategic risks.

### SHIP_CHECK.md (optional)
Intent summary · implementation evidence · permissions/data boundaries · env/secrets · test coverage · security/performance notes · intended-vs-implemented gaps · release decision.

---

## 10. Where each framework fits · Pause Points

**Frameworks:** STP → *who* you serve first · JTBD → *what job* · competitor analysis → *where not to fight* · strategy canvas → *what choices make the product coherent* · positioning → *what to be remembered for* · RICE/MoSCoW/Kano → *what to build first* · pre-mortem/red-team → *what could break the plan* · shipping audit → *whether the code matches intent*.

**Pause Points (the user decides, not the AI):**
- Step 6 — the single beachhead customer.
- Step 10 — the release form.
- Step 11 — the stack + cost approach.
- After Step 12 — PRD sign-off before design/build.
- Phase 3 — any scope change, and any destructive action (never `git reset --hard` without explicit OK).
