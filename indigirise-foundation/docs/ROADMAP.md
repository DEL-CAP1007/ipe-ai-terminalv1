# IndigiRise Technical Roadmap

Dates after the pilot are proposals for founder review.

## Phase 1: Foundation (Dec 1–2, 2026)

- Repository architecture, CLAUDE.md, coding standards (Biome, strict TS)
- Configuration management: zod-validated env + YAML campus configs
- Secure credential handling (`.env`, redacting logger, secret scanning)
- Testing infrastructure (Vitest, adapter fakes)
- Documentation set: assessment, roadmap, progress, security, MVP, ADRs

**Exit:** `npm run check` green, with no secrets in the repo.

## Phase 2: Campus Creation Engine (Dec 2, 2026; MVP subset)

- Shared roles: Founder, Admin, Facilitator, Student (per campus), Alumni
- Permission presets: read-only, staff-post, discussion, bot-commands, live-room, staff-only
- Categories, text, announcement, forum, voice and stage channels
- `plan` (dry run, diff) / `apply` (idempotent, never-delete) / unmanaged-resource report
- Key → Discord ID persistence

**Post-pilot additions:** HQ campus, cross-campus role routing, channel topic and description
management, pinned-message templates, config linting CLI, `export` (current server → YAML).

**Exit:** two consecutive applies to staging, with zero changes on the second.

## Phase 3: Life Skills Campus (Dec 2–3, 2026)

Pilot MVP: onboarding, announcements, training, resources, daily missions, `/checkin`,
discussions, victories, facilitator support, live room, `/progress`. See `MVP-PILOT.md`.

**Post-pilot (Dec 2026 – Jan 2027):** facilitator summary reports, weekly reflection prompts
(private), structured module progression, check-in reminders, data-deletion command, a
move to always-on hosting.

## Phase 4: Business Accelerator Campus (target: Jan–Feb 2027)

- `campuses/business-accelerator/campus.yaml`, with no engine changes expected
- Accelerator-specific missions and milestones (e.g. idea → validation → first sale)
- Facilitator and mentor roles, cohort channels, showcase channel
- Membership/access management for paid tiers (requires a payment-provider decision and approval)

## Phase 5: Growth Systems (target: Q1–Q2 2027)

Experience points · achievements · recognition · daily checklists · growth streaks ·
accountability groups (auto-formed small pods) · student dashboard (web) · institutional
reporting (aggregate, consent-based) · Alumni Network campus.

## Phase 6: Platform Independence (target: H2 2027 →)

- Extract `domain`/`services`/`storage` into a backend API (Node/TS)
- Web app (student dashboard, facilitator console), then mobile
- Discord becomes one adapter among several, and the community migrates on its own schedule
- Opportunities marketplace, Leadership and Pre-Employment campuses
- Data residency and sovereignty review before choosing any hosting or database provider

## Cross-cutting, ongoing

Security reviews per phase · ADR per major decision · cost review before any paid service ·
accessibility and plain-language content · community/Elder guidance on cultural content (as
determined by the founders).
