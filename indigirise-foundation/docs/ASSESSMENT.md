# Foundational Engineering Assessment

**Date:** Tuesday, December 1, 2026
**Pilot target:** Thursday, December 3, 2026 (≈ 2 working days)
**Status:** Awaiting founder review. No dependencies installed, no Discord connection
made, nothing pushed.

---

## 1. Repository and environment inspection

### 1.1 What was actually inspected

The session ran in a **cloud container**, not on the founders' Windows workstation.
The only repository attached was `DEL-CAP1007/ipe-ai-terminalv1`.
**`indigirise/indigirise-core` is not reachable from this session.**

| Item | Finding |
|---|---|
| Repository | `ipe-ai-terminalv1`, an unrelated **Python** project ("IPE AI Terminal": OpenAI + Notion CLI, auth/RBAC/secrets modules). It has no Node project and no Discord code. |
| Visibility | **Public** on GitHub. |
| Committed secret | `ipe_secret_key.env` (a Fernet encryption key, `IPE_SECRET_ENC_KEY`) is tracked and has been in history since commit `80a0294`. See §5, risk R1. |
| Hygiene | 205 of 374 tracked files are macOS `._*` AppleDouble files (copied from an external T7 drive). They're harmless but noisy. |
| IndigiRise code | None exists yet. |

**Decision made here:** the IndigiRise docs are in `indigirise-foundation/` on branch
`claude/indigirise-foundation-assessment-dj97vi`, so the IPE project's root files stay
untouched. The folder is meant to be copied as the root of `indigirise-core`.

### 1.2 Tools verified in the cloud container

| Tool | Version | Status |
|---|---|---|
| Node.js | 22.23.5 | OK, LTS and supported by discord.js (needs ≥ 18) |
| npm | 10.9.9 | OK |
| git | 2.43.0 | OK |
| GitHub CLI | 2.89.0 | OK |
| TypeScript (global) | 6.0.2 | Present. The project will pin its own version locally. |
| pnpm / yarn / docker / python3 | present | Not needed |
| npm registry | reachable | discord.js 14.28.1, vitest 5.1.2 and zod 4.6.7 are available |

### 1.3 Still to verify on the Windows workstation

Run these in PowerShell and paste the output. They contain no secrets.

```powershell
node --version; npm --version; git --version; gh --version
node -e "require('node:sqlite'); console.log('node:sqlite OK')"
gh auth status
git -C <path-to>\indigirise-core status
```

`node:sqlite` loads without a flag on Node ≥ 22.13. If it fails, the pilot uses a JSON-file
store behind the same interface, so it doesn't block anything.

## 2. Missing dependencies and inputs

**Software** (approved list in §6, nothing installed yet): there's no `package.json`,
TypeScript config, linter, test runner or discord.js.

**Access and configuration**

1. Session access to `indigirise/indigirise-core` (Claude GitHub App on the `indigirise`
   org), or a decision to keep working here temporarily.
2. Discord bot token and guild IDs. These go only into a local `.env`, entered by a
   founder. **Never paste them into chat.**
3. A separate **staging** Discord server (free) for first runs.
4. Bot permissions and role position confirmed in the server (see SECURITY.md §3).
5. An inventory of what already exists in the IndigiRise server. The first `plan` run
   produces this read-only.

**Content (founder-owned, on the critical path)**

6. Welcome/onboarding text, community guidelines, and the pilot consent and privacy notice.
7. Daily missions for the pilot's first 5–10 days.
8. The first training module(s) and resources (links or files).
9. Facilitator names/accounts and the live-session schedule.

## 3. Recommended stack

**Node.js 22 + TypeScript (strict) + discord.js v14. Recommended.**

- discord.js is the most mature and widely documented Discord library. It handles rate
  limits, sharding and the full slash-command, modal and permission API.
- TypeScript catches config and permission mistakes at compile time. This matters because
  the main risk here is mis-configured permissions.
- Every part also works off Discord. Node/TS carries straight over to a future web API
  and dashboard, so there's no language switch at migration time.
- A minimal dependency set means low cost and few supply-chain surfaces.

Alternatives considered: Python with discord.py is viable, and the founders have Python
history. However, the brief names Node/TS, and a single TypeScript stack for the bot plus a
future web app is simpler. No-code bot services (Carl-bot, etc.) are fast but not
repeatable, not version-controlled, often paid, and their data handling conflicts with
sovereignty goals.

## 4. Recommended repository architecture

```
indigirise-core/
├── CLAUDE.md                     # permanent project instructions
├── README.md
├── .env.example                  # variable names only
├── package.json / tsconfig.json / biome.json / vitest.config.ts
├── campuses/                     # DECLARATIVE CONFIG (data, not code)
│   ├── _shared/
│   │   ├── roles.yaml            # HQ-wide roles: Founder, Admin, Facilitator, Student, Alumni
│   │   └── permission-presets.yaml  # read-only, discussion, announcements, staff-only …
│   ├── hq/campus.yaml
│   ├── life-skills/campus.yaml
│   └── business-accelerator/campus.yaml   # Phase 4, reuses the same schema
├── content/                      # founder/facilitator-owned copy
│   └── life-skills/
│       ├── onboarding.md
│       ├── guidelines.md
│       └── missions/2026-12-03.md …
├── src/
│   ├── config/                   # env + campus config loading, zod schemas
│   ├── domain/                   # Campus, Space, Role, PermissionPreset, Mission, CheckIn
│   │                             # (NO discord.js imports)
│   ├── provisioning/
│   │   ├── desired-state.ts      # config → desired model
│   │   ├── diff.ts               # desired vs actual → plan (create/update/unmanaged)
│   │   └── executor.ts           # applies a plan through a PlatformAdapter interface
│   ├── adapters/
│   │   └── discord/              # the ONLY place discord.js is imported
│   │       ├── client.ts
│   │       ├── inventory.ts      # read actual state
│   │       ├── provisioner.ts    # implements PlatformAdapter
│   │       └── permissions.ts    # preset → Discord permission overwrites
│   ├── bot/
│   │   ├── commands/             # /checkin, /mission, /progress, /help
│   │   ├── events/
│   │   └── scheduler.ts          # daily mission post
│   ├── services/                 # checkins, missions, progress (platform-agnostic)
│   ├── storage/                  # repository interfaces + sqlite/json implementations
│   ├── cli/                      # `plan`, `apply`, `deploy-commands`
│   └── lib/                      # logger (redacting), errors
├── tests/                        # unit tests (fakes for adapters)
└── docs/
    ├── ROADMAP.md  PROGRESS.md  SECURITY.md  MVP-PILOT.md  ASSESSMENT.md
    └── decisions/                # ADRs
```

**Why it's shaped this way**

- **Campus creation engine = config + planner + adapter.** A new campus is a new YAML
  file. The Business Accelerator reuses everything.
- **Platform adapter boundary.** When IndigiRise moves to its own platform, `domain`,
  `services`, `provisioning` and `storage` carry over unchanged. Only a new adapter is
  written.
- **Terraform-style plan/apply** gives dry-run previews, idempotency (stable keys mapped to
  Discord IDs) and a safe "report but never delete" policy for unmanaged resources.

Example campus config (illustrative):

```yaml
key: life-skills
name: Life Skills Campus
access_role: life-skills-student
categories:
  - key: start-here
    name: "🌱 Start Here"
    channels:
      - { key: welcome, name: welcome, type: text, preset: read-only }
      - { key: guidelines, name: guidelines, type: text, preset: read-only }
  - key: learn
    name: "📚 Learn"
    channels:
      - { key: announcements, name: announcements, type: announcement, preset: staff-post }
      - { key: training, name: training, type: text, preset: read-only }
      - { key: resources, name: resources, type: text, preset: read-only }
      - { key: live-room, name: Live Training, type: stage, preset: live-room }
  - key: grow
    name: "🔥 Daily Growth"
    channels:
      - { key: daily-missions, name: daily-missions, type: text, preset: read-only }
      - { key: check-ins, name: check-ins, type: text, preset: bot-commands }
      - { key: victories, name: victories, type: text, preset: discussion }
  - key: community
    name: "🤝 Community"
    channels:
      - { key: discussion, name: discussion, type: text, preset: discussion }
      - { key: facilitator-support, name: ask-a-facilitator, type: forum, preset: discussion }
  - key: staff
    name: "🛡 Facilitators"
    channels:
      - { key: staff-room, name: facilitator-room, type: text, preset: staff-only }
```

## 5. Technical risks, dependencies and blockers

| # | Risk / blocker | Severity | Mitigation / decision needed |
|---|---|---|---|
| **R1** | **A Fernet key is committed in a public repo** (`ipe-ai-terminalv1/ipe_secret_key.env`). Treat it as compromised. Anything encrypted with it can be decrypted by anyone. | **Critical** (not IndigiRise, but same owner) | Founders: rotate the key and re-encrypt stored secrets, untrack the file and add it to `.gitignore`. Purging history needs a force-push, so it **needs explicit approval**. Also consider making the repo private. I made no changes. |
| R2 | `indigirise-core` is not accessible to this session | High (blocks working in the right repo) | Install the Claude GitHub App on the `indigirise` org and give it repo access, or approve building in this branch and moving later. |
| R3 | Only ~2 days to the pilot | High | Narrow the MVP (MVP-PILOT.md). The critical path is server structure + content + facilitators, **not** bot features. A manual fallback exists for every bot feature. |
| R4 | Hosting: the bot must be running for scheduled missions and slash commands | High | Pilot: run on the Windows workstation, kept awake and auto-restarting. Post-pilot: choose a free/low-cost host (needs a cost decision). Fallback: facilitators post missions manually. |
| R5 | Content not ready (missions, onboarding, guidelines, consent notice) | High | Founders own this. It's needed by Wednesday evening. |
| R6 | Discord role hierarchy: the bot can only manage roles *below* its own | Medium | Place the bot role correctly. `plan` detects and reports this. |
| R7 | Accidentally changing or deleting existing server channels | Medium | Never-delete policy, staging first, `plan` before `apply`, production needs `--confirm`. |
| R8 | Privacy: check-ins can contain sensitive personal content | Medium | Check-ins via private modal, private storage, ephemeral replies. Public sharing is opt-in only. Minimal retention (SECURITY.md §5). |
| R9 | Privileged gateway intents (Server Members, Message Content) | Low–Med | MVP is designed to need **no privileged intents**. Onboarding uses Discord's native Onboarding plus role assignment. |
| R10 | Native Discord Onboarding requires a **Community** server | Low | Check the server settings. If it's not a Community server, fall back to a button-based "I agree" role gate in #welcome. |
| R11 | Windows-specific issues (paths, line endings, native modules) | Low | No native modules (`node:sqlite`, not `better-sqlite3`). `.gitattributes` with `eol=lf`. |
| R12 | Single person holds the bot token / runs the bot | Medium | Document runbooks. Post-pilot, move to a host with managed secrets. |
| R13 | Data sovereignty: where student data lives | Medium | Pilot keeps data in local SQLite on IndigiRise-controlled hardware. The hosting decision must account for data residency. |

## 6. Dependencies to install **after approval**

| Package | Type | Why |
|---|---|---|
| `discord.js` ^14 | runtime | Discord API |
| `zod` | runtime | Validate env and campus configs |
| `yaml` | runtime | Parse campus config files |
| `typescript` (pinned) | dev | Compiler |
| `tsx` | dev | Run TS directly in dev |
| `@types/node` | dev | Node typings |
| `vitest` | dev | Tests |
| `@biomejs/biome` | dev | Lint + format (one tool instead of ESLint + Prettier) |

That's three runtime dependencies and no paid services. dotenv isn't needed because Node 22's
`--env-file` replaces it. A logger isn't needed either: a small redacting wrapper over
`console` is enough for the pilot.

## 7. Proposed implementation sequence

Gates marked **⛔** need a founder action or approval.

| Step | When | Work | Output | Gate |
|---|---|---|---|---|
| 0 | Tue Dec 1 | This assessment | Docs in `indigirise-foundation/` | ⛔ Founder review + approval |
| 1 | Tue eve | Repo access decision (R2). Founders create the staging server, confirm bot permissions, and put the token in a local `.env` themselves. Founders start on content (R5). | — | ⛔ Founders |
| 2 | Wed AM | **Scaffold:** package.json, tsconfig, Biome, Vitest, `.env.example`, `.gitignore`, `.gitattributes`, env schema, redacting logger, CI-free `npm run check` | Green `npm run check` | ⛔ Approve dependency install |
| 3 | Wed AM | **Domain + config:** zod campus schema, shared roles, permission presets, `life-skills/campus.yaml`, `hq/campus.yaml` | Config validates in tests | |
| 4 | Wed AM | **Planner:** desired state → diff → plan (pure, unit-tested: create, update, no-op, unmanaged) | Tested planner | |
| 5 | Wed midday | **Discord adapter, read-only:** inventory + `npm run plan` against **staging** | Dry-run preview | ⛔ First Discord connection |
| 6 | Wed PM | **Apply:** executor with idempotency, key→ID storage, never-delete. Apply to staging, re-run to confirm 0 changes. | Staging campus built | |
| 7 | Wed PM | **Bot runtime:** `/checkin` (modal → private store → ephemeral reply, optional public win share), `/mission`, `/progress` (count + streak), daily mission scheduler | Working commands in staging | |
| 8 | Wed eve | **Onboarding:** native Onboarding/Rules Screening or button gate → `life-skills-student` role. Load content. Facilitator rehearsal in staging. | Rehearsal sign-off | ⛔ Founders + facilitators |
| 9 | Thu AM | `plan` against **production**, review, `apply --env production --confirm`, deploy commands, smoke test | Live campus | ⛔ Founder sign-off on production plan |
| 10 | Thu | **Pilot.** Bot runs on the workstation, facilitators run the manual fallback runbook if needed. | — | |
| 11 | Fri onward | Retro, hosting decision, harden, Phase 4 planning | — | |

**If time runs short, cut in this order:** `/progress` → scheduler (post missions
manually) → `/checkin` (use a private form or facilitator DM). Steps 2–6 plus 8 (structure,
roles, onboarding) are the true minimum.
