# MVP — Life Skills Campus Pilot

**Pilot date:** Thursday, December 3, 2026
**Audience:** A small group of consenting adult students plus IndigiRise facilitators
**Principle:** The pilot is about the student experience and accountability, not features.
Every bot feature has a manual fallback.

## 1. In scope (must-have)

| # | Capability | Implementation | Manual fallback |
|---|---|---|---|
| M1 | **Campus structure**: categories, channels, roles, permissions | Config-driven `plan`/`apply` from `campuses/life-skills/campus.yaml` | — (this is the core deliverable) |
| M2 | **Roles**: Founder, Admin, Facilitator, Life Skills Student | `_shared/roles.yaml` + campus access role | — |
| M3 | **Onboarding**: welcome, guidelines, consent acknowledgement, then access granted | Discord native Onboarding/Rules Screening, or a button "I agree" in #welcome that assigns the role | Facilitator assigns the role manually |
| M4 | **Announcements**: facilitator-post only | Announcement channel, `staff-post` preset | — |
| M5 | **Structured training + resources**: read-only for students | `training`, `resources` channels, content posted by facilitators | — |
| M6 | **Daily mission** | Scheduler posts `content/life-skills/missions/<date>.md` at a set time. `/mission` shows today's mission. | Facilitator posts manually |
| M7 | **Daily accountability check-in**: private by default | `/checkin` opens a private modal (e.g. "Did you complete today's mission?", "One-line win", "Anything you need support with? (private to facilitators)"). The reply is ephemeral. Optional "share my win publicly" posts *only* the win to #victories. | Private form or DM to a facilitator |
| M8 | **Student discussions + victories** | `discussion`, `victories` channels | — |
| M9 | **Facilitator support** | `ask-a-facilitator` forum. Guidelines tell students to DM a facilitator for anything personal. | — |
| M10 | **Live training room** | Stage or voice channel, facilitators as speakers | — |
| M11 | **Basic progress tracking** | `/progress` (ephemeral): check-ins completed, current streak. Facilitator-only summary command or export. | Facilitator spreadsheet kept from form responses |

## 2. Explicitly out of scope for Thursday

XP and levels, achievements and badges, leaderboards, accountability groups, dashboards,
institutional reporting, membership/payments, Business Accelerator, multi-campus HQ
routing, web/mobile apps, and any AI processing of student content.

## 3. Privacy requirements for the pilot

- No channel requires students to post personal reflections publicly.
- Check-in contents are visible only to the student (ephemeral) and stored privately.
  Facilitator access is limited to the "support needed" field and aggregate progress.
- A short pilot privacy and consent notice in #guidelines covers what's collected
  (Discord user ID, check-in answers, timestamps), why, who can see it, how long it's
  kept, and how to ask for deletion.
- Students confirm they're adults and consent during onboarding.

## 4. Acceptance criteria (go / no-go, Thursday morning)

- [ ] `plan` against production shows only expected creates/updates and **no** changes to
      unmanaged existing resources.
- [ ] `apply` to staging, run twice: the second run reports 0 changes.
- [ ] A test student account can't see campus channels before onboarding and can after.
- [ ] A test student can't post in announcements, training, resources or daily-missions.
- [ ] A test student can't see the facilitator room.
- [ ] `/checkin` works end to end, and nothing private appears in any public channel.
- [ ] The daily mission for Dec 3 is loaded (and scheduled, or a facilitator is assigned).
- [ ] Facilitators have run through the runbook and fallback steps.
- [ ] No secrets in the repository (`git grep` check + `.env` gitignored).

## 5. Pilot-day runbook (outline)

1. Start the bot on the workstation (`npm run bot`), confirm it's online, and keep the machine awake.
2. Check that the morning mission was posted (or post it manually).
3. Facilitators watch `ask-a-facilitator` and DMs, and celebrate in #victories.
4. Run the live session in the stage room.
5. End of day: check the facilitator summary for students who asked for support. Follow up privately.
6. Log issues in `docs/PROGRESS.md` → *Pilot issues* for the retrospective.
