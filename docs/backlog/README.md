# Backlog

The single source of truth for what gets built next. Owned jointly by the **GTM & Innovation** subagent (writes tickets) and the **Implementation Developer** subagent (ships them).

## How it works

1. **Ideate** — `/ideate` (or `@gtm-innovation`) generates new tickets and drops them in this directory as `NNNN-kebab-title.md`.
2. **Groom** — `/groom` re-prioritizes existing tickets, rewrites vague ones, prunes the no-longer-worth-doing.
3. **Ship** — `/ship` (or `/ship 0003`) picks the top-priority ticket, opens a branch, writes the test first, ships it through CI, opens a PR.

The PR merges only when the gating CI checks pass (see `AGENTS.md`).

## Ticket conventions

Every ticket lives in its own file named `NNNN-kebab-title.md` where `NNNN` is a zero-padded incrementing id. Use `_template.md` as the starting point — copy it, don't edit it.

**Frontmatter is required:**

```yaml
---
id: 0007
title: Auto-split panels by drawn date
status: groomed     # proposed | groomed | in-progress | shipped | rejected | needs-discovery
priority: P1        # P0 (do now) | P1 (next sprint) | P2 (someday-maybe) | P3 (icebox)
area: labs          # labs | plan | meals | today | progress | settings | infra | privacy | growth
created: 2026-05-14
owner: gtm-innovation
---
```

**Body must include:**
1. **User story** — the persona + behavior + outcome triple.
2. **Why now (four lenses)** — Product Owner, Stakeholder, User, Growth.
3. **Acceptance criteria** — checkbox list that maps 1:1 to E2E test scenarios.
4. **Out of scope** — explicit anti-goals so the dev agent doesn't gold-plate.
5. **Engineering notes** — files to touch, dependencies, hard constraints.
6. **Implementation log** — appended by the dev agent during execution.

## Priorities

- **P0** — ships this week. Either user-visible breakage, a security/privacy issue, or a wedge a sibling ticket depends on.
- **P1** — ships next. The next compounding lever (a real feature, a meaningful UX leap, a moat-deepener).
- **P2** — someday-maybe. Good ideas waiting for context. Most tickets sit here.
- **P3** — icebox. Don't ship without a fresh `/groom` pass first.

## Statuses

- `proposed` — written by GTM, not yet validated for execution.
- `groomed` — validated; acceptance criteria are test-shaped; ready for dev to pick up.
- `in-progress` — a feature branch + PR is open against it.
- `shipped` — merged on `main`. Keep the file for traceability.
- `rejected` — closed without shipping. Body explains why.
- `needs-discovery` — too vague; needs a `/groom` rewrite or human conversation.

## Index (top of the stack, by priority)

> Updated by `/groom` (and by `/ship` when it flips a row to `shipped`). This table is the truth about ORDERING; the ticket file frontmatter is the truth about STATUS. `scripts/check-backlog.mjs` runs in CI (the "Typecheck + build" gating job) and **fails the build if any row's status disagrees with its ticket file**, so the two can never drift in a merged commit.
> Sorted by status (in-progress > groomed > proposed > needs-discovery > shipped > rejected), then priority (P0 > P1 > P2 > P3), then id ascending.

| id | title | priority | status | area |
|----|-------|----------|--------|------|
| 0060 | The backup file never carries your key — strip the Anthropic key from the .almanac.json export, keep the device's key on import | P0 | groomed | privacy |
| 0037 | What this costs to run — an honest pennies-per-action estimate before the user trusts a key, and a running tally after | P1 | groomed | onboarding |
| 0057 | The supplement snapshot — capture what you're already taking so the plan can name synergies and flag timing conflicts | P1 | groomed | onboarding |
| 0058 | The habit catch-up card — retroactively log the past week from a compact grid on Today | P1 | groomed | today |
| 0023 | Insight stance — pin, snooze, or dismiss insights into the persistent timeline | P2 | groomed | plan |
| 0026 | Same marker, different lab — surface the canonicalization that lets a trend span report formats | P2 | groomed | labs |
| 0030 | The grocery list, out of the app — copy or share the week's shopping to the partner who actually shops | P2 | groomed | meals |
| 0034 | You earned the next tier — show the user the adherence that promoted a habit when the plan recomposes | P2 | groomed | plan |
| 0035 | Keep the meals that stuck — carry the dishes you actually ate into the next week's re-roll | P2 | groomed | meals |
| 0039 | What we ruled out — name the patterns the engine checked and did NOT find, so a clean panel reads as reassurance instead of silence | P2 | groomed | plan |
| 0041 | The days you kept — a quiet milestone the morning a run of consistent check-ins reaches 7, 30, or 100 | P2 | groomed | today |
| 0042 | The protocol, over time — browse every plan you have composed and diff any two of them | P2 | groomed | plan |
| 0043 | Why this isn't a chat box — put the anti-wrapper argument in front of the prospect, before the key | P2 | groomed | growth |
| 0044 | Same marker, different units — reconcile a draw reported in another unit into the canonical trend, with an honest receipt | P2 | groomed | labs |
| 0048 | The coach packet — a one-tap longitudinal export a functional-medicine practitioner can actually work from | P2 | groomed | settings |
| 0052 | Coverage gaps — a Labs-page view of the high-impact markers you haven't tested, with a "worth asking about" note for each | P2 | groomed | labs |
| 0053 | Habit history — a full check-in calendar grid on Progress showing every logged day per habit, like a contribution graph | P2 | groomed | progress |
| 0056 | What you kept and changed — a side-by-side diff of your friend's protocol against the one you composed, to share back | P2 | groomed | growth |
| 0059 | The marker deep-dive — tap any marker for its one-screen reference, your trend, and the plan actions targeting it | P2 | groomed | progress |
| 0022 | User-authored insight rules with citations — extend the engine the same way 0002 extended the markers | P3 | groomed | plan |
| 0031 | Draw day — when today is the day your blood is being drawn, the app should know it | P3 | groomed | today |
| 0061 | Keep what you've built — ask the browser to keep the almanac, and say plainly when it might not | P1 | proposed | privacy |
| 0062 | Restore on arrival — start a new phone from your backup file instead of from a blank intake form | P1 | proposed | onboarding |
| 0063 | The "normal" that isn't, as a card — save the report-card tally as a phone-shaped image, from your panel or from the no-key sandbox | P1 | proposed | growth |
| 0005 | Mobile-WebKit timing hardening — promote to gating CI check | P0 | shipped | infra |
| 0007 | First plan from intake alone (no labs required) | P0 | shipped | onboarding |
| 0001 | Auto-split panels by drawn date | P1 | shipped | labs |
| 0002 | User-extensible marker database | P1 | shipped | labs |
| 0003 | Single-meal swap with constraint preservation | P1 | shipped | meals |
| 0006 | Per-marker "Why is this a problem?" expansion | P1 | shipped | plan |
| 0008 | Weekly recap — "this week in your protocol" | P1 | shipped | today |
| 0009 | Side-by-side draw comparison with shared-marker deltas | P1 | shipped | progress |
| 0011 | Marker hero share card — one-marker, phone-shaped image for social | P1 | shipped | growth |
| 0012 | "Next-draw projection — what we'd expect to see if you tested today" | P1 | shipped | progress |
| 0014 | Sample tour before consent — let prospects see the artifact before trusting it | P1 | shipped | growth |
| 0015 | Quiet-day card on Today — a reason to open the app on a Wednesday | P1 | shipped | today |
| 0017 | Shareable protocol link — text a friend your actual protocol without a backend | P1 | shipped | growth |
| 0018 | Lapse-aware welcome-back surface — the re-engagement page for the user who came back after a long quiet | P1 | shipped | today |
| 0019 | What-if marker simulator — drag any value to see which insights would fire | P1 | shipped | plan |
| 0020 | Adopt-and-adapt — turn a friend's shared protocol into the seed of your own first plan | P1 | shipped | growth |
| 0021 | The hundred-day mark — a quarterly reflective surface for the user who actually stayed | P1 | shipped | progress |
| 0024 | Verify-before-commit — prove the BYOK key works before the user trusts it with their labs | P1 | shipped | onboarding |
| 0025 | The egress receipt — show exactly what leaves this device before a lab upload calls Claude | P1 | shipped | privacy |
| 0027 | Your almanac, in plain text — a readable Markdown export of the whole timeline | P1 | shipped | settings |
| 0028 | The draw is due — surface the retest cadence the plan already wrote, as a quiet countdown that brings you back | P1 | shipped | today |
| 0029 | What changed since last time — show the delta between this plan and the one it replaced | P1 | shipped | plan |
| 0032 | The marker moved — a dated receipt when a new draw lands a number where the protocol aimed it | P1 | shipped | progress |
| 0033 | The protocol on the fridge — a phone-shaped image of today's eat, avoid, and habits that lives on a home screen | P1 | shipped | growth |
| 0036 | The "normal" that isn't — a panel report card that counts how many markers sit below the optimum the lab called fine | P1 | shipped | labs |
| 0038 | The functional-range reference — let a prospect read the marker library, with both ranges, before they trust the app with a key | P1 | shipped | growth |
| 0040 | Try it with your numbers — a pre-key sandbox that scores a handful of typed markers against the functional optimum | P1 | shipped | growth |
| 0046 | Paste your results as text — the lowest-friction first panel, straight from the patient portal | P1 | shipped | labs |
| 0047 | The improvement card — a phone-shaped image of your most-improved marker, three months in, that carries the brand to a friend | P1 | shipped | growth |
| 0049 | Bring your sandbox numbers in — let the prospect who just scored their own markers carry them into a real first panel | P1 | shipped | onboarding |
| 0050 | Tell a friend — a native-share button on Plan that pre-composes a personalized recommendation with the top protocol action and the tour link | P1 | shipped | growth |
| 0051 | The pre-draw primer — Today surfaces a quiet contextual card 48 hours before the retest date, with marker-specific prep advice | P1 | shipped | today |
| 0054 | Put the draw on your calendar — a one-tap .ics export of the retest date the plan already wrote | P1 | shipped | today |
| 0055 | Paste your labs into the sandbox — score a snippet of raw report text against the functional optimum, no key, nothing saved | P1 | shipped | growth |
| 0004 | Apple Health import (CSV/XML, on-device) | P2 | shipped | infra |
| 0010 | Printable one-page protocol (on-device, share with doctor or friend) | P2 | shipped | plan |
| 0013 | Insight engine provenance — show every rule's evidence on the Plan page | P2 | shipped | plan |
| 0016 | Provenance appendix on the doctor PDF — auditable rule trail in the clinical hand-off | P2 | shipped | plan |
| 0045 | The record — one dated spine of every draw and every plan, paged back through like a journal | P2 | rejected | progress |

## Hand-off discipline

GTM never edits `src/`. Dev never invents acceptance criteria the ticket doesn't already have — if the ticket is unclear, the dev pushes back via the ticket's body, not by improvising.
