---
id: 0061
title: Keep what you've built — ask the browser to keep the almanac, and say plainly when it might not
status: proposed
priority: P1
area: privacy
created: 2026-12-21
owner: gtm-innovation
---

## User story

As a user three months into a protocol, whose panels, plans, and check-ins all live in one browser's storage on my phone, I want Almanac to ask the browser to keep that storage, tell me plainly whether the browser agreed, and nudge me once in a while to save a backup file if it didn't. That way the record I've been building doesn't disappear because I went on holiday for ten days or my phone ran low on space.

## Why now (four lenses)

### Product Owner

Every feature on this backlog assumes the IndexedDB database is still there tomorrow. Browsers don't promise that. WebKit's tracking-prevention policy deletes "all cookies created in JavaScript and all other script-writeable storage", including IndexedDB, "after 7 days of no user interaction with the website", and it exempts only the first-party domain of home-screen web apps ([WebKit, Tracking Prevention](https://webkit.org/tracking-prevention/)). WebKit's storage policy also evicts origins under storage pressure in least-recently-used order, and grants `navigator.storage.persist()` "based on heuristics like whether the website is opened as a Home Screen Web App" ([WebKit, Updates to Storage Policy](https://webkit.org/blog/14403/updates-to-storage-policy/)). Today the app never asks to persist, never says whether it's at risk, and never records when the user last made a backup. The smallest useful unit has three parts:
- one `persist()` request at the first moment there's something worth keeping;
- one honest status line in Settings;
- one quiet Today card when data is at risk and no recent backup exists. The card does the export in one tap.

### Stakeholder

The persistent timeline is the moat, and silent eviction is the one way it can disappear without the user choosing to leave. A user who loses three months of check-ins to a browser policy won't rebuild them. They churn, and they tell people the app "lost everything", which a local-first product can't afford. Adding a backend is ruled out. The local-first answer is to make the storage contract visible and make the backup file normal. This ticket does both without a network call. It depends on 0060 (the backup file must not carry the key) because it actively encourages backups; if 0060 hasn't shipped, this one waits.

### User (at 7am on the phone)

Most mornings, nothing new. The card only appears when it matters: "Your almanac lives only in this browser, and this browser hasn't agreed to keep it. Save a backup file — one tap." One button, the same file Settings already makes. After I tap it, the card goes away for a month. In Settings, a section called "Where your almanac lives" has two lines: whether the browser agreed to keep it, and when I last saved a backup. No settings to tune, no jargon.

### Growth

This is about retention, and specifically about not losing users to a bug that isn't ours. (Hypothesis: on mobile Safari, a meaningful share of users who go quiet for more than a week come back to an empty app, and that experience produces the most damaging word of mouth a local-first app can get. We can't measure it without remote analytics, which we won't add, so this is a plausible failure mode to remove, not a measured rate.) The show-me moment is small but real. The persona already cares about where their data lives, and an app that says plainly "this browser hasn't agreed to keep your data, here's a file" is behaving the way they want local-first software to behave.

## Acceptance criteria

Each box maps 1:1 to a Playwright test scenario. `navigator.storage.persist` / `persisted` are stubbed with `page.addInitScript` in every test, so results are deterministic per project.

- [ ] `src/storage/keep.ts` (new) exports `requestKeepOnce(): Promise<"granted" | "denied" | "unsupported">`. It calls `navigator.storage.persist()` at most once per device: it records the attempt in `localStorage["almanac.keep.requested"]` and never calls again once that's set. It returns `"unsupported"` when the API is missing. Asserted with a stub that counts calls: after two qualifying writes, the call count is 1.
- [ ] `requestKeepOnce()` runs after the **first panel is saved** (upload, paste-as-text, or manual) and after the **first plan is composed**, whichever comes first. It never runs on page load, in tour mode, or in shared-view mode. Asserted by stub call counts: 0 after onboarding alone, 1 after the first manual panel, still 1 after a compose, and 0 in tour/shared-view.
- [ ] Settings renders a "Where your almanac lives" section with a status line driven by `navigator.storage.persisted()`:
  - granted: "This browser has agreed to keep your almanac."
  - not granted: "This browser may clear your almanac if space runs low or you stay away for a while. Keep a backup file."
  - unsupported: the not-granted line.

  Asserted for all three stub states.
- [ ] The same section shows "Last backup file: <Mon D, YYYY>", read from `localStorage["almanac.lastBackupAt"]`, or "No backup file saved from this device yet." when that key is absent. Tapping the existing JSON Export button sets `almanac.lastBackupAt` to now. The Markdown export does **not** set it, because Markdown can't be imported. Asserted by exporting and confirming the line updates without a reload.
- [ ] Today renders a "Keep a copy" card only when **all** of these hold:
  - (a) at least one panel exists;
  - (b) `persisted()` is not `true`;
  - (c) there's no `almanac.lastBackupAt`, OR it's older than 30 days AND the newest panel, plan, or check-in was written after it;
  - (d) the card isn't dismissed (`almanac.keep.dismissedUntil` is in the past or absent).

  Asserted by a matrix: each condition false on its own hides the card, and all true shows it.
- [ ] The card's single button runs the same export as Settings (shared function, not a copy), downloads the `.almanac.json`, sets `almanac.lastBackupAt`, and hides the card. A "Not now" text button sets `almanac.keep.dismissedUntil` to now + 30 days and hides the card. Asserted for both paths, including the reload.
- [ ] Copy: eyebrow "Keep a copy"; body "Your almanac lives only in this browser, and this browser hasn't agreed to keep it. Save a backup file — it holds every panel, plan, and check-in, and not your API key." Buttons "Save a backup file" / "Not now". Asserted by exact text.
- [ ] The card sits below the existing Today adaptive cards (recap, quiet-day, welcome-back, retest, pre-draw) and above nothing it would displace. If any of those cards is showing, the Keep card still renders, but last. Asserted with a seeded recap Sunday plus the Keep conditions.
- [ ] Zero network: the stubs, the status, the card, and the export make **zero requests** (no Anthropic call, no new host). Privacy E2E still passes.
- [ ] Tour and shared-view: no Keep card, no Settings section reachable (both gated), no `persist()` call. Asserted.
- [ ] Renders on **chromium and mobile-webkit**. Buttons are ≥44×44 css px (`box-sizing: border-box; min-height: 45px`, per the 0017 sub-pixel lesson). The card wraps at 390 px.
- [ ] Schema migration: **no**. All state is three `localStorage` keys: `almanac.keep.requested`, `almanac.lastBackupAt`, `almanac.keep.dismissedUntil`.
- [ ] New `tests/e2e/keep-storage.spec.ts` covers every bullet above.

## Out of scope

- A service worker, web-app manifest, or "install to home screen" prompt. Installing exempts the origin from WebKit's 7-day cap, but on iOS a home-screen app's storage is isolated from Safari's ([WebKit, Tracking Prevention](https://webkit.org/tracking-prevention/)), so installing *moves the user to an empty database*. That needs a restore path (0062) and its own ticket.
- Automatic backups to any cloud (iCloud, Drive, Dropbox). That would mean an OAuth integration and new egress. No.
- Writing the backup to a user-chosen folder via the File System Access API. Not available on iOS Safari; a later enhancement for desktop at most.
- Any notification, badge, or email reminder. The card only shows when the user opens the app.
- Changing the backup's contents (0060 owns the key stripping).

## Engineering notes

- `src/storage/keep.ts` (new) — `requestKeepOnce()`, `keepStatus(): Promise<"granted" | "not-granted" | "unsupported">`, `lastBackupAt(): number | null`, `markBackedUp(now)`, `shouldShowKeepCard({ hasPanel, persisted, lastBackupAt, newestWriteAt, dismissedUntil, now }): boolean`. Keep `shouldShowKeepCard` a pure function so the matrix test is cheap.
- `src/pages/settings.ts` — extract the existing JSON export click handler into a shared `downloadBackup()` (e.g. in `src/storage/keep.ts` or `src/export/backup.ts`) that also calls `markBackedUp(Date.now())`. Settings and Today both call it. Add the "Where your almanac lives" section above Backup & restore.
- `src/pages/today.ts` — compute `newestWriteAt` from `max(latest panel createdAt, latest plan generatedAt, latest check-in createdAt)` using the existing `allPanels()` / `latestPlan()` / `recentCheckIns(1)` reads (the page already loads most of these). Render the card last in the adaptive region.
- `src/pages/labs.ts` and `src/pages/plan.ts` — call `requestKeepOnce()` (fire-and-forget, errors swallowed) after a successful `addPanel` and after a successful `savePlan`. Skip when `isTour() || isSharedView()`.
- `tests/helpers/flows.ts` — add `stubStorage(page, { persist: boolean | "missing", persisted: boolean })` via `addInitScript`, which overrides `navigator.storage.persist`/`persisted` and counts `persist` calls on `window.__keepCalls`.
- New deps: **no**. Egress: **no**. Schema: **no**.
- Ordering: ship after 0060. If 0060 is not `shipped` when this is picked up, pick 0060 first.
- Voice: "Keep a copy", "Where your almanac lives". No alarm language ("Warning!", "at risk of data loss"). The facts are worrying enough on their own; say them flatly.

## Implementation log

(Appended by the implementation-dev agent during execution.)
