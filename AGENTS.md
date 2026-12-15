<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Secrets (1Password, cutover done 2026-12-14)

Two vault items, because dev and prod disagree on `EMAIL_FROM`:

- `op://Dev Secrets/optiplex-umbrella-modern/…` — dev (11 keys), template `secrets-1p/env-template.op`
- `op://Dev Secrets/optiplex-umbrella-modern-prod/…` — prod (7 keys), template `secrets-1p/env-template.prod.op`

Templates are committable references only, no values. The legacy plaintext
`.env`/`.env.production` are **deleted** — the rendered files are the live source.

- Render targets: `~/.config/umbrella-modern/secrets.env` (dev) and
  `~/.config/umbrella-modern/production.env` (prod), both mode 600.
- Render/rotate: `bash ~/Projects/infra/optiplex-management/secrets-1p/render.sh umbrella-modern`
  (and `…-prod` variant via the same script; see its README)
  (`op` CLI at `~/.local/bin/op`; token at `~/.1password-svc-token`).
- **Compose invocation (must pass `--env-file`; there is no auto-loaded `.env`):**
  - dev: `docker compose --env-file /home/ubuntu/.config/umbrella-modern/secrets.env -f compose.yml …`
    (Makefile `up/down/reset/logs/ps/import-content` already carry it via `$(ENV_FILE)`)
  - prod: `docker compose --env-file /home/ubuntu/.config/umbrella-modern/production.env -f compose.prod.yml …`
- Consumers of the dev file: `bin/doctor`, `bin/migrate-fts` (both repointed;
  `migrate-fts` still falls back to a legacy `.env` if present).
- `dev-docs/production.md` documents the prod invocations with the rendered path.
- **NEVER run `docker compose down` here.** `caddy-optiplex` declares
  `umbrella-modern_default` as an **external** network; `down` removes it and
  takes the reverse proxy with it (verified in
  `infra/caddy-optiplex/docker-compose.yml` lines 33-34). Use
  `up -d --force-recreate` only.
- Untracked `compose.prod.yml.back` still exists (operator to decide).
