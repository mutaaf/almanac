---
id: 0060
title: The backup file never carries your key — strip the Anthropic key from the .almanac.json export, keep the device's key on import
status: groomed
priority: P0
area: privacy
created: 2026-12-21
owner: gtm-innovation
---

## User story

As a user who taps "Export the almanac" in Settings and then drops the `.almanac.json` into iCloud Drive, emails it to myself, or AirDrops it to a new laptop, I want that file to contain my panels, plans, and check-ins but **not** my Anthropic API key, so that a backup I am encouraged to make and move around can never become the way someone else spends money on my key.

## Why now (four lenses)

### Product Owner

This is a defect, not a feature. `exportAll()` in `src/db.ts` returns the whole `profile` row, and `settings.ts` writes it with `JSON.stringify` straight into the download, so `profile.anthropicKey` ends up in the backup file in plain text. AGENTS.md non-negotiable #3 says the key is never "persisted anywhere outside the user's own browser", and a file in Downloads, iCloud Drive, or an email attachment is outside the browser. The fix is small. The export writes `anthropicKey: ""`. Import never overwrites a key already on the device with an empty or file-borne one. Settings tells the user, in one sentence, what the file holds and what it doesn't. Nothing else about backup and restore changes.

### Stakeholder

Local-first privacy is the moat, and "we never hold your key" is the line a prospect is most likely to repeat to a friend. A key that leaks through our own backup file would undercut that claim. It also blocks the next two tickets: 0061 (asking the user to keep a backup file) and 0062 (restoring from one on a new phone) would both increase how many key-bearing files exist if this isn't fixed first. Shipping this makes the backup file safe to promote.

### User (at 7am on the phone)

Nothing changes in the tap count. Settings → Backup & restore still has one Export button, and it still downloads one file. Under it, a line in the quiet register says: "The backup holds every panel, plan, and check-in. It does not hold your API key. On a new device you'll paste the key again." When I import that file back on this phone, my key is still there and compose still works, with no re-entry.

### Growth

There's no screenshot moment here. This is trust maintenance. The growth case is defensive: the first public "this app put my API key in a JSON file" post would cost more prospects than any card earns. It also gives the privacy story one more specific, checkable claim: "even the backup file doesn't have your key". The technical persona can verify that by opening the file, which makes it the kind of claim they'll repeat.

## Acceptance criteria

Each box maps 1:1 to a Playwright test scenario.

- [ ] Exporting from Settings (`#export`) with a sentinel key on the profile (e.g. `sk-ant-SENTINEL-0060`) downloads a `.almanac.json` whose **raw text** does not contain the sentinel anywhere. `profile.anthropicKey` in the parsed file is `""`. Every other profile field (name, sex, birth date, goals, conditions, diet, model, household size) is present and unchanged. Asserted by capturing the download, reading it as text, and checking both.
- [ ] The readable Markdown export (0027, `#export-md`) is re-asserted in the same spec: the sentinel is absent from the downloaded `.md`. This is a regression guard, since the file already excludes the key today.
- [ ] Importing a key-less backup (`anthropicKey: ""`) through Settings → Import on a device whose profile has a key leaves the on-device key unchanged. Asserted by import, reload, then reading the profile from IndexedDB and confirming the sentinel key is still present, and that a plan compose afterwards reaches the mocked `api.anthropic.com` with that key in the `x-api-key` header.
- [ ] Importing a **legacy** backup that still carries a key (any pre-0060 file) on a device that already has a key also leaves the on-device key unchanged. The file's key is ignored. Asserted with a fixture backup carrying a different key (`sk-ant-LEGACY`) and confirming the device key wins and `sk-ant-LEGACY` is never written to IndexedDB.
- [ ] All other imported profile fields still overwrite the device's on import. Name, goals, conditions, diet, and the rest follow the existing "imported profile wins" behavior. Only `anthropicKey` is held back. Asserted by importing a backup with a different `ownerName` and confirming it took.
- [ ] Settings → Backup & restore shows the line: "The backup holds every panel, plan, and check-in. It does not hold your API key. On a new device you'll paste the key again." Asserted by exact text.
- [ ] The export → wipe → import round trip on the same device still restores every panel, plan, meal plan, check-in, and user marker. This is the existing `settings.spec.ts` round-trip, extended. Because the wipe also clears the key, the post-import state has an empty key, and the next Claude-calling action shows an inline error card ("No API key on this device. Add it in Settings.") with a link to `#/settings` and **zero** requests to `api.anthropic.com`. It must not throw an unhandled auth error. Asserted by tapping compose after the round trip.
- [ ] Privacy E2E (`tests/e2e/privacy.spec.ts`) gains an assertion: with a sentinel key seeded, neither download (JSON or Markdown) contains the sentinel. No new hostnames.
- [ ] Works on **chromium and mobile-webkit**. Download capture works on both projects via Playwright's `download` event. If WebKit can't capture the download, the spec asserts the serialized string the handler would write, through an exported pure `serializeBackup(data)` helper, and says which path each project takes.

## Out of scope

- Encrypting the backup file with a passphrase. It's a reasonable future ticket, but it adds a crypto UX (and a forgotten-passphrase failure mode) that this defect fix doesn't need.
- Changing what else the backup contains (lab source blobs stay excluded; telemetry stays excluded).
- Bumping `AlmanacExport.version`. The shape is unchanged; only a value is blanked. `importAll` keeps accepting v2/v3/v4.
- Any UI to "export my key" separately. The key lives in IndexedDB and in the user's Anthropic console. That's two places, and enough.
- Retroactively finding or deleting backup files the user already made. The Settings line is the disclosure; we can't reach files outside the browser, and we shouldn't try.

## Engineering notes

- `src/db.ts` — in `exportAll()`, return `profile: { ...profile, anthropicKey: "" }` when a profile exists. Do this in `exportAll` itself, not just the Settings click handler, so the 0027 Markdown path, 0048 coach packet, or any future caller can't re-introduce the key. In `importAll()`, inside the existing transaction, read the current profile first. If it exists, `put({ ...data.profile, anthropicKey: current.anthropicKey })`. If none exists, `put({ ...data.profile, anthropicKey: "" })` (0062 collects the key on that path).
- `src/pages/settings.ts` — add the disclosure line under the Backup & restore buttons. Optionally extract `serializeBackup(data): string` (`JSON.stringify(data, null, 2)`) so WebKit can assert the string. No other UI changes.
- `src/pages/plan.ts` / `src/claude.ts` — make sure an empty `profile.anthropicKey` produces the inline "No API key on this device" error card *before* any SDK call (guard at the call sites that build the client, or in the client factory). Reuse `errorCard()` from `src/ui.ts`.
- `tests/e2e/backup-key.spec.ts` (new) — every bullet above. Use `tests/fixtures/` for a legacy key-bearing backup fixture (`backup-legacy-with-key.json`).
- `tests/e2e/settings.spec.ts` — extend the existing export/import round-trip as described; do not weaken its existing assertions.
- `tests/e2e/privacy.spec.ts` — the sentinel-in-downloads assertion.
- New deps: **no**. Schema migration: **no**. Egress allow-list change: **no**.
- Voice: the Settings line and the error card are the only copy. Declarative, no exclamation.
- Why P0, groomed in the same pass it was written: it's a live breach of AGENTS.md non-negotiable #3 (found in the 2026-12-21 groom by reading `exportAll()`), it's small, and two new tickets (0061, 0062) depend on it.

## Implementation log

(Appended by the implementation-dev agent during execution.)
