# Homie Dev Environment — New Mac Setup

**Audience:** Claude Code, running on a fresh Mac, replicating Øyvind's working setup from `oyvindostmo@gmail.com`'s primary machine.

**Goal at completion:** local dev server live at `http://localhost:3000`, feature-worktree workflow working (auto npm install + auto dev server on worktree session start), `gh`/`git`/`supabase` CLIs authenticated, all skills + memory loaded.

This doc lists the steps. Don't auto-execute them — confirm each block with the user before running. Some steps require secrets that can only come from the user out-of-band (1Password, secure transfer).

---

## 0. Assumptions about the new Mac

- macOS 13+ (Apple Silicon assumed; Rosetta-only steps flagged where they appear)
- User has admin rights
- iCloud / Apple ID signed in (only matters for iOS signing later)
- New Mac's UNIX username **may differ** from `oyvindostmo` — several files here have hardcoded `/Users/oyvindostmo/...` paths. Look for the **"Path rewrite"** boxes throughout and fix them.

---

## 1. System prerequisites

Install these in order. Each one is independent, but several depend on Homebrew.

### 1.1 Xcode (Mac App Store)
- Install **Xcode 26.x** (latest stable — current source machine has 26.4.1).
- Run once after install to accept licence + install command-line tools.
- `sudo xcodebuild -license accept`
- Verify: `xcodebuild -version` should print Xcode 26.x.

> Skip if no iOS work is planned. Web-only dev does not need Xcode. But Husky/git-hook lifecycle assumes `xcrun` is on PATH — installing Command Line Tools alone is enough if Xcode is too heavy: `xcode-select --install`.

### 1.2 Homebrew
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
After install, add the brew shellenv line to `~/.zprofile` exactly as the installer prints. Verify: `brew --version` (source has 5.1.9+).

### 1.3 Tooling via Homebrew

```bash
brew install node@20 gh supabase/tap/supabase cocoapods git
```

Pin Node to v20 (source uses **20.20.0**, npm **10.9.0**):
```bash
brew link --overwrite --force node@20
node -v   # expect v20.x
npm -v    # expect 10.x
```

If you need exact match, install [`fnm`](https://github.com/Schniz/fnm) and pin `20.20.0`.

### 1.4 (Optional, iOS only) Java for Android
Source machine has Xcode but no Java runtime — Android tooling is set up only when needed. Skip unless the user asks for Android builds.

---

## 2. Claude Code itself

The user is already running Claude Code on the source Mac via the Claude.ai desktop app + CLI. On the new Mac:

1. Install Claude Code per current instructions: https://claude.ai/code (the user has the install link).
2. After first launch, run `claude` once in a terminal so `~/.claude/` is created.
3. Sign in with `oyvindostmo@gmail.com`.

### 2.1 Global Claude settings — `~/.claude/settings.json`

Source has:
```json
{
  "enabledPlugins": {
    "superpowers@superpowers-marketplace": true,
    "superpowers@claude-plugins-official": true
  },
  "alwaysThinkingEnabled": true,
  "skipDangerousModePermissionPrompt": true,
  "agentPushNotifEnabled": true
}
```
Recreate this file verbatim on the new Mac.

### 2.2 Plugins (gives you `superpowers:*` skills)

Add the official marketplace and install superpowers. From within `claude`:
- `/plugin marketplace add anthropics/claude-plugins-official`
- `/plugin install superpowers@claude-plugins-official`

Source machine has superpowers `5.0.7` installed at `~/.claude/plugins/cache/claude-plugins-official/superpowers/<version>`. Latest is fine.

This unlocks the `superpowers:*` skills the user relies on:
`brainstorming`, `writing-plans`, `executing-plans`, `using-git-worktrees`, `subagent-driven-development`, `dispatching-parallel-agents`, `systematic-debugging`, `test-driven-development`, `verification-before-completion`, `requesting-code-review`, `receiving-code-review`, `writing-skills`, `finishing-a-development-branch`, `using-superpowers`.

### 2.3 Cowork / `anthropic-skills:*` (optional but recommended)

Several skills the user invokes — `anthropic-skills:setup-cowork`, `anthropic-skills:consolidate-memory`, `anthropic-skills:skill-creator`, `anthropic-skills:xlsx`, `anthropic-skills:pptx`, `anthropic-skills:docx`, `anthropic-skills:pdf`, `anthropic-skills:track-facebook-engagement`, `anthropic-skills:homie-tone-of-voice`, `anthropic-skills:schedule` — come from Anthropic's Cowork workspace, not a local plugin.

To enable: from within `claude` on the new Mac, run `/setup-cowork` (or invoke `anthropic-skills:setup-cowork` if it's auto-discovered) and follow the prompts to connect the user's Anthropic account/workspace. Skip if the user prefers to wire these up later.

### 2.4 Memory (CRITICAL — captures the user's preferences)

The source machine's project memory lives at:
```
~/.claude/projects/-Users-oyvindostmo-Github-homie-monorepo/memory/
```

This directory contains **`MEMORY.md`** plus 40+ individual feedback/project/reference files. It encodes everything I (Claude) have learned about how the user works, repo gotchas, db rules, PR workflow rules, etc. **Without it, every session re-learns the same lessons.**

**Path rewrite:** the directory name is derived from the absolute path of the repo. If the new Mac uses the same path (`/Users/oyvindostmo/Github/homie-monorepo`), keep the directory name. If the username or path differs, the new Mac's Claude Code will create a different directory automatically — you must rename it to match the new path: e.g. for `/Users/jane/code/homie-monorepo`, the directory becomes `-Users-jane-code-homie-monorepo`.

Transfer steps:
1. On source Mac, archive the memory dir:
   ```bash
   tar czf ~/Desktop/homie-memory.tgz \
     -C ~/.claude/projects \
     -Users-oyvindostmo-Github-homie-monorepo
   ```
2. Move the tarball to the new Mac (AirDrop / iCloud Drive / 1Password file).
3. On new Mac, extract into `~/.claude/projects/`:
   ```bash
   mkdir -p ~/.claude/projects
   tar xzf ~/Desktop/homie-memory.tgz -C ~/.claude/projects
   ```
4. If the new Mac's repo path differs, rename the extracted directory to match the new path encoding (replace `/` → `-`, prefix with `-`).

---

## 3. Git + GitHub auth

```bash
git config --global user.name "oyvindostmo"
git config --global user.email "oyvindostmo@gmail.com"
git config --global init.defaultBranch develop  # we never use 'main' locally
```

GitHub CLI:
```bash
gh auth login
# - GitHub.com
# - HTTPS
# - Authenticate with browser
# - Scopes: gist, read:org, repo, workflow
```
Verify: `gh auth status` should show those exact scopes.

---

## 4. Clone the repo

```bash
mkdir -p ~/Github
cd ~/Github
gh repo clone Loop-Ventures/homie-monorepo
cd homie-monorepo
```

> **Path note:** the source machine puts the repo at `~/Github/homie-monorepo` (capital G). Several scripts hardcode this exact path. If you choose a different location, update the paths in §6 below.

### 4.1 Branch layout

The primary checkout **is the `develop` branch** — there is no local `main`. After cloning:

```bash
git checkout develop
git branch -D main 2>/dev/null   # safe; ignore error if it doesn't exist
git remote set-head origin -a    # establishes origin/HEAD → main remote-side
```

Feature work always happens in worktrees under `.claude/worktrees/<name>/` — never directly on `develop`. PRs go from `claude/<name>` → `develop`. Promotion PRs go `develop → main` only after staging verification.

### 4.2 Install dependencies

```bash
npm install
```
This installs the workspace (root + `apps/*` + `packages/*`). Takes ~10s on a warm machine, ~60s cold.

### 4.3 Husky pre-commit hook

`npm install` runs `husky` via the `prepare` script. Verify:
```bash
ls -la .husky/_/pre-commit       # should be a symlink to ../pre-commit
git config --get core.hooksPath  # should print '.husky/_'
```

The pre-commit hook auto-refreshes `apps/web/docs/db/schema.sql` whenever a SQL migration is staged.

---

## 5. Environment files (SECRETS — out-of-band transfer required)

Three `.env.local` files are needed. They are gitignored (see `.gitignore`). **Do not paste their contents into Claude or chat.** Transfer via 1Password "Secure Note" or direct AirDrop of the files.

### 5.1 `apps/web/.env.local` (52 lines, 26 keys)
Required keys (values from source machine, point at **staging** Supabase + PowerSync):
```
NEXT_PUBLIC_USE_POWERSYNC
NEXT_PUBLIC_POWERSYNC_URL
POWERSYNC_JWT_SECRET
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY
GROUP_CODE_ENCRYPTION_KEY
NEXT_PUBLIC_VAPID_PUBLIC_KEY
VAPID_PRIVATE_KEY
RESEND_API_KEY
SUPPORT_GROUP_ID
SUPPORT_MEMBER_ID
SESSION_JWT_SECRET
ONBOARDING_SESSION_SECRET
STAGING_DATABASE_URL
POWERSYNC_PROJECT_ID_DEVELOPMENT
POWERSYNC_INSTANCE_ID_DEVELOPMENT
POWERSYNC_PROJECT_ID_PRODUCTION
POWERSYNC_INSTANCE_ID_PRODUCTION
PS_ADMIN_TOKEN
NEXT_PUBLIC_REVENUECAT_APPLE_API_KEY
NEXT_PUBLIC_REVENUECAT_GOOGLE_API_KEY
REVENUECAT_WEBHOOK_SECRET
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY
STRIPE_SECRET_KEY
```

### 5.2 `apps/marketing/.env.local`
```
NEXT_PUBLIC_APP_URL
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY
GROUP_CODE_ENCRYPTION_KEY
RESEND_API_KEY
```

### 5.3 `apps/admin/.env.local`
```
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY
```

> **Suggested transfer flow:** ask the user to AirDrop the three `.env.local` files directly into the corresponding `apps/<app>/` directories on the new Mac. Don't print or read them after copying.

---

## 6. Project-local Claude config

`.claude/settings.local.json` is **gitignored** (per `.claude/settings.local.json` line in `.gitignore`), so it does NOT come with the clone. Recreate it.

### 6.1 Recreate `.claude/settings.local.json`

Source content:
```json
{
  "permissions": {
    "allow": [
      "mcp__claude_ai_Notion__notion-search",
      "mcp__claude_ai_Notion__notion-fetch",
      "mcp__claude_ai_Notion__notion-create-pages",
      "Bash(mkdir -p /Users/oyvindostmo/Github/homie-monorepo/.claude/skills/homie-tone-of-voice)",
      "Bash(cp /tmp/homie-skill/homie-tone-of-voice/SKILL.md /Users/oyvindostmo/Github/homie-monorepo/.claude/skills/homie-tone-of-voice/SKILL.md)",
      "Bash(git fetch *)",
      "mcp__ab7512cc-7053-4d68-a155-bd9eaa91c075__notion-fetch",
      "Bash(gh pr merge *)",
      "Bash(gh pr checks *)",
      "Bash(gh pr view *)",
      "Bash(gh pr list *)"
    ],
    "deny": [
      "Bash(gh pr merge * --squash)",
      "Bash(gh pr merge * --squash *)",
      "Bash(gh pr merge --squash *)",
      "Bash(gh pr merge * --base main *)",
      "Bash(gh pr merge * --base main)"
    ]
  },
  "enableAllProjectMcpServers": true,
  "enabledMcpjsonServers": [
    "next-devtools"
  ],
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "/Users/oyvindostmo/Github/homie-monorepo/.claude/scripts/setup-worktree.sh",
            "timeout": 180,
            "statusMessage": "Bootstrapping worktree (npm install + env files)..."
          },
          {
            "type": "command",
            "command": "/Users/oyvindostmo/Github/homie-monorepo/.claude/scripts/start-dev-server.sh",
            "timeout": 120,
            "statusMessage": "Starting & verifying dev server on first free port (3001-3010)..."
          }
        ]
      }
    ]
  }
}
```

> **Path rewrite required if username/path differs.** The two `command:` lines and the two `Bash(...)` allowlist entries hardcode `/Users/oyvindostmo/Github/homie-monorepo`. Replace all four with the new Mac's repo path.

### 6.2 Update hardcoded paths in scripts

Two scripts have a `DEVELOP_WORKTREE` constant that must match the absolute path of the primary checkout. They are tracked in git but contain `oyvindostmo`'s path:

- `.claude/scripts/setup-worktree.sh` — line ~16: `DEVELOP_WORKTREE="/Users/oyvindostmo/Github/homie-monorepo"`
- `.claude/scripts/start-dev-server.sh` — line ~18: same constant

**Path rewrite (only if the new Mac's path differs):** edit both files. Don't commit these edits — they're machine-specific. If you want to keep the source-machine paths, ensure your new Mac uses `/Users/oyvindostmo/Github/homie-monorepo` (i.e. UNIX username `oyvindostmo`).

### 6.3 Project-level skills (come with the clone)

Tracked in git at `.claude/skills/<name>/SKILL.md`. After clone, Claude auto-discovers them. The user invokes them as slash-commands like `/end-session`, `/go`, `/qa-for-pr`. Verify they're loaded in any new Claude session by typing `/` and checking the list.

| Skill | Trigger | What it does |
|---|---|---|
| `e-ink-review` | "review this for e-ink" | Checks UI for transparency, animations, contrast, touch targets |
| `end-session` | `/end-session`, "I'm done", "wrap it up" | Merges PR, waits for CI, removes worktree, deletes branch |
| `generate-qa-coverage` | "add QA coverage for PR #N" | Creates QA items in Notion catalog for a feature/PR |
| `go` | `/go`, "ship it", "verify and PR" | End-to-end: typecheck + i18n + live verification + simplify + PR |
| `homie-db` | any DB query/migration work | Enforces production-DB safety rules and Supabase access policy |
| `homie-tone-of-voice` | any Homie copywriting | Voice guidelines for marketing/UI/onboarding text |
| `investigate-bug` | bug reports, error screenshots | Bug investigation methodology |
| `notion-tasks` | Notion task URL pasted | Updates Notion task status + posts progress comments |
| `optimistic-ui` | CRUD/form work | Optimistic update patterns for Homie's local-first stack |
| `qa-for-pr` | `/qa-for-pr <PR#>` | Diffs PR vs develop, materializes minimum QA session in Notion |
| `qa-session` | `/qa`, "run QA" | Walks through manual QA runs and triages failures |
| `react-best-practices` | React/Next.js perf work | Vercel performance optimization guidelines |
| `time-tracking` | `/track-time`, "log hours" | Logs work to Process / Time Tracking Notion DB |

### 6.4 Other repo files that come with the clone (no setup needed)

- `.claude/scripts/setup-worktree.sh` and `start-dev-server.sh` (just the path patch above)
- `.claude/qa-surface-map.yml` and `.claude/notion-qa-schema.md`
- `.mcp.json` at repo root (defines the `next-devtools` MCP server)
- `apps/*/CLAUDE.md` per-app rules
- `apps/web/docs/db/schema.sql` — DB snapshot, regenerated by Husky

---

## 7. First-run verification

Run each in order; stop and report to the user on first failure.

### 7.1 Build sanity
```bash
cd ~/Github/homie-monorepo
npm install                                  # idempotent, fast on second run
npm run dev:web                              # turbo runs apps/web 'next dev'
```
Expect: `▲ Next.js 16.x  - Local: http://localhost:3000`. Open that URL in a browser — should show the Homie app.

### 7.2 Worktree workflow
This proves the SessionStart hooks work. From a fresh Claude session at the repo root, the user creates a worktree (the harness usually does this; you can also test manually):

```bash
git worktree add -b claude/setup-test .claude/worktrees/setup-test develop
```
Then start a Claude session whose `cwd` is `.claude/worktrees/setup-test/`. The SessionStart hook output should show:
- `[setup-worktree] node_modules missing in <path> — running npm install...`
- `[setup-worktree] Copied apps/web/.env.local from develop worktree.` (×3)
- `[start-dev-server] Dev server ready at http://localhost:3001 (logs: /tmp/claude-dev-3001.log)`

Cleanup after testing:
```bash
git worktree remove .claude/worktrees/setup-test
git branch -D claude/setup-test
```

### 7.3 Tooling auth check
```bash
gh auth status                               # should be logged in (scopes: gist, read:org, repo, workflow)
supabase projects list                       # if user uses supabase CLI for staging
```

---

## 8. Things this doc deliberately does NOT do

- **iOS signing / TestFlight setup** — needs the user's Apple Developer account in Xcode and Capacitor `ios/App/App.xcworkspace`. Out of scope for "local dev". Tackle separately if/when iOS bundling is needed.
- **Vercel CLI / preview deploys** — `npm run dev` covers local; deploys happen via PR merges to `develop`, no local Vercel CLI needed.
- **Direct production DB access** — explicit user-rule violation. Production is read-only via the Supabase dashboard. See memory `feedback_production_caution.md`.
- **Docker / DevContainers** — not used in this repo.

---

## 9. Common gotchas (from project memory)

- **Never push to `main`** — promotion is `develop → main` via PR only. PRs to `develop` are the default.
- **Never squash-merge** PRs — always `gh pr merge --merge`. Squash kills merge ancestry.
- **Worktree dev servers run on `:3001-3010`**, not `:3000`. Only the primary checkout's dev server uses `:3000`. When testing code in a worktree, link the worktree's port — not `:3000`.
- **No AI features in the product.** "No LLM integrations" is a stated value prop.
- **No transparency/opacity in UI** — e-ink can't render it.
- **No mocked DB in tests** — past incident; integration tests must hit a real DB.
- **iOS drag targets need `touch-action: none`**, not `pan-y`.

These (and more) are baked into the memory directory transferred in §2.3 — once memory is in place, future Claude sessions on the new Mac will know them.

---

## 10. Sign-off checklist

Hand back to the user when all of these are green:

- [ ] `node -v` → v20.x; `npm -v` → 10.x
- [ ] `gh auth status` shows `oyvindostmo` with required scopes
- [ ] `git config user.email` → `oyvindostmo@gmail.com`
- [ ] `~/.claude/settings.json` matches §2.1
- [ ] `superpowers` plugin enabled in `/plugin` list
- [ ] `~/.claude/projects/<encoded-path>/memory/MEMORY.md` exists and lists ~40 files
- [ ] Repo cloned at `~/Github/homie-monorepo`, on `develop`, no local `main`
- [ ] Three `.env.local` files in place (web/marketing/admin) — at least 26/6/3 keys respectively
- [ ] `.claude/settings.local.json` recreated, paths rewritten if needed
- [ ] `npm run dev:web` serves at `http://localhost:3000`
- [ ] Test worktree triggers both SessionStart hooks successfully
- [ ] In a Claude session, typing `/` lists project skills: `end-session`, `go`, `qa-for-pr`, `qa-session`, `homie-db`, `investigate-bug`, etc.
- [ ] `superpowers:*` skills available (brainstorming, executing-plans, using-git-worktrees, etc.)
- [ ] (Optional) `anthropic-skills:*` skills available if Cowork is connected

Once all green, the new Mac is at parity with the source.
