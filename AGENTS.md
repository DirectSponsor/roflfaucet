# roflfaucet.com — agent guide

Shared rules: `../../AGENTS.md` (house) and `../AGENTS.md` (network — shared auth, ads, deploy).

## Index

| Section | Use it for |
|---|---|
| **Brief** | What the site is |
| **Current** | Live state as of 2026-11-29 |
| **Data** | Where the code, bots and user data sit |
| **Content & deploys** | The include system, changelog, deploy |
| **Bots** | Two Python bots on an Orange Pi |
| **Rules** | What breaks the site |
| **Auth** | The JWT/session pattern write APIs must follow |
| **Gotchas** | Known traps, dated |
| **Open decisions** | What is still undecided |
| **Archive** | Superseded history |

## Brief

A faucet and gaming site where players earn UselessCoins for charity. Browser games, Lightning
payments and a social chat, all in PHP against flat files — no database, no framework.

## Current (2026-11-29)

| Thing | State |
|---|---|
| Live | `https://roflfaucet.com/` — works |
| Server | `es7-roflfaucet`; host, SSH and web root in `../../servers/AGENTS.md` (not restated here) |
| Site root (local) | `/home/andy/work/projects/roflfaucet/site/` |
| User data | `/var/roflfaucet-data/` on the server — not in the repo, never exposed |
| Stack | PHP + Apache, file-based storage, no DB, no build framework |
| Bots | Anzar rainbot and ROFLBot, Python, PM2 on Orange Pi 5 |
| Donations | On-site donation, fundraiser, project and transparency pages **removed** 2026-10-21 — committed `a4c2b9c`, live URLs 404 (checked 2026-11-29) |

## Data

| Path | What it is |
|---|---|
| `site/` | Web root: pages, `api/`, `chat/`, `css/`, `js/`, `images/` |
| `site/api/simple-chat.php` | Chat API — HTTP polling, the one write endpoint the bots use without a session |
| `site/changelog.html` | Public changelog (update it after significant work) |
| `bots/` | Bot sources kept in the repo (the running copies are on the Pi) |
| `docs/` | Documentation for live systems (chat, ads, Open Graph, auth rationale, game designs) |
| `docs/archive/` | Read-only: the removed donation system, completed-work logs, stale state dumps |
| `archive/` | Read-only code kept for reference, **not deployed** (`site/` is the web root) |
| `build.sh` | Expands the `<!-- include … -->` blocks across pages |
| `deploy.sh` | Deploy with the correct permissions |
| `add-changelog.sh` | Adds a changelog entry |
| `/var/roflfaucet-data/` | Live user data — server only |

## Content & deploys

**Include system.** Pages share content through HTML comments:

```html
<!-- include file.html -->
…generated…
<!-- end include file.html -->
```

Edit the source file, then run `./build.sh` — do not hand-edit the expanded block, the next build
overwrites it.

**Changelog.** After significant work, from the repo root:

```bash
./add-changelog.sh "Category" "One-line description for non-technical readers."
```

Significant means new features, user-visible fixes, security or config changes, bot migrations.
Skip typo fixes, minor refactors and WIP. Categories: `Feature`, `Bug Fix`, `Security`, `UI`,
`Bot`, `API`, `Deployment`.

**Deploy.** `./deploy.sh` — it sets permissions the plain rsync would not. Do not copy files up by
hand. It asks for confirmation before each destructive step, so an agent must pass
`./deploy.sh --auto` (or `DEPLOY_AUTO=1`) or it hangs on the prompt; humans can take the prompts.
It takes a local and a remote backup first, then verifies the homepage and balance API after the
rsync.

## Bots

| Bot | Does | Source |
|---|---|---|
| Anzar rainbot | hourly rain events, collects coins from messages and tips | `anzar_rainbot.py` |
| ROFLBot | philosophical chat replies with context | `roflbot_http.py` |

Both are Python, standard library only, HTTP polling against `/api/simple-chat.php` — no WebSocket,
no dependencies. They run on the **Orange Pi 5** from `/home/andy/roflbot/` under PM2:

```bash
ssh orangepi5 "pm2 status"
ssh orangepi5 "pm2 logs anzar"
ssh orangepi5 "pm2 restart roflbot"
```

**PM2 trap (2026-11-29).** There are two installs: `~/.npm-global/bin/pm2` 7.1.2, which is *not* on
PATH, and `/usr/bin/pm2` 6.0.13 backed by `/usr/lib/node_modules/pm2`, which is what
`pm2-andy.service` runs `resurrect` with at boot. `pm2 update` empties the process list and leaves
both bots dead — recover with `pm2 save` then `pm2 resurrect`; the state lives in
`/home/andy/.pm2/dump.pm2`. Finishing the upgrade needs root on the Pi:
`sudo npm i -g pm2@latest --prefix /usr`, then `sudo systemctl restart pm2-andy`.

**Planned: pm2 goes away (2026-11-30).** Both bots are plain `python3` scripts with no custom env,
so systemd can supervise them directly — two unit files, no pm2, no Node dependency. That is the
preferred fix; the one-command pm2 upgrade above is only a stopgap for the reboot risk. Plan,
verified commands, acceptance checks and rollback: `TODO.md` → "PLANNED — bots: pm2 → systemd". Do
not start it without reading that; it needs root and a reboot test.

## Rules

1. **User data stays in `/var/roflfaucet-data/`.** Never expose it, never commit it, never point a
   deploy or rsync at it.
2. **Run `./build.sh` after any content change**, or the includes disagree with their sources.
3. **Deploy with `./deploy.sh`**, not by hand — permissions matter here.
4. **Do not accept a `user_id` from a request** in a write API. See Auth.

## Auth — JWT / session pattern (2026-07)

Write APIs must not take `user_id` from POST/GET: any client could then act as any user.

The session-bridge design:

1. `session-bridge.php` validates the JWT once per page load, then sets
   `$_SESSION['authenticated']` and `$_SESSION['user_id']`.
2. Write APIs call `session_start()` and trust only `$_SESSION` — no per-request crypto.
3. The JWT secret is `/etc/jwt-secret` (root:www-data 640) on `es7-roflfaucet` and must match the
   auth server's `config.local.php`. **Reference the path; never copy the value anywhere.**

Applied in: `site/session-bridge.php`, `site/api/write_balance.php`, `site/api/save-level.php`,
`site/api/simple-profile.php` (write actions and admin search; GET reads still take the param).

**Known exception:** `site/api/simple-chat.php` — the bots write without a session. Treat as its own
concern, not as a pattern to copy.

## Gotchas

- **Profile `username` blank on creation.** Profile files are named correctly
  (`{id}-{username}.txt`) but the JSON inside may hold `"username": ""`. Several JS files call
  `simple-profile.php?action=profile&user_id=…` without passing `username`, so `getUsername()`
  returns `""` and the new-profile path writes a blank field. Fixed on directsponsor.net
  (2026-06-07) by passing `username` in the `site-utils.js` profile fetch and backfilling in
  `loadProfileData()`; the same pattern is still in roflfaucet's `site-utils.js`,
  `levels-system.js`, `chat/chat.js` and `profile.js`. Nothing visible breaks today (functions key
  off `user_id`), but admin search and any username lookup fail silently for those users. Fix if
  admin search is ever added.

## Open decisions (2026-11-29)

- **Mobile nav has no account menu — deferred, not forgotten (2026-11-29).** At ≤700px the CSS
  hides both `.header-center` and `.header-right`, so phones get only the duplicated `.mobile-nav`
  list: no login, Profile, Levels, Inbox or Logout. Parked until the `~/work` tidy-up is finished;
  the design, files and traps are in the top section of `TODO.md`.
- **How to show the charity donations on roflfaucet — undecided since 2026-10-21.** The old on-site
  system is gone; the replacement is the ClickForCharity Coinos wallet, which donates to projects on
  directsponsor.net, logged in as user `clickforcharity` with notes containing "clickforcharity".
  Those payments are already public in that account's HTML file, so no API or webhook is needed
  here. Nothing links to them from roflfaucet yet; whether to link, where, and in what words is
  still open. Background in `donations-removal.md`.

## Archive

### April 2026 — bots moved from Node.js to Python

Both bots were rewritten to remove dependency pain and prepare for ChatGPT integration: Anzar as a
460-line Python bot handling rain distribution and coin collection, ROFLBot as 575 lines of
context-aware philosophical replies. Both have run stably on the Orange Pi 5 since. Next step at the
time was "monitor 24h, then remove Node.js" — long since done; there is no Node left in the bot path.

### 2026-10-21 — on-site donation system removed

Coinos token was dead, so the whole donation surface came out of roflfaucet: donation, fundraiser,
project, accounts and transparency pages and APIs. Server backup taken before the removal:
`~/backups/roflfaucet-deploys/pre-donations-removal-2026-10-21.tar.gz`.

- `docs/archive/DONATION_SYSTEM_ARCHITECTURE.md`, `docs/archive/PAYMENT_SYSTEM_INVESTIGATION.md`
  and `docs/archive/CURRENT_SYSTEM_STATE.md` are kept as the record, each headed "HISTORICAL
  (2026-10-21)". `docs/archive/` is the whole removed system plus the older work logs.
- Open es7 infra items from that work (MySQL package purge, rebuild decision) are infra, not site
  work — see `../../security/` and `../../backup-system/restore/`.

### 2026-11-29 — this file rewritten

Added the pointer lines and the index. **Corrected a stale fact**: the removal was recorded as
"repo-side DONE (not yet deployed/committed)" — it is committed (`a4c2b9c`) and live (the old
donation URLs 404, checked today). The April bot migration moved to Archive; the undecided
ClickForCharity presentation is now its own dated section rather than a line inside "open work".
The `username` gotcha, the JWT pattern and the changelog/deploy procedure are unchanged.

*Last updated: 2026-11-29*
