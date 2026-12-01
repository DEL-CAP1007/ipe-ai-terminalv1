# Security and Credential Management Plan

## 1. Principles

Least privilege · secrets never in git · dry-run before change · never-delete by default ·
minimal student data · Indigenous data sovereignty (community ownership and control of
data; see the OCAP® and CARE principles where applicable) · no paid or third-party data
processors without approval.

## 2. Secrets inventory

| Secret | Where it lives | Who holds it | Rotation |
|---|---|---|---|
| `DISCORD_TOKEN` (bot token) | Local `.env` on the machine running the bot. Later, the host's secret manager. | Founders only | Immediately on any suspected exposure. Otherwise at least on staff changes. |
| `DISCORD_CLIENT_ID`, `DISCORD_GUILD_ID` (staging/production) | `.env` | Not secret, but kept out of code | — |
| GitHub credentials | `gh` CLI keyring on the workstation | Founders | Per GitHub policy |

Rules:

- `.env` is in `.gitignore` before the first commit. `.env.example` holds names and
  placeholders only.
- Tokens are **entered by a founder directly into `.env`**. They're never pasted into chat,
  issues, PRs, screenshots or AI assistant sessions.
- Config is validated at startup (zod). Error messages name a missing variable, **never its value**.
- The logger redacts anything matching token patterns and the `DISCORD_TOKEN` value.
- Before every commit: `git diff --cached` is reviewed. Optionally, a local pre-commit secret
  scan (e.g. gitleaks) is added later. That's a free tool, but it needs install approval.
- Enable **GitHub secret scanning + push protection** on `indigirise-core` (free for private repos
  in many plans; confirm availability).
- **If a token leaks:** regenerate it in the Discord Developer Portal → Bot → Reset Token,
  update `.env`, restart the bot, then review the server audit log.

## 3. Discord application permissions (least privilege)

**Scopes:** `bot`, `applications.commands`.

**Gateway intents:** `Guilds` only for the MVP. **No privileged intents** (Server Members,
Presence, Message Content). Onboarding uses Discord-native flows or button interactions,
which don't need them.

**Bot permissions:**

| Permission | Needed for | Phase |
|---|---|---|
| View Channels | read structure for `plan` | 2 |
| Manage Channels | create/update managed categories and channels | 2 |
| Manage Roles | create managed roles, set permission overwrites, assign the student role at onboarding | 2–3 |
| Send Messages, Embed Links | daily missions, replies | 3 |
| Use Application Commands | slash commands | 3 |
| Manage Messages | **not granted** unless a later feature needs it | — |
| Administrator | **never** | — |

The bot's role must sit **above** the roles it manages and **below** Founder/Admin roles.

**Operational split (recommended after the pilot):** a provisioning run (Manage Channels/Roles)
is a rare, human-triggered CLI action. The always-on bot could run with a reduced permission
set via a second application. For the pilot, one application is acceptable.

## 4. Change safety controls

- `plan` is the default and read-only. `apply` needs `--confirm`, and production also needs `--env production`.
- The engine only creates and updates **managed** resources (tracked by stable key). It never
  deletes. Unmanaged resources show up in the plan for a human to decide on.
- First applies always go to the **staging** server.
- All provisioning actions are logged with an audit reason in the Discord audit log
  (`reason: "indigirise-core apply <campus>"`).

## 5. Student data handling (pilot)

| Data | Purpose | Storage | Access | Retention |
|---|---|---|---|---|
| Discord user ID | link check-ins to a student | local SQLite | system | pilot + 90 days unless student requests deletion |
| Check-in answers (completion, win, support note) | accountability, support | local SQLite on IndigiRise-controlled machine | student (own), facilitators (support field + aggregates) | same |
| Public win share | celebration | Discord #victories | campus | per Discord / student may delete |

- No data goes to third-party services (analytics, AI APIs) without founder approval
  **and** student consent.
- The database file sits outside the repo directory (or is gitignored), and backups go to
  IndigiRise-controlled storage only.
- On request, a student's records are deleted, using a facilitator-only command or script.

## 6. Repository security baseline (`indigirise-core`)

Private repo · branch protection on `main` (PR required, no force-push) · secret scanning +
push protection · Dependabot alerts · minimal dependencies with a committed lockfile ·
`npm audit` in `npm run check`.

## 7. Open incident (found during assessment, outside IndigiRise)

`DEL-CAP1007/ipe-ai-terminalv1` is **public**, and `ipe_secret_key.env` (Fernet key
`IPE_SECRET_ENC_KEY`) is committed (since `80a0294`). Recommended steps, **pending owner
approval** (none taken):

1. Generate a new key and re-encrypt anything encrypted with the old one. Treat the old key as public.
2. `git rm --cached ipe_secret_key.env` and add `*.env` / `*secret*.env` to `.gitignore`.
3. Optionally purge the file from history (`git filter-repo`). This **rewrites history and needs
   a force-push**, so explicit approval is required.
4. Consider making the repository private.
