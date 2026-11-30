# ROFLFAUCET - Master TODO List

*Last updated: 2026-11-30*  
*Auto-managed by AI assistant based on notes from: `aa-new-issues-requests`*

> **2026-10-21:** the project/fundraiser/donation system described below was removed from roflfaucet and now lives on directsponsor.net. See donations-removal.md.

---

### OPEN DECISION — how to show the charity donations (undecided since 2026-10-21)

- **How to show the charity donations on roflfaucet — undecided since 2026-10-21.** The old on-site
  system is gone; the replacement is the ClickForCharity Coinos wallet, which donates to projects on
  directsponsor.net, logged in as user `clickforcharity` with notes containing "clickforcharity".
  Those payments are already public in that account's HTML file, so no API or webhook is needed
  here. Nothing links to them from roflfaucet yet; whether to link, where, and in what words is
  still open. Background in `donations-removal.md`.

---

## 🔜 DEFERRED — mobile navigation is a separate, hand-kept copy (2026-11-29)

**Do not start this until the whole `~/work` tidy-up is finished** — Andy's call, 2026-11-29.

At ≤700px `site/main.css` hides **both** `.header-center` and `.header-right`
(`display: none !important`). The phone version therefore shows only the hamburger and
`.mobile-nav`: 🚰 Faucet, 🎮 Games, ℹ️ About. There is **no login button and no account menu**, so
phones get no Profile, Levels, Inbox or Logout — the `🏆 Levels` item added 2026-11-29 reaches
desktop only. `.mobile-nav` is a second, hand-maintained copy of the same links inside
`includes/nav.html`, so every nav change has to be made twice or the two silently diverge. (The
comment there saying the auth button "will be added dynamically by JavaScript" is stale — nothing
injects it; only `.guest-only` / `.member-only` visibility is toggled, in
`site/scripts/site-utils.js:300-310`.)

**Likely approach** — mostly CSS, as Andy expected: stop hiding `.header-right` at mobile width
and let the existing member/guest dropdown serve both layouts, and collapse `.header-center`
behind the `#mobile-menu-toggle` checkbox instead of keeping `.mobile-nav`. That deletes the
duplicate list, so one edit covers both versions.

**Watch out:** header layout between 320px and 700px; dropdown width and positioning in a narrow
viewport (the account menu will be the widest thing in the header); the `.guest-only` /
`.member-only` toggle assumes both containers exist; and the mobile rules under `nav .dropdown*` in
`main.css` assume the dropdowns live inside a `nav` element. Test signed in and signed out at
360px and 390px.

---

## 🔜 PLANNED — bots: pm2 → systemd, then possibly no Node at all (2026-11-30)

**Not started. Needs root on the Orange Pi.** Why it is worth doing: `AGENTS.md` (Bots).

**The point.** pm2 is a Node program doing what systemd already does on that box (start at boot,
restart on crash, logs). It is the only reason Node is on the Pi for the bots, and the only service
there with a version split. Two unit files remove pm2, the split, and the Node requirement — one
fewer daemon and one fewer package ecosystem to keep current.

### Verified on the box, 2026-11-30 (read-only)

| Fact | Value |
|---|---|
| Bots | `anzar` and `roflbot`, both **online**, 21h uptime, 0 restarts |
| Command | `python3 /home/andy/roflbot/anzar_rainbot.py` and `…/roflbot_http.py` |
| Working dir | `/home/andy` (pm2's `pm_cwd`) — **not** `/home/andy/roflbot` |
| Env | none beyond the inherited shell env + pm2's own (`PM2_HOME` etc.) — nothing to port |
| Node | `node` **v20.19.4** in `/usr/bin`, npm alongside |
| pm2 | `/usr/bin/pm2` **6.0.13** (what `pm2-andy.service` resurrects) vs in-memory **7.1.2** from `~/.npm-global` |
| Other Node users | **none** — no node processes, and only `pm2-andy.service` mentions node. npm globals: `pm2@7.1.2` only (Gemini CLI + `@google/generative-ai` removed 2026-11-30) |
| Docker | nothing running on the Pi |

### Phase 1 — two systemd units (the whole migration)

`/etc/systemd/system/anzar.service` (same for `roflbot`, with `roflbot_http.py`):

```ini
[Unit]
Description=ROFLFaucet Anzar rainbot
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=andy
WorkingDirectory=/home/andy
Environment=PYTHONUNBUFFERED=1
ExecStart=/usr/bin/python3 /home/andy/roflbot/anzar_rainbot.py
Restart=always
RestartSec=10
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now anzar roflbot
systemctl disable --now pm2-andy          # stop pm2 resurrecting at boot
pm2 delete anzar roflbot                  # as andy; ~/.pm2/dump.pm2 is the rollback
```

Keep `WorkingDirectory=/home/andy` exactly as pm2 had it: if a bot opens a relative path, changing
the cwd changes where it writes. One grep for `open(`/`Path(` with a relative argument before
switching settles it.

### Acceptance (all of these, not just "it started")

1. `systemctl status anzar roflbot` → active (running), and `journalctl -u anzar -n 20` shows real
   activity, not just the banner — `PYTHONUNBUFFERED=1` is what makes lines appear promptly.
2. The hourly rain cycle fires at :30 and reaches the site; a chat message gets a reply (3 s polling).
3. `systemctl restart roflbot` brings it back with no duplicate replies — the one-instance-only
   property pm2 gave for free.
4. **Reboot the Pi**: both units return, nothing tries to start pm2.
5. Leave it a week; `journalctl` shows no restart loop.

### Rollback

```bash
systemctl disable --now anzar roflbot
pm2 resurrect              # from ~/.pm2/dump.pm2, then re-enable pm2-andy
```

### Phase 2 — remove Node and pm2 (only after Phase 1 has been stable)

1. `dpkg -S /usr/bin/node` to see how Node arrived (probably a NodeSource apt package, so `apt
   remove` is the exit; a tarball install means deleting `/usr/bin/node` and `/usr/lib/node_modules`).
2. ~~Decide about the npm globals~~ **Done 2026-11-30:** the Gemini CLI and `@google/generative-ai`
   are removed (Andy stopped using it) — 581 packages, ~446 MB freed (`~/.npm-global` 463M → 17M),
   `~/.gemini` deleted. pm2 is now the only npm global, so after Phase 1 **Node has no purpose on
   that box** and Phase 2 can run on its own.
3. Remove pm2: `npm rm -g pm2`, then delete `/usr/lib/node_modules/pm2`, `/usr/bin/pm2`,
   `/etc/systemd/system/pm2-andy.service`, `~/.pm2` and `~/.npm-global/bin/pm2`, then `systemctl
   daemon-reload`.
4. Re-check `ps -eo args | grep -i node` and `ss -ltnp` for a week. Nothing on that box needs Node
   once the bots are units.

### Gotchas

- **Never run `pm2 update`** while the bots matter: it empties the process list and leaves both dead
  (recover: `pm2 save`, `pm2 resurrect`). Written up in `AGENTS.md` (Bots).
- Don't "fix" the version split by upgrading pm2 if this is going ahead — that is a stopgap for the
  reboot risk, and Phase 1 removes the question entirely.
- Same trap as any supervisor: a bot that dies instantly plus `Restart=always` is a restart storm.
  `RestartSec=10` and systemd's start limit stop the spin; check `journalctl` rather than assuming.
- The repo still carries the old Node bots (`bots/roflbot/*.js`, `roflbot-nodejs-backup.tar.gz`).
  Nothing loads them — archive them in the same pass so the folder stops suggesting Node is live.

---

## 🧹 Repo tidy backlog (2026-11-29)

Roflfaucet grew while being built with AI assistance, so debugging notes, migration records and
design docs sit beside the code. Work through this after the `~/work` docs pass; nothing here is
urgent unless marked.

### ✅ Done in the 2026-11-29 sweep

- `site/ANALYTICS-DEBUG-CONTEXT.md` — deleted from the web root. It was publicly downloadable
  (`https://roflfaucet.com/ANALYTICS-DEBUG-CONTEXT.md`, 7.4 KB) and identical to the copy at the
  repo root, which stays.
- `site/GAME-STATS-PROGRESS.md` — moved to `docs/`; also was publicly downloadable.
- `site/api/reset-user-files.php` — deleted. It took `user_id` straight from the request body with
  no session check and unlinked `site/userdata/…`, a directory that does not exist (real data is
  in `/var/roflfaucet-data/`), so it answered 200 and deleted nothing — but it was one directory
  away from being a remote data wiper and it broke the Auth rule in `AGENTS.md`. No references
  anywhere, no access-log hits.

### ✅ Root `.md` — triaged 2026-11-30 (23 of 23)

Nothing was deleted; everything moved, so it is all still on disk and in git history. Root now
holds four files: `README.md`, `AGENTS.md`, `TODO.md`, `donations-removal.md`.

| Moved to | Files |
|---|---|
| `docs/` (still-useful reference) | `JWT_SECURITY_ANALYSIS.md` (backs the Auth rule), `SERVER_COMPROMISE_ANALYSIS.md` (the threat behind read-only JWTs), `AI_WORKFLOW.md`, `ai-services-research.md`, `POKER_GAME_DESIGN.md`, `BITCOIN_PRICE_GAME_DESIGN.md`, `MANIPULATION_DETECTION_STRATEGY.md` |
| `docs/archive/` | **removed donation system** — `DONATION_SYSTEM_ARCHITECTURE.md`, `BITCOIN_LIGHTNING_PAYMENT_SYSTEM.md`, `FINANCIAL_REPORTING_SYSTEM.md`, `PAYMENT_SYSTEM_INVESTIGATION.md`, `CURRENT_SYSTEM_STATE.md`, plus `PROJECT_DONATIONS_SYSTEM.md`, `PROJECT_ALLOCATION_SYSTEM.md` · **completed-work logs** — `CLEANUP_COMPLETED.md`, `COINS_BALANCE_SYSTEM_SECURITY_FIX.md`, `BALANCE-MIGRATION-CLEANUP.md`, `ANALYTICS-DEBUG-CONTEXT.md`, `CHANGELOG-INSTRUCTIONS.md`, `GAME-STATS-PROGRESS.md` · **stale context dumps** — `context.md`, `CONTEXT-image-upload-drafts.md` |

Also done the same day:

- `bots/` — `PYTHON-MIGRATION-GUIDE.md`, `QUICK-REFERENCE.md`, `AI-INTEGRATION-NOTES.md` →
  `bots/docs/`; `MIGRATION.md`, `PYTHON-CONVERSION-CHECKLIST.md`, `CHANGES.md`, `GEMINI-STATUS.md` →
  `bots/archive/`.
- `site/scripts/migrate-to-5tier.php` → `archive/`, and **deployed 2026-11-30** so the live copy is
  gone. It had been publicly reachable with no guard (200; creates directories and writes into
  `/var/roflfaucet-data/`). `deploy.sh --auto` took local + remote backups and `rsync --delete`
  removed it; `/scripts/migrate-to-5tier.php` now answers **404** and the file is absent from es7.
- `site/api/avatar-upload-secure.php` → `archive/`, removed from es7 in the same deploy (**404**).
  Same 240 lines as `avatar-upload.php` except it wrote to `site/userdata/avatars/` instead of
  `/var/roflfaucet-data/avatars/` (the old, deploy-exposed path). `profile-edit.html` calls
  `avatar-upload.php`, so the surviving file is the correct one.

Still open here:

1. ✅ **`site/test-visibility.html` deleted 2026-11-30.** It was a Page Visibility API harness added
   2025-11-20 while building the refresh-on-tab-focus behaviour; that behaviour now lives in
   `scripts/unified-balance.js` (2 listeners) and `scripts/site-utils.js`, nothing linked the page,
   so it was a leftover. Removed and deployed — 404 live.
2. ✅ `site-04-12-25.zip` → `archive/roflfaucet-2025-12-04.zip` (2026-11-30). A 993 KB snapshot of the
   web root taken 2025-12-04 before risky work; `unzip -tq` clean. Still tracked, never deployed.
3. pm2 still has a 6.0.13 install on the Orange Pi that `pm2-andy.service` boots with; see the Bots
   section of `AGENTS.md`.

## 🎉 RECENT COMPLETION: Project Image System Migration (2025-11-09)

**✅ COMPLETED: Protected Image Storage with Apache Alias**
- Project images moved to `/var/roflfaucet-data/projects/{username}/images/` (protected from deployments)
- Avatar directory created at `/var/roflfaucet-data/avatars/` (protected from deployments)
- Apache Alias configured to serve protected images via public URLs
- Image upload API updated to save to user-specific directories
- Project API updated to search user directories and return correct Apache Alias paths
- Fundraiser page image display fixed with responsive sizing (max-height: 500px)
- PHP 8.1 configuration fixed in Apache (was still referencing dead PHP 7.4)
- Apache config management improved (proper symlinks from sites-enabled to sites-available)
- All project creation, editing, and public viewing working correctly

**Architecture:**
- **Protected data**: `/var/roflfaucet-data/` - never touched by deployments
- **Apache Aliases**: 
  - `/project-images/` → `/var/roflfaucet-data/projects/`
  - `/images/avatars/` → `/var/roflfaucet-data/avatars/`
- **User directories**: Projects organized by username in `projects/{username}/active/` and `completed/`

---

## ✅ RECENT COMPLETION: JWT Write-API Security Fix (2026-07-01)

Write APIs were accepting `user_id` from POST/GET params with no auth check — any client could impersonate any user.

**Fixed files:**
- `site/session-bridge.php` — JWT secret now read from `/etc/jwt-secret` (was hardcoded wrong value)
- `site/api/write_balance.php` — session check + `$_SESSION['user_id']`; ignores POST body `user_id`
- `site/api/save-level.php` — session check + `$_SESSION['user_id']`
- `site/api/simple-profile.php` — POST write actions + admin search use session; GET reads unaffected

**Pattern:** session-bridge.php validates JWT once on page load → sets `$_SESSION`; write APIs check session only (no per-request crypto — important at scale).

**Known exception:** `simple-chat.php` — bots write to it without sessions; separate concern.

---

## 🔥 NEW PRIORITY ISSUES

### 🚨 ISSUE-024: Slots Allow Play at Zero/Negative Balance
**Priority: HIGH (coin integrity)**
**Status: NEW**
**Reported: 2026-11-02**

**Problem:**
A disposable test account played slots at 0 balance and the balance went
negative (-10, -20…) instead of the game refusing play. The balance check
either isn't running or is comparing the wrong value before a spin.

**Context (not the bug):** bet amount persisted at 10/play from the other
account's localStorage — known localStorage quirk, accepted, not part of
this issue.

**To investigate:** which layer should refuse the play — client-side
check in the slots JS, or server-side in `write_balance.php`/
`update_balance.php` when the debit would exceed balance. Suspect
regression: when did spins stop checking? Check git history on the slots
game files + balance APIs.

### ISSUE-025: localStorage leaks across account switches (+ role schema drift)
**Priority: MEDIUM (confusing UI, not a security hole — server checks hold)**
**Status: NEW**
**Reported: 2026-11-02**

**Problem:**
After switching to a new "disposable" account in the same browser, the
user menu showed **Admin** and the role-management UI appeared. Verified:
the disposable profile has `global_roles:[]` / `site_roles:{}` — it is
NOT admin; `manage_roles` correctly requires session + 'admin' in the
requester's profile file.

**Two underlying bugs:**
1. `user-roles.js` reads `user_roles` from localStorage as a cache before
   fetching fresh — localStorage is per-browser, so the previous account's
   roles leak into the new account's UI. Same class of bug as bet amounts
   persisting (see ISSUE-024 context). Fix: clear or key account-scoped
   localStorage on login/account switch (`user_roles_{combinedUserId}`).
2. **Schema drift:** `user-roles.js` + `simple-profile.php` read
   `profile.roles`, but profiles now store `global_roles`/`site_roles`.
   Role fetch finds nothing → always defaults to member → the client
   role layer is dead code except the stale-cache path. Reconcile schema
   when re-enabling roles.

### 🚨 ISSUE-023: Balance Not Syncing When Switching Pages (Slots → Faucet)
**Priority: HIGH (User-Visible Bug)**  
**Status: PARTIALLY FIXED — needs revert + proper approach — 2026-07-01**

**Problem:**
After playing slots, balance shown on faucet page is still behind. Two test results:
- Before session-init fix: completely stale (old balance)
- After session-init fix (2026-07-01): closer but still ~90 coins off (e.g. slots=16970, faucet=16880)

**Architecture note:**
Balance goes directly to auth server (`auth.directsponsor.org/api/update_balance.php`) — Syncthing was abandoned as too complex. `write_balance.php` is a proxy that forwards to the auth server.

**Root cause of JWT regression:**
The JWT security fix added `$_SESSION` checks to `write_balance.php`. But roflfaucet pages are static HTML — PHP sessions are never established on page load. So every flush to `write_balance.php` was silently 401-ing.

Attempted fix (session-init.php) got us closer but the race condition (faucet page reads balance before slots flushes) suggests a deeper issue — possibly the flush isn't completing before navigation, or the auth server isn't reflecting the update fast enough.

**Plan: revert write_balance.php JWT changes**
The session-based auth was the right idea but roflfaucet's static-HTML architecture doesn't support it cleanly. The real security lives server-side (roflfaucet server → auth server). Reverting `write_balance.php` to the pre-fix version (accept `user_id` from POST body, proxy to auth server) restores working behaviour.

- `save-level.php` and `simple-profile.php` session checks can stay — they don't affect the balance issue
- `session-init.php` can stay (harmless, may be useful later)

**Action items:**
- [x] Reverted `site/api/write_balance.php` to pre-JWT version — balance sync working again (2026-07-03)
- [x] **Shared server secret added (2026-07-03)** — auth server `update_balance.php` now requires `/etc/ds-balance-secret`; roflfaucet + clickforcharity `write_balance.php` read and send it. External calls return 403. Secret stored in `/etc/ds-balance-secret` on es3-auth and es7-roflfaucet.
- [x] `sessionReady` gate removed from `flushNetChange()` — write_balance.php no longer needs sessions; `initSession()` still fires for save-level/profile APIs

---

### ISSUE-022: Update OpenGraph Descriptions for Charity Focus
**Priority: LOW (Content Polish)**  
**Status: NEW**  
**Updated: 2026-01-22**

**Problem:**
OpenGraph descriptions across game pages should emphasize the charity aspect to better communicate ROFLFaucet's mission.

**Current:** "Play casino slots and win UselessCoins on ROFLFaucet"  
**Desired:** "Play casino slots and win UselessCoins for charity on ROFLFaucet"

**Pages to update:**
- [ ] slots.html
- [ ] roll.html
- [ ] wheel.html
- [ ] poker-dice.html
- [ ] games.html (overview)
- [ ] index.html (if applicable)

**Implementation:**
Update `og:description` and `twitter:description` meta tags to include "for charity" messaging.

### ✅ ISSUE-020: Syncthing Migration to systemd
**Status: COMPLETED 2026-01-22**

All 3 servers now run systemd syncthing services (auto-restart, boot-enabled):
- `syncthing-roflfaucet.service` (www-data, `/var/roflfaucet-data/.config/syncthing`)
- `syncthing-hub.service` (apache, `/var/directsponsor-data/.config/syncthing`)
- `syncthing-clickforcharity.service` (www-data, `/var/clickforcharity-data/.config/syncthing`)

95 conflict files cleaned up. Cross-site sync protection implemented (15s timestamp check).

```bash
systemctl status syncthing-roflfaucet.service   # check
systemctl restart syncthing-roflfaucet.service  # restart
```

- [ ] Confirm `roflfaucet-sync.service` (old inotify daemon) is stopped/disabled on es7

### ISSUE-021: Admin Panel on Profile Page
**Priority: HIGH (Admin Feature)**  
**Status: NEW**  
**Updated: 2025-12-07**

**Problem:**
Profile page has an admin panel section with non-functional links. This was likely planned for future implementation.

**Requirements:**
- Make admin panel links functional
- Move user roles management link from user menu (admin) into this panel
- Consolidate admin functions in one location

**Action items:**
- [ ] Review profile page admin panel section
- [ ] Identify all intended admin panel links
- [ ] Implement missing functionality for each link
- [ ] Move user roles management from user menu to admin panel
- [ ] Test admin panel access and permissions
- [ ] Update navigation structure

### ✅ ISSUE-018: Balance Manipulation Detection System
**Priority: MEDIUM (Fraud Detection)**  
**Status: PHASE 1 COMPLETED - SIMPLE ANALYTICS IMPLEMENTED**  
**Updated: 2025-11-27**

**✅ Phase 1 Complete: Simple Analytics-Based Detection**
- **Simplified approach**: Focus on low-level users with rapid balance growth
- **Detection triggers**:
  - Level 1-3 users earning >200 coins/hour
  - Level 1-3 users exceeding daily earning limits (500/800/1200 coins)
  - Balance mismatches >50 coins (lower priority)
- **Implementation**: Integrated with existing analytics system
- **Dashboard**: Real-time admin interface at `/manipulation-dashboard.html`
- **Game integration**: Simple `checkManipulation(gameCost)` function for games

### ISSUE-016: Time-on-Site Leaderboard System
**Priority: MEDIUM (Engagement Feature)**  
**Status: PLANNING**  
**Source: aa-new-issues-requests (lines 10-16)**

**Goal:**
Implement time-on-site tracking with monthly leaderboards to increase engagement and provide SEO/advertiser value.

**Requirements:**
- **Time tracking**: Points per second spent on site (like jigsaw.build)
- **Monthly reset**: Leaderboards start fresh each month so new users can compete
- **Unobtrusive UI**: Small counter in user menu with link to leaderboard page
- **Rewards system**: Badges, coins, or bonus % multipliers for activities
- **Point sources**: Could aggregate from multiple activities (coins earned, games played, sites visited)

**Technical Considerations:**
- **Guest tracking**: Use localStorage for visitors
- **Member tracking**: Need efficient server-side updates without constant polling
  - Option 1: Update on page unload/tab close events
  - Option 2: Use existing page stats that track time-per-page
  - Option 3: 10-second polling interval (evaluate performance impact)
- **Data efficiency**: Leverage existing analytics rather than new constant connections

**Related Features:**
- Existing leaderboard documentation (needs to be located)
- Real-time update system for leaderboards (previously documented)
- Multi-site point aggregation (ClickForCharity, WRC, ROFLFaucet)
- Point breakdown by source (which game, which site, etc.)

**Implementation Tasks:**
- [ ] Research existing leaderboard documentation
- [ ] Design point calculation system (time + activity aggregation)
- [ ] Choose efficient server update mechanism (evaluate polling vs. event-based)
- [ ] Create monthly leaderboard with auto-reset
- [ ] Add unobtrusive counter to user menu
- [ ] Implement reward system (badges/coins/multipliers)
- [ ] Build leaderboard display page with real-time updates
- [ ] Test performance impact of chosen tracking method

### ✅ ISSUE-017: Profile & Sync System Documentation Consolidation
**Priority: MEDIUM (Documentation)**  
**Status: RESOLVED (2025-11-14)**  
**Source: aa-new-issues-requests (lines 19-24)**

**Resolution:**
Sync system implementation is complete and documented in `/home/andy/work/sync-system/`:
- `FILE_SYNC_STRATEGY.md` - Complete technical specification
- `DEPLOYMENT_GUIDE.md` - Step-by-step deployment instructions
- `README_SYNC.md` - Quick reference guide
- Live implementation with `inotify + rsync` daemons
- Active systemd services on all servers

Outdated documentation files removed:
- ❌ `PROFILE_SYNC_SYSTEM.md` (archived, implementation superseded)
- ❌ `SMART_SYNC_README.md` (archived, implementation superseded)
- ❌ `UNIFIED_SYNC_SYSTEM.md` (archived, API design abandoned)

**Source of Truth:** `/home/andy/work/sync-system/` - Hub-and-spoke file sync with inotify + rsync

---

## 🎉 MAJOR ACHIEVEMENT: DATA MIGRATION COMPLETE (2025-10-12)

**✅ COMPLETED: Full Data Directory Separation**
- Live data moved to `/var/roflfaucet-data/` (secure, separate from deployments)
- All APIs updated with new data directory paths
- Webhook system fully operational with proper logging
- Payment confirmations working end-to-end
- Deployment script created with backup rotation
- System architecture now production-ready and maintainable

**Next Steps:** Continue with issue list below

### ISSUE-019: Nostr Bridge for Community Content
**Priority: LOW (Strategic Community Feature)**  
**Status: PLANNING**  
**Source: aa-new-issues-requests (lines 25-27)**

**Goal:**
Leverage Nostr's native social features (replies, likes, zaps/tips) instead of building a custom forum. Nostr user "roflfaucet" posts community memes/GIFs/videos to Nostr, and DirectSponsor.net bridges those posts back to display on the site. This gives us social functionality for free while reaching the broader Nostr audience.

**Why Nostr Bridge (vs custom forum)?**
- **Less code**: Nostr already has replies, likes, zaps (tips) - no custom implementation needed
- **Wider reach**: Posts on Nostr reach crypto community naturally (viral memes)
- **Dual presence**: Content appears on both DirectSponsor.net AND Nostr natively
- **User economy**: Zaps provide direct creator rewards (not limited to coin rewards)
- **Network effect**: All relays carry the content - decentralized discovery
- **SEO/traffic**: Quality UGC spreads organically across Nostr clients

**How It Works:**
1. Users submit meme/GIF/video via DirectSponsor.net interface
2. Content posted to Nostr via "roflfaucet" user account (our node)
3. Bridge displays Nostr posts on DirectSponsor.net gallery
4. Community replies, zaps, and likes happen natively on Nostr
5. Featured/trending posts drive traffic back to site

**Requirements:**
- **Nostr user**: "roflfaucet" account on our node
- **DirectSponsor.net interface**: Simple submit page (image/GIF/video upload)
- **Bridge display**: Show Nostr posts (with replies/zaps/likes) on directsponsor.net
- **Content themes**: Funny, amazing, charity-related "Like Us" (animals doing human things)
- **Incentives**: Optional DirectSponsor coins for community participation, but primary reward is Nostr zaps
- **Moderation**: Filter low-quality content before posting to Nostr

**Strategic Benefits:**
- **Massive reach**: Memes naturally viral on Nostr (organic growth)
- **Zero maintenance**: Nostr handles all social features
- **Revenue friendly**: Zaps flow directly to creators (no coin cost to us)
- **Community building**: Unified identity across DirectSponsor ecosystem + Nostr
- **Brand awareness**: "roflfaucet" memes become recognizable in crypto community
- **Low dev cost**: Bridge is simpler than building forum from scratch

**Implementation Tasks:**
- [ ] Set up "roflfaucet" Nostr user account on our node
- [ ] Create Nostr event publisher (post content to relays)
- [ ] Build content submission interface on DirectSponsor.net
- [ ] Implement content filtering/moderation before Nostr posting
- [ ] Create Nostr event fetcher (retrieve posts, replies, zaps, likes)
- [ ] Design gallery view to display Nostr posts on directsponsor.net
- [ ] Add sorting by engagement (zaps, replies, likes)
- [ ] Implement link to full Nostr post (let users interact on any Nostr client)
- [ ] Optional: Add DirectSponsor coin rewards for featured content
- [ ] Set up moderation tools (block spammers, remove inappropriate content)
- [ ] Test with beta posters
- [ ] Monitor trending content and Nostr reach metrics

**Notes:**
- This is essentially a smart curation + amplification play
- Users can still tip/zap through Nostr (primary reward mechanism)
- DirectSponsor coins are optional bonus, not required
- Potential for viral growth - meme appeal = natural Nostr engagement
- Track Nostr reach as key metric (how many zaps, reposts, etc.)

---

*This file is automatically maintained. Manual edits may be overwritten.*
