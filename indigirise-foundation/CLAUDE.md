# CLAUDE.md — IndigiRise Core

Permanent instructions for any AI assistant or engineer working in this repository.
Read this file fully before making changes. When in doubt, stop and ask the founders.

## 1. What this project is

IndigiRise is an Indigenous-led education, personal development, entrepreneurship and
leadership ecosystem. This repository (`indigirise-core`) holds the infrastructure that
runs IndigiRise campuses. The first delivery channel is a Discord server; the long-term
goal is a proprietary web/mobile platform.

The organizational model is *inspired by* campus-style learning communities (e.g. TRW).
**Never copy TRW's code, branding, names, curriculum or content.** All names, copy,
curriculum and visual identity must be IndigiRise's own.

## 2. Non-negotiable guardrails

1. **No secrets in git.** Never commit, print, log, paste or echo tokens, keys or
   passwords. Secrets live only in `.env` (gitignored) or an approved secret store.
   `.env.example` lists variable *names* with placeholder values only.
2. **Dry-run first.** Every command that changes Discord (or any live system) must
   support `--dry-run` / `plan`, and `plan` is the default. `apply` requires an explicit
   flag and prints the plan before acting.
3. **No destructive changes without explicit founder approval.** This includes deleting
   or renaming channels, roles, categories, messages or members; changing permissions on
   existing (non-managed) resources; force-pushing; rewriting git history.
   The provisioning engine **never deletes** — it only reports "unmanaged/orphaned"
   resources for a human to decide on.
4. **Idempotent.** Running the same apply twice must produce zero changes the second time.
5. **Least privilege.** Request only the Discord permissions and intents a feature needs.
   Document every permission and why.
6. **Student privacy and Indigenous data sovereignty.** Collect the minimum data. Never
   require sensitive personal reflections in public channels. Private inputs (check-ins,
   reflections) are ephemeral/private by default. Student data is IndigiRise's and the
   student's — no third-party analytics, no sending student content to external services
   (including AI APIs) without founder approval and student consent.
7. **No spending.** Do not add paid services, subscriptions or paid tiers without approval.
8. **Stay in scope.** Do not read or touch files, apps or credentials outside this project.
9. **Ask before** installing new dependencies (beyond those in the approved list in
   `docs/ASSESSMENT.md` §6), connecting to a new external service, or pushing to `main`.

## 3. Tech stack (approved direction — confirm before scaffold)

- Node.js 22 LTS, TypeScript (strict), ES modules
- discord.js v14
- zod (config + env validation), yaml (campus config files)
- Vitest (tests), Biome (lint + format)
- Storage: SQLite via built-in `node:sqlite` behind a repository interface
  (JSON-file fallback if the workstation's Node build lacks it)
- Env loading: Node's built-in `--env-file=.env` (no dotenv)

## 4. Architecture rules

- **Campuses are data, not code.** Each campus is a YAML file in `campuses/` validated
  by a zod schema. Adding a campus must not require new TypeScript.
- **Domain is platform-agnostic.** `src/domain` and `src/provisioning` must not import
  `discord.js`. Discord-specific code lives only in `src/adapters/discord`. This is what
  makes migration to a proprietary platform possible.
- **Plan → diff → apply.** Provisioning builds a desired-state model from config, reads
  current state through an adapter, computes a diff, and only then applies.
- **Stable keys.** Every managed resource has a stable `key` (e.g.
  `life-skills.daily-missions`). Display names can change; keys never do. The
  key → Discord ID mapping is persisted in storage.
- **Content is separate from code.** Mission text, announcements and onboarding copy live
  in `content/`, owned by the founders/facilitators.

## 5. Coding standards

- TypeScript `strict: true`; no `any` without a comment explaining why.
- Small modules, pure functions where possible; side effects at the edges (adapters, CLI).
- Every planner/diff/service function has unit tests. Discord adapter is tested with
  fakes; live tests only against the **staging** server.
- Structured logging; never log tokens, message contents of private check-ins, or
  personal information.
- Conventional commits (`feat:`, `fix:`, `docs:`, `chore:`, `test:`).
- Branch per task; PRs into `main`; no direct pushes to `main`.

## 6. Environments

| Environment | Discord server | Purpose |
|---|---|---|
| `staging` | IndigiRise Staging (separate, free test server) | All first runs of `apply` |
| `production` | IndigiRise | Only after a clean staging apply + founder sign-off |

`DISCORD_GUILD_ID` selects the target. Production applies require
`--env production --confirm`.

## 7. Documentation you must keep current

- `docs/PROGRESS.md` — update status when a task starts/finishes.
- `docs/ROADMAP.md` — update when scope or dates change (with founder approval).
- `docs/SECURITY.md` — update when permissions, intents, secrets or data stores change.
- `docs/decisions/` — one short ADR per significant technical decision.

## 8. Commands

_To be filled in at scaffold time (Phase 1)._ Expected:

```
npm run check        # lint + typecheck + tests
npm run plan -- --campus life-skills        # read-only diff against target server
npm run apply -- --campus life-skills --confirm
npm run bot          # run the bot runtime
```
