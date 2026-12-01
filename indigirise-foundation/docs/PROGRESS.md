# Development Progress Tracker

Legend: ✅ done · 🟡 in progress · ⬜ not started · ⛔ blocked / awaiting approval

_Last updated: 2026-12-01_

## Phase 0: Assessment

| ID | Task | Owner | Status | Notes |
|---|---|---|---|---|
| A1 | Inspect repository and environment | Eng | ✅ | Cloud container only. The workstation still needs checking (ASSESSMENT §1.3). |
| A2 | Verify tools | Eng | ✅ | Node 22.23, npm 10.9, git, gh OK |
| A3 | Identify missing dependencies | Eng | ✅ | ASSESSMENT §2, §6 |
| A4 | Recommend architecture | Eng | ✅ | ASSESSMENT §4 |
| A5 | CLAUDE.md | Eng | ✅ | |
| A6 | Roadmap | Eng | ✅ | |
| A7 | Progress tracker | Eng | ✅ | this file |
| A8 | Security plan | Eng | ✅ | |
| A9 | Pilot MVP definition | Eng | ✅ | |
| A10 | Risks and blockers | Eng | ✅ | ASSESSMENT §5 |
| A11 | Implementation sequence | Eng | ✅ | ASSESSMENT §7 |
| A12 | **Founder review and approval** | Founders | ⛔ | Gates all steps below |

## Founder actions (critical path)

| ID | Action | Status |
|---|---|---|
| F1 | Decide the repository: give the session access to `indigirise-core`, or build here and move later | ⛔ |
| F2 | Rotate the exposed IPE Fernet key, and decide on purging history / making the repo private | ⛔ |
| F3 | Create a free **staging** Discord server and invite the bot | ⬜ |
| F4 | Put the bot token and guild IDs into a local `.env` yourselves (never in chat) | ⬜ |
| F5 | Confirm bot permissions and role position (SECURITY §3), and whether the server has Community enabled | ⬜ |
| F6 | Content: onboarding text, guidelines, privacy/consent notice | ⬜ |
| F7 | Content: daily missions for the first 5–10 days | ⬜ |
| F8 | Content: first training module + resources | ⬜ |
| F9 | Facilitator accounts + live-session schedule | ⬜ |
| F10 | Run the workstation verification commands (ASSESSMENT §1.3) | ⬜ |

## Phases 1–3: Build (after approval)

| ID | Task | Status |
|---|---|---|
| B1 | Scaffold (package.json, tsconfig, Biome, Vitest, env schema, logger) | ⬜ |
| B2 | Campus config schema + shared roles + permission presets | ⬜ |
| B3 | `life-skills` campus YAML | ⬜ |
| B4 | Planner (desired → diff → plan) + tests | ⬜ |
| B5 | Discord inventory + `plan` (read-only) on staging | ⬜ |
| B6 | Executor + `apply` (idempotent, never-delete) on staging | ⬜ |
| B7 | `/checkin` (private modal, ephemeral) | ⬜ |
| B8 | `/mission` + daily scheduler | ⬜ |
| B9 | `/progress` (count + streak) | ⬜ |
| B10 | Onboarding gate → student role | ⬜ |
| B11 | Staging rehearsal with facilitators | ⬜ |
| B12 | Production plan review → apply → smoke test | ⬜ |
| B13 | Pilot go/no-go checklist (MVP-PILOT §4) | ⬜ |

## Pilot issues

_(log here during the pilot)_

## Decisions log

| Date | Decision | By |
|---|---|---|
| 2026-12-01 | Docs placed in `indigirise-foundation/` on the session branch because `indigirise-core` isn't reachable | Eng (pending ratification) |
