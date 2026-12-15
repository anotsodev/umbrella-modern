<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Secrets (1Password, cutover pending)

Two vault items, because dev and prod `.env` disagree on `EMAIL_FROM`:

- `op://Dev Secrets/optiplex-umbrella-modern/…` — dev (`.env`, 11 keys), template `secrets-1p/env-template.op`
- `op://Dev Secrets/optiplex-umbrella-modern-prod/…` — prod (`.env.production`, 7 keys), template `secrets-1p/env-template.prod.op`

Templates are committable references only, no values. The legacy plaintext
files are **still the live sources** — not yet cut over.

- Render targets: `~/.config/umbrella-modern/secrets.env` (dev) and
  `~/.config/umbrella-modern/production.env` (prod), both mode 600.
- Render/rotate: `bash ~/Projects/infra/optiplex-management/secrets-1p/render.sh umbrella-modern`
  (and `…-prod` variant via the same script; see its README)
  (`op` CLI at `~/.local/bin/op`; token at `~/.1password-svc-token`).
- Cutover recipe: `infra/optiplex-management/secrets-1p/README.md`. Don't
  delete the legacy files until each consumer is repointed and verified.

## Cutover task (this workspace's next action)

Queued as **step 6 of 7**. When the operator says "cut over", do ONLY this
workspace, then stop and report.

- **Neither compose file uses `env_file:`** — both interpolate `${VARS}`.
  - Dev (`compose.yml`): vars come from the auto-loaded `.env`.
  - Prod (`compose.prod.yml`): `--env-file .env.production -f compose.prod.yml`
    (documented on line 2 of that file).
- Cutover = pass the rendered files at invocation:
  - dev: `docker compose --env-file /home/ubuntu/.config/umbrella-modern/secrets.env …`
  - prod: `docker compose --env-file /home/ubuntu/.config/umbrella-modern/production.env -f compose.prod.yml …`
- Update the Makefile / docs / AGENTS that record those invocations, or the
  next bring-up silently falls back to the deleted files.
- **NEVER run `docker compose down` here.** `caddy-optiplex` declares
  `umbrella-modern_default` as an **external** network; `down` removes it and
  takes the reverse proxy with it (verified in
  `infra/caddy-optiplex/docker-compose.yml` lines 33-34). Use
  `up -d --force-recreate` only.
- Verify: web 200 and DB connects.
- Then: delete `.env` and `.env.production`, tick row 6 of the status table in
  `../../infra/optiplex-management/secrets-1p/README.md`, run
  `python3 ../../infra/optiplex-management/secrets-1p/migrate.py verify`,
  commit + push. Ask the operator before deleting the untracked
  `compose.prod.yml.back`.
- Full recipe: `../../infra/optiplex-management/secrets-1p/cutover-prompt.md`
