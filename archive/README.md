# archive/

Dead code kept for reference. **Nothing here is deployed** — the web root is `site/`, and
`deploy.sh` only syncs `site/`, so these files are out of reach of the live site.

- `migrate-to-5tier.php` — the October 2025 balance migration, moved out of `site/scripts/` on
  2026-11-30 because it sat at a publicly reachable URL with no guard.
- `avatar-upload-secure.php` — an unused duplicate of `site/api/avatar-upload.php` that wrote
  avatars to the old deploy-exposed path.

Recover either with `git log -- <file>`; they were moved, not deleted.
