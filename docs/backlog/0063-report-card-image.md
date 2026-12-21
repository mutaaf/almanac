---
id: 0063
title: The "normal" that isn't, as a card — save the report-card tally as a phone-shaped image, from your panel or from the no-key sandbox
status: proposed
priority: P1
area: growth
created: 2026-12-21
owner: gtm-innovation
---

## User story

As someone who was told "everything looks normal" and just saw Almanac say "Of 24 markers, 9 are optimal. 11 sit inside the lab's normal range but below the functional optimum.", I want to save that tally as a clean, phone-shaped image (counts only, no values, no names) and send it to the friend who has the same complaint. That way the one sentence that changed how I read my own labs reaches them, without me having to explain functional ranges by text message.

## Why now (four lenses)

### Product Owner

The report card (0036) is already computed in two places: on the post-extraction review screen (`#/labs?id=N`) and in the no-key sandbox (`#/try`, 0040/0055). Its sentence is the most quotable line the product produces, and today the only way to share it is a raw screenshot of a cluttered screen that also shows every value. The smallest useful addition is a "Save as image" button under the tally on both surfaces. It renders a 1080×1920 PNG with:
- the Almanac wordmark;
- "Against the optimum";
- the sentence from `reportCardSentence()`;
- three count blocks (optimal / below the optimum / outside the lab range);
- the draw month (labs) or "From my own numbers" (sandbox);
- one footnote line.

The PNG goes through the existing `shareOrDownload()` path. Values and marker names never go on the card. This is a third layout on the canvas mechanism 0011 and 0047 already proved.

### Stakeholder

This turns the functional-range database, which is the core of the product's argument, into something people pass around. The card's claim ("normal is not optimal, and here's my count") can only come from a curated functional range applied to the user's own panel. A chat box will describe the idea but won't give a stable, reproducible count against a fixed range table. The sandbox placement matters most: a prospect who has never pasted a key can type or paste five numbers, get a tally, and send the image on. That's the acquisition loop with no key, no consent, no account, and no network call at any step. The privacy design is in the content: counts only, so a user can post it publicly without disclosing a single lab value.

### User (at 7am on the phone)

I've just uploaded my panel and the tally is at the top. Under it: "Save as image." One tap brings up the share sheet with a cream card that says, in large serif type, "11 of my 24 markers sit inside the lab's normal range but below the functional optimum." I send it to my sister, who has been told the same thing about her thyroid for years. No crop, no redaction, no worrying about whether my ferritin value is visible, because it isn't on the card. On the sandbox, it's the same tap, before I've even set anything up.

### Growth

This is the acquisition artifact for the founding complaint. 0036's own Growth lens called the tally "the most screenshot-worthy single line the product can produce". This ticket makes it shareable instead of leaving it as a screenshot. (Hypothesis: a counts-only image gets shared more than a marker-value card (0011), because it's safe to post publicly and because the claim generalizes: the recipient reads it and wonders what their own count would be. It's untested, and it stays untested because we don't run remote analytics.) The show-me moment is the card itself. The friend's natural next step is "where do I get mine?", and the answer, the sandbox, needs no key, so the path from seeing the image to having their own count is as short as it can be in a no-backend product. Consistent with 0011/0047, the card carries the wordmark but no URL and no QR code: we don't track, and the wordmark is enough to search.

## Acceptance criteria

Each box maps 1:1 to a Playwright test scenario.

- [ ] `src/labs/report-card-image.ts` (new) exports `composeReportCardImageText(card: ReportCard, context: { kind: "panel"; drawnAt: Day } | { kind: "sandbox" }): ReportCardImageText` (pure) and `renderReportCardImage(text): Promise<Blob>` (canvas 2D, 1080×1920, editorial palette, awaits `document.fonts.ready`, mirroring 0047's tokens). The headline is a first-person rewrite of the tally: "<suboptimal> of my <total> markers sit inside the lab's normal range but below the functional optimum." When `suboptimal` is 0, it's "<optimal> of my <total> markers are optimal." The sub-line is "Drawn <Mon YYYY>" for panels, "From my own numbers" for the sandbox. The footnote is "Functional ranges from the Almanac reference. Not medical advice." Asserted by unit-style tests over the pure composer for suboptimal > 0, suboptimal = 0, and both contexts.
- [ ] The composed text contains **only** counts, the month, and fixed copy. No marker name, no value, no unit, no profile field, no key. Asserted by composing from a panel whose results include distinctive names and values (e.g. "Ferritin" 28) and confirming none of those strings, nor the seeded sentinel key, appear in any field of the composed text.
- [ ] On `#/labs?id=N`, a "Save as image" button renders under the existing report card whenever the card itself renders. Tapping it calls `shareOrDownload(blob, filename)`; in Playwright (no `navigator.canShare`), a download fires with filename `almanac-against-the-optimum-<YYYY-MM-DD>.png`. Asserted by capturing the download and confirming a non-empty PNG (magic bytes `89 50 4E 47`).
- [ ] On `#/try`, the same button renders under the sandbox tally whenever the tally renders (two or more scored markers), and produces the sandbox variant with filename `almanac-against-the-optimum.png`. Asserted pre-consent: a fresh context that has never acknowledged consent reaches `#/try`, scores markers, saves the image, and has written nothing to IndexedDB.
- [ ] When the report card doesn't render (zero classifiable markers), the button doesn't render either. The review screen and the sandbox are otherwise unchanged. Asserted.
- [ ] Zero network: composing, rendering, and saving make **zero requests**, including in the pre-consent sandbox. The Anthropic mock records nothing. Privacy E2E still passes with no new hosts.
- [ ] Tour mode (0014): the button works against the tour fixture's first panel (the tour shows the wedge, so the prospect gets the artifact). Shared-view (0017): no panel detail, so no button. Asserted.
- [ ] The existing report-card chips (tap-to-scroll, 0036) and the sandbox handoff (0049) are unchanged. Asserted by re-running one chip-scroll and one handoff step in the new spec.
- [ ] Renders on **chromium and mobile-webkit**. The button is ≥44×44 css px (`box-sizing: border-box; min-height: 45px`). On mobile-webkit, if the download event can't be captured, assert via an exported `__lastReportCardBlobSize` test hook or the pure composer, and state per project which path is asserted (mirroring how 0047's spec handled it).
- [ ] Schema migration: **no**.
- [ ] New `tests/e2e/report-card-image.spec.ts` covers every bullet above.

## Out of scope

- An opt-in "include marker names" or "include values" toggle. v1 is counts-only by design, because that's what makes it safe to post publicly. A named variant is a separate decision.
- A URL, QR code, referral token, or any tracking parameter on the card. That's consistent with 0011/0047, and the egress contract rules it out anyway.
- A report-card image in the doctor PDF (0010), Markdown export (0027), or coach packet (0048).
- Showing the report card on Today or Progress. That's 0036's deferred follow-up, not this ticket.
- Changing `computeReportCard()` or `reportCardSentence()`. The image consumes them read-only.

## Engineering notes

- `src/labs/report-card-image.ts` (new) — composer and renderer. Mirror the `PALETTE` / font constants the way `src/progress/improvement-card.ts` does (they're module-private in 0011's file). Import `shareOrDownload` from `src/share/marker-card.ts`. Don't write a second download path.
- `src/pages/labs.ts` — the report card renders around line 745 (`<section class="report-card">`). Add the button inside that section and wire it with the panel's `drawnAt`.
- `src/pages/try.ts` — the sandbox tally renders in its own `report-card` section (around line 231). Add the same button, sandbox context. `try.ts` must stay free of any import that pulls in the Anthropic SDK (see LESSONS 2026-05-23). `report-card-image.ts` imports only `report-card.ts`, `marker-card.ts`'s `shareOrDownload`, and types. `marker-card.ts` imports only types at groom time (checked 2026-12-21), so importing `shareOrDownload` keeps the sandbox SDK-free. Keep it that way.
- `src/styles.css` — `.report-card__save` reusing the ghost-button idiom. No new colors.
- `tests/e2e/report-card-image.spec.ts` (new). Reuse `seedPanel` for the labs path and the sandbox typing/paste helpers from the 0040/0055 specs for `#/try`.
- New deps: **no**. Egress: **no**. Schema: **no**.
- Voice: button "Save as image". The card copy is as specified. No "Check out my results!", no exclamation, no emoji.

## Implementation log

(Appended by the implementation-dev agent during execution.)
