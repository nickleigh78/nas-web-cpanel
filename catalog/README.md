# Spike-Chilli App Catalog — the custom Softaculous

`templates.json` is a **Portainer App Templates** catalog curated for this NAS. Load
it into Portainer (Settings → App Templates → URL) per `../deploy/portainer/README.md`,
then Portainer's **App Templates** page becomes a one-click installer.

## What's in it (MVP)
- **Multi-container (compose)** — WordPress+MariaDB, Nextcloud+MariaDB
  (`stacks/*.yml`). WordPress here is the same pattern as the mirror sites.
- **Single-container (one-click)** — Uptime Kuma, Vaultwarden, Nginx Proxy Manager,
  Dockge, IT-Tools, Homepage.
- Category **"Spike-Chilli"** tags the items most relevant to this setup (WordPress,
  reverse proxy for `*.spikechilli.local`, dashboard).
- **calibre (books library)** — `stacks/calibre.yml`, the live books library (board #3 E8.F5). The calibre
  desktop in a browser (LAN/VPN only, its own login) plus calibre's content server for the devices
  (OPDS, web reader, KOReader sync), published on loopback for the DSM reverse proxy only. Host paths, the
  LAN address and the login are Portainer stack variables. Ledger: `../briefs/BOOKS-LIBRARY-PROGRESS.md`.
  Built 8 Dec 2026: the devices read it with Readest; their shelf and place sync through Readest's own cloud
  (/kosync kept as a backup). How-to: spike-chilli-network `docs/books-library-howto.md`.

## Roadmap (see ../PLAN.md E3/E5)
- Add the 4 mirror stacks (wp-main, wp-gbr, invoiceninja, spiritof) + Piwigo as
  catalog entries wired to their compose.
- Grow the common-app set; add a search/discovery step (Docker Hub / curated index).

## Live mirrors vs. catalog shells
`wp-*-mirror` / `invoiceninja-mirror` / `spiritof-mirror` entries are fresh-install SHELLS (no real data). The
live InvoiceNinja is the Portainer stack `invoiceninja` (adopted 2026-11-11), deployed from the compose in
`nickleigh-info-local/stacks/invoiceninja/compose.yaml` (the single source; not copied here). It uses an
external `env_file:` (APP_KEY + SMTP), which only works because `deploy/portainer/compose.yaml` bind-mounts
`/volume1/docker/invoiceninja` read-only. Add a similar mount for any future stack with an external env_file.

## Rules
- **No secrets in templates** — only images + env placeholders the user fills at
  install time. Passwords default to `change-me` and must be changed.
- Stackfiles are fetched by Portainer over git, so the repo (or a NAS-hosted copy)
  must be reachable — see the deploy README's public/NAS options.
