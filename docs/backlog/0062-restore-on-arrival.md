---
id: 0062
title: Restore on arrival — start a new phone from your backup file instead of from a blank intake form
status: proposed
priority: P1
area: onboarding
created: 2026-12-21
owner: gtm-innovation
---

## User story

As a user who just got a new phone, or whose browser cleared its storage, or who is moving from Safari to a home-screen install, I want the onboarding screen to offer "Restore from a backup file". I'd choose my `.almanac.json`, see a short summary of what's in it, paste my API key, and land on Today with my whole timeline back. Today I have to fill in a fake intake form just to reach Settings → Import, and that leaves a junk profile half-merged with my real one.

## Why now (four lenses)

### Product Owner

Restore exists, but in the wrong place. Settings → Import works only for someone who has already onboarded, which means a returning user on a fresh device has to make up a name, goals, diet, and a key before they can bring their real data back. `importAll(..., "merge")` then overwrites that profile, and the made-up step was wasted. The smallest useful fix is one link on the onboarding page, after consent. The restore flow it opens has three steps:
1. Pick the file.
2. Read a summary receipt (no writes yet).
3. Enter the key (verify optional, reusing 0024), then commit.

This removes the fake intake. It reuses `importAll` and the key-check component, so the only new code is the receipt and the routing.

### Stakeholder

A local-first product has two moments where users churn by default: switching devices and losing storage. Both end the same way, with a user holding a backup file and no good way back in. Making restore a first-class way to start protects the persistent-timeline moat at exactly those moments. It also makes the backup file (0060, 0061) worth something: a backup is only as good as the restore. No backend, no sync service, no new egress. The file goes from the user's hand into the user's browser. A synced competitor would need an account system to do this. Almanac needs a file picker.

### User (at 7am on the phone)

New phone. I open Almanac and accept the consent page as before. Onboarding shows the usual intake, and above it a single line: "Already keep an almanac? Restore from a backup file." I tap it and pick the file from iCloud Drive. A receipt: "Backup from Nov 30, 2026. Profile: Sam. 4 panels, Mar 2026 – Nov 2026. 6 plans. 213 check-ins. 2 custom markers." Below it, the key field: "Your backup does not carry your API key. Paste it to finish." I paste it and tap Restore. I'm on Today, my streak strip is filled in, and my ferritin line still has four points. That's three taps plus a paste.

### Growth

This is a retention ticket aimed at the device-switch moment. (Hypothesis: users who hit a blank intake form on a new phone mostly don't restore, because getting from that form to Settings → Import isn't something they'd guess. Putting restore at the front door turns a likely churn into a two-minute return. Untested, and we won't add remote analytics to test it.) The show-me moment is the receipt: "4 panels, 6 plans, 213 check-ins", restored from a file on their own phone with no account. For the persona that's a concrete demonstration of what local-first means, and it backs up the claim they make to friends that the data really is theirs.

## Acceptance criteria

Each box maps 1:1 to a Playwright test scenario. Backup fixtures live in `tests/fixtures/`.

- [ ] After consent, `#/onboarding` (with no profile) shows a text link "Already keep an almanac? Restore from a backup file." above the intake form. It doesn't render when a profile already exists (onboarding revisited via Settings). The consent gate is unchanged: before consent, `#/onboarding` still redirects to `#/welcome`, and there is no restore entry on the welcome page. Asserted for both states, plus the pre-consent redirect.
- [ ] Tapping the link opens a file chooser (`accept="application/json,.json"`). Picking a valid v2/v3/v4 backup renders a receipt **before anything is written**:
  - "Backup from <exportedAt date>."
  - "Profile: <ownerName>."
  - "<N> panels, <first drawnAt month> – <last drawnAt month>."
  - "<N> plans."
  - "<N> check-ins."
  - "<N> custom markers.", omitted when 0.

  Counts are singular/plural-correct. Asserted by picking a fixture and checking exact text, and by confirming IndexedDB is still empty (no profile, no panels) while the receipt shows.
- [ ] An invalid file (not JSON, unsupported `version`, or missing `panels`) shows an inline error card ("This file isn't an Almanac backup we can read.") and writes nothing. The intake form stays usable. Asserted with three bad fixtures.
- [ ] Under the receipt, the key field reuses the 0024 key-check markup, with the hint "Your backup does not carry your API key. Paste it to finish." Restore is disabled until the field is non-empty. Verify is optional, same as onboarding today. Asserted.
- [ ] Tapping Restore writes the backup via `importAll(data, "replace")`, sets the profile's `anthropicKey` to the pasted key (never to any key found in the file — legacy pre-0060 files' keys are discarded), and routes to `#/today`. Asserted by:
  - Today rendering the restored plan's habits and a streak strip that reflects the restored check-ins;
  - Progress showing the restored panels' trend;
  - IndexedDB showing the pasted key, with `sk-ant-LEGACY` (from a legacy fixture) appearing nowhere in IndexedDB or the DOM.
- [ ] A "Start fresh instead" link on the receipt discards the parsed file (nothing written) and returns to the normal intake form. Asserted.
- [ ] The restore path doesn't carry over or clear unrelated pre-consent state: a pending adopt seed (0020) or sandbox rows (0049) present during restore are left as they are, and the restore doesn't consume them. Asserted by seeding `almanac.adoptSeed` and confirming it survives a restore unchanged.
- [ ] Zero network: parsing, the receipt, and the restore write make **zero requests**. The only possible request on this screen is the optional key verify, which the user triggers and which goes to `api.anthropic.com` only. Asserted with the mock request log, with and without tapping verify.
- [ ] The key never appears in the DOM outside the password input, and never in the receipt. Asserted with a sentinel.
- [ ] Tour mode and shared-view never reach onboarding (existing gates), so restore doesn't appear there. Asserted.
- [ ] Renders on **chromium and mobile-webkit**. The file input is driven via `setInputFiles` on both. Link and buttons are ≥44×44 css px (`min-height: 45px`). The receipt wraps at 390 px.
- [ ] Schema migration: **no**.
- [ ] New `tests/e2e/restore-on-arrival.spec.ts` covers every bullet above.

## Out of scope

- Merging a backup into an existing almanac from onboarding. Onboarding restore is "replace into an empty device" only. Merge stays in Settings → Import, unchanged.
- Device-to-device transfer by QR code, WebRTC, or local network. That's new transport and new surface. The file is the transport.
- Restoring lab source blobs (PDFs/images). The backup doesn't include them today, and this doesn't change that.
- Restoring telemetry (`almanac.telemetry.v1`) or any `localStorage` UI state (dismissals, plan view mode). Those are per-device by design.
- Encrypted backups (see 0060's out-of-scope).

## Engineering notes

- `src/export/backup.ts` (new, or extend wherever 0061 puts `downloadBackup`) — `parseBackup(text): { ok: true; data: AlmanacExport; summary: BackupSummary } | { ok: false }` and `summarizeBackup(data): BackupSummary` (counts plus date range). Both pure. Validate `version ∈ {2,3,4}` and `Array.isArray(data.panels)`, matching `importAll`'s acceptance rule.
- `src/pages/onboarding.ts` — add the link (only when `existing` is undefined) and a restore sub-view in the same page (no new route). Reuse `keyCheckMarkup()` / `wireKeyCheck()` from `src/onboarding/key-check.ts`. On Restore: `await importAll(data, "replace")`, then `saveProfile({ ...data.profile!, anthropicKey: pastedKey })` (or a direct put that preserves `createdAt`), then `location.hash = "#/today"`. If `data.profile` is missing (a v2 backup can lack it), don't offer restore. Show "This backup has no profile; start fresh and import it from Settings." instead.
- `src/db.ts` — read-only reuse of `importAll`. If 0060 has shipped, `importAll` on an empty device writes `anthropicKey: ""`, and the follow-up `saveProfile` sets the pasted key. If 0060 hasn't shipped, the explicit override is still correct. Either order works.
- `src/main.ts` — no router change. Confirm the profile gate lets `#/today` through right after the restore write (the reload-after-write pattern from `composePlan` may be needed for WebKit determinism; see LESSONS 2026-05-19).
- `tests/fixtures/backup-v4.json`, `backup-legacy-with-key.json`, `backup-bad-*.json` — small, realistic fixtures (2–4 panels, 1–2 plans, a few dozen check-ins with **unique days**, per the `&day` index lesson).
- New deps: **no**. Egress: **no** (verify uses the existing allowed host). Schema: **no**.
- Voice: "Already keep an almanac? Restore from a backup file.", "Start fresh instead", "Restore". No "Welcome back!" exclamation.

## Implementation log

(Appended by the implementation-dev agent during execution.)
