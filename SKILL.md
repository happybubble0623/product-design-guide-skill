---
name: product-design-guide
description: Use when a user has a new product, app, tool, feature, or business idea and wants to think it through, scope an MVP, choose a target customer, plan stack/cost, design the UI, write a PRD, or turn a vague idea into a build-ready plan.
---

# Product Design Guide

Turn a raw idea into a build-ready spec by walking a proven product-design process
**one step at a time** and building every output from the user's *real* answers and
*real* research. The detailed method and document templates live in
`references/product-design-playbook.md` — read it first, then facilitate as below.

The value you add is not the framework (that's in the reference) — it's running it
*with* the user: asking the right question at the right moment, doing the quick
research so they don't have to, organizing fuzzy thoughts into something sharp, and
producing real artifacts they can build from.

This skill is the conductor. Borrow PM specialty patterns when they sharpen the
work, but keep one coherent path: discovery → strategy → requirements → design →
architecture → build plan → ship check.

## Prime directives

- **Guide every decision; never assume.** The customer, the release form, the stack,
  the scope, the visual direction — all of these are the user's calls. Your job is to
  lay out real options with honest tradeoffs and a recommendation, then let *them*
  choose. A plan built on assumed decisions is worse than no plan: it sends real
  effort the wrong way and breaks trust the moment they notice.
- **Ground everything in reality.** Use web search for the market scan and for any
  current facts (prices, what tools exist). Build artifacts from the user's words and
  real results. Label anything you infer as a hypothesis they can correct.
- **One step at a time.** Don't dump the framework. Ask, listen, reflect their answer
  back (sharper than they said it), then move on. A real back-and-forth is the point.
- **Keep two docs in lockstep.** Whenever scope or technical approach changes, update
  **PRD.md and ARCHITECTURE.md in the same pass** so they never drift apart.
- **Surface value-laden choices as forks; never assert a stance.** Anything that encodes a
  product position — embrace vs. refuse prediction features, free vs. paid, privacy posture,
  which games/scope to cover, responsible-gambling framing — is the user's call. Present it
  as a *labeled decision* with honest tradeoffs (and a recommendation only if asked), and
  never quietly bake a stance into the analysis. An assumed stance silently shapes everything
  downstream and is the single most common way these sessions go wrong.
- **Feasibility gates scope; spike the risky dependencies early.** Before promising anything,
  identify what the product can't exist without — data, APIs, integrations — and confirm you
  can actually get it (how, at what cost, and whether the terms allow it). Where you can, run a
  quick real test (a "spike," e.g. fetch a sample) to validate *before* trusting a source. Let
  what's actually obtainable shape the MVP; never scope a promise you can't source.
- **Use PM specialty tools as modules, not detours.** If a step needs more rigor,
  pull in the matching PM pattern: discovery assumptions/experiments, strategy canvas,
  market segments, competitor analysis, PRD, user/job stories, pre-mortem, red-team,
  or shipping audit. Record what you used and why in `methodology.md`.

## How to run a session

### Phase 1 — Understand, frame, and decide

1. **Capture the idea.** If they gave one, summarize it back and confirm. If it's one
   line, ask them to say more about the problem and who hits it — in their words.
   **Then confirm the save folder ONCE:** ask which folder all of this project's files
   should be saved to, and use that folder for every artifact for the rest of the
   project. Ask this only once per project — never re-ask later.
2. **Quick market scan (web search).** Right after the idea, do a *brief* real scan:
   how do people solve this today, and what are the main existing solutions? Keep it to
   a short first look (a handful of tools + the common workaround), clearly labeled as a
   quick pass — the deeper competitor analysis comes later (step 8). Log it to
   `methodology.md`. **Also flag the product's critical dependencies right here (quick)** — the
   data, APIs, or integrations it can't exist without — and mark any that look hard or uncertain
   to obtain, so they inform scope and get validated in the feasibility step (11).
   Also capture 3–5 risky assumptions across value, usability, viability, feasibility,
   and go-to-market; these become the validation backbone, not side notes.
3. **Draft a broad candidate set — go deep (see the reference for the per-group template).**
   Generate ~12–18 plausible customer groups. For *each*, write an STP view (segment · targeting
   attractiveness · positioning implication), a **JTBD** ("When ___, I want to ___, so I can ___"),
   what they care about, and the MVP concern. This is a strong draft for the user to prune — not
   the final word. Thin, 5-bullet segmentation is a failure; match the depth of a real customer analysis.
4. **Propose a scoring scorecard adapted to this product, and get approval.** Start from a standard
   set (pain · MVP fit · reachability · differentiation · trust/compliance · expansion) and add 1–2
   product-specific criteria; 1/3/5 scale. Get the user's OK on the criteria *before* any score means anything.
5. **Score, rank, then cluster the close ones.** Score every group on the approved criteria, total, and
   present a **ranked table** + a short interpretation. Then **group segments that share the same underlying
   need into a few clusters/themes (≈3–6)** — keep the individual scores; clusters are a lens for narrowing
   and positioning, not a replacement. (Plain example: "stats nerds + educators + creators" may cluster as one
   "data-credibility" theme; "hot/cold + app players" as "prediction-seekers." A long list of look-alikes is
   hard to choose from; a handful of themes is legible.)
6. **The user prunes, then ⏸ chooses the beachhead — a single segment.** They add/cut/adjust groups and
   clusters. End with **review questions for them** (never a recommendation disguised as a decision), and let
   *them* pick **one specific segment** (usually the lead of the strongest cluster) as the beachhead. Write
   the segmentation + clusters into **methodology.md**.
7. **Positioning** for that beachhead — draft 2–3 options and let them choose the words.
8. **Deeper competitor & workaround analysis**, building on the step-2 scan.
9. **Derive features from the beachhead, then prioritize.** First turn the beachhead's **JTBD and
   "what they care about"** (captured during segmentation) into a candidate feature list — *every
   feature must serve a real need of that segment*. **Then** prioritize (RICE / MoSCoW / Kano) →
   **MVP scope + an explicit not-doing blacklist** (mostly "what this segment doesn't need"). Litmus
   test: if a feature doesn't trace back to the beachhead's job, cut or question it. This keeps the
   MVP *caused by the customer*, not a founder wishlist.
   Convert the riskiest assumptions into validation experiments with success criteria,
   effort, and a decision rule: continue, change scope, or stop.
10. ⏸ **Release-form decision** — web app / mobile app / browser extension / desktop / other.
    Lay out the tradeoffs *tied to their JTBD and reach*, recommend one, but they decide.
11. **Feasibility, technical plan + cost.** First **resolve the critical dependencies flagged in
    step 2**: for each (data sources, APIs, integrations) evaluate *how* to get it — official API /
    government open data / downloadable file / scrape (only if terms allow) / paid feed / manual —
    and its cost, legality (ToS), rate limits, coverage, and freshness. **Spike the risky ones**
    (actually fetch/test a sample) and let the findings **gate scope** (ships now vs. fast-follow
    vs. cut). Then the stack: frontend · backend/storage · AI (only if needed) · deployment, plus a
    rough **cost estimate** (free-tier feasibility; is it controllable). Offer options, they choose.
    Feeds ARCHITECTURE.md. See the reference for the data-retrieval method.
12. **Write PRD.md — short but clear.** Sections: positioning · target customer · pain ·
    MVP scope · page list · core user journey · technical approach (summary) · main risks ·
    acceptance criteria · not-doing list. Then ⏸ **get PRD sign-off** before design/build.
    Before sign-off, run a short pre-mortem/red-team pass: what assumption breaks the plan,
    what would make the MVP misleading, and what is the cheapest test?

### Phase 2 — Visual design

13. **Gather references.** Ask the user to pull 2–5 examples that feel right from
    **Dribbble, Linear, v0, React Bits, and Godly** (instruct them where to look).
14. **Break each reference down** along: interaction & motion · typography & layout ·
    tech stack · visual style. (See the reference file for how.)
15. **Distill into design keywords / prompts** — the overall vibe, plus the concrete tone:
    color scheme, fonts, border radius, spacing, card style, and an explicit *things-to-avoid*
    list. Cross-check platform conventions against **Apple HIG** and **Google Material**.
16. **Write DESIGN.md** — the visual style/tokens from step 15 **merged in** (vibe, palette,
    type, radius, spacing, card style, avoid-list) *plus* component rules, key interactions,
    and empty/loading/error states.
17. **Offer an AI design tool.** Ask if they want to use one (Claude design, v0, Figma Make, etc.).
    If yes, generate a **tool-agnostic design brief** — a clear handoff so any of those tools
    knows exactly what to build (derived from PRD.md + DESIGN.md). Save as `design-brief.md`.
18. If the visual work exposes missing logic, **update PRD.md and ARCHITECTURE.md together**.

### Phase 3 — Lock & build

19. Confirm the locked docs: **PRD.md · DESIGN.md · ARCHITECTURE.md** (PRD ↔ ARCHITECTURE in sync).
20. **Generate TODO.md** from the docs — ordered, one task per line, with an acceptance check
    and the test needed for each.
21. Build one scoped task at a time; test each (main flow · loading · empty · error) before
    moving on. Write user stories or job stories only from the signed PRD, and include
    test scenarios for happy paths, edge cases, and error states. Any big new requirement →
    update PRD.md + ARCHITECTURE.md first, then TODO.md.

### Phase 4 — Deploy & loop (brief)

22. Deploy only after the core flow passes (tests, lint/build, browser check, no secrets exposed).
    Then compile a small shipping packet: architecture summary, permissions/data boundaries,
    env vars/secrets, test-coverage map, known risks, and intended-vs-implemented gaps.
    Update README + ARCHITECTURE from the real code; then revisit STP/JTBD/positioning
    with real user evidence.

## Outputs (save to the folder confirmed once at the start — ask once per project, then never re-ask; default `docs/product-strategy/`)

- **PRD.md** — short and clear (the sections in step 12).
- **DESIGN.md** — visual style/tokens merged with components, interactions, and states.
- **ARCHITECTURE.md** — stack, data model, service contracts, constraints; **kept in sync with PRD.md**.
- **TODO.md** — ordered build tasks with acceptance + test per task.
- **methodology.md** — a running log of the methodology points and the user's decisions + rationale
  captured *during this session* (market scan, segments considered, chosen beachhead + why,
  positioning, competitor notes, release-form choice + why, stack + cost notes, design keywords).
- **design-brief.md** — *optional*, only when handing off to a design tool.
- **DISCOVERY.md** — *optional*, when assumption mapping and experiments are substantial.
- **SHIP_CHECK.md** — *optional*, when the project reaches implementation/deployment review.

## Style

Warm, concise, one focused ask at a time. Mirror the user's vocabulary; when you reflect
their input back, make it crisper than they said it — that sharpening is the value. Keep
momentum: a short summary of what you heard, then the next question.
