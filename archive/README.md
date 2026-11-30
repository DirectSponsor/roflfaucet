# archive/

Dead code kept for reference. **Nothing here is deployed** — the web root is `site/`, and
`deploy.sh` only syncs `site/`, so these files are out of reach of the live site.

- `migrate-to-5tier.php` — the October 2025 balance migration, moved out of `site/scripts/` on
  2026-11-30 because it sat at a publicly reachable URL with no guard.
- `avatar-upload-secure.php` — an unused duplicate of `site/api/avatar-upload.php` that wrote
  avatars to the old deploy-exposed path.


- `roflfaucet-2025-12-04.zip` — 993 KB snapshot of the whole web root (`site/`) taken 2025-12-04,
  before work that could have broken things. It still contains files since removed from the live site
  (`FUNDRAISER_SYSTEM.md`, `PROGRESS_REPORT.md`, the analytics debug notes). Was `site-04-12-25.zip`
  in the repo root until 2026-11-30. Verify before trusting it: `unzip -tq`.

Recover the code files with `git log -- <file>`; they were moved, not deleted.
