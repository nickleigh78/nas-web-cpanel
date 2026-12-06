# Books library: progress ledger
Brief: spike-chilli-network `briefs/BOOKS-LIBRARY-BRIEF.md` (the Helm, 6 Dec 2026). Board #3 `E8.F5`.
Session: "M1 - Opus - nas-web-cpanel - Books Library", launched 6 Dec 2026.
This repo is public: no host names, addresses, share paths or logins here. Those live in the Portainer stack's
variables and on the NAS.

## Goal 1: the library on the server
- [x] **Design confirmed** by Nick, 6 Dec ("Yes books build sounds great").
- [x] **The copy (rule 1)**, 6 Dec 22:02–22:04: the whole `Calibre Library` folder copied into the stack's own folder
  on the NAS, outside every mount the container gets. Checked: 19,798 files each side (5,433 outside Synology's
  `@eaDir` index folders), 3,682,024,532 bytes each side, a full checksum comparison with no differences, and
  `metadata.db` md5 identical. Nothing in the library was changed.
- [x] **The library, read from its own database** (a scratch copy of `metadata.db`): 1,359 books, 477 authors,
  48 series (276 books in a series), 1,346 with a cover (13 have none in calibre itself); formats EPUB 1,355,
  MOBI 1,352, PDF 10, PRC 2, TXT 1; schema `user_version` 26. calibre 9.20 may move the schema on when it first opens
  the library; the copy is the way back.
- [x] **Memory (rule 6)**, 6 Dec 21:57: 7.9 GB total, 4.2 GB available, swap 3.7 GB of 6.8 GB in use. The container is
  capped at 2 GB. Re-check with it running.
- [x] **Stack file:** `catalog/stacks/calibre.yml` + the catalog entry. Image `lscr.io/linuxserver/calibre:v9.20.0-ls437`
  (calibre 9.20.0, which includes `/kosync`; amd64 build checked in the registry). Desktop: HTTPS 8181 on the LAN
  address only, its own login. Content server: container 8081 published on loopback 8086 for the DSM reverse proxy
  only. Library mounted read-write at `/library`; the Books folder read-only at `/import`. PUID 1027 / PGID 100, as
  the media-automation stacks.
- [x] **The container** (Nick's go, rule 2, 6 Dec ~22:00): Portainer stack `calibre`, **up 7 Dec 00:22**. Deployed with
  Portainer's Web editor: this repo's file with the values filled in (Portainer 2.45's Repository method only takes
  a saved git source, so the typed link failed). Checked: desktop HTTPS answers 401 (login required) on the LAN
  address only; the content-server port listens on loopback only; calibre's `library_path` is `/library`.
  Memory with it running, 00:23: 3.7 GB available (was 4.1), swap 3.9 GB of 6.8 GB.
  Nick set the desktop password himself; it never passed through this session.
- Backups (checked 6 Dec): the library's share has weekly snapshots and a monthly Mac-pull mirror (the bulk class),
  not the nightly Orico sync. The stack's own folder (config, users, the copy) is in the `docker` share: frequent
  snapshots plus the nightly Orico sync. Covered, but thinly for a library that now changes; for the close-out list
  (the move to a share of its own after the trip).
- [x] **The content server**, 7 Dec 00:46-01:21 (Nick, in the calibre desktop). The welcome wizard ran (device: Apple
  iPad; the server left off there), then calibre 9.20 opened the library and updated its database (00:46): 1,359 books
  plus calibre's own Quick Start Guide, which the wizard adds (1,360; Nick's to keep or remove). Authors 477, series 48.
  Sharing over the net: port 8081, login required, auth mode basic, run automatically, users `reader` and `admin`
  (both may make changes; neither may change its password from the web). Passwords: *secure* kind, set by pasting
  through the desktop's clipboard panel (Cmd+V into the desktop doesn't reach it), never through this session.
  **Fix needed:** calibre's default `listen_on` (all IPv6 + IPv4) left nothing reachable at the container's address
  (connection reset through the loopback port); `listen_on 0.0.0.0` fixed it (server at the container's bridge
  address, port 8081). Checked from the NAS, 01:21: `/opds`, `/ajax/*`, covers, `/interface-data`, `/mobile`,
  `/browse` answer 401 with `WWW-Authenticate: Basic`; `/kosync/*` answers 401; a wrong login gets 401; `/` serves
  only the empty web-app shell (no library data). The LAN address on the loopback port doesn't answer.
- [ ] **The reverse-proxy entry** (Nick's go): the `books` name over HTTPS to the loopback port.
- [ ] **Loose folders:** ask Nick folder by folder (Kindle Content and Financial first); import with calibre's
  duplicate check.
- [x] **Backups:** in the NAS's backups (bulk class; see the note under the container line). Nothing to tell the Helm now.
- [ ] **Done-test:** the content server lists all 1,359 books with series and covers; the copy checks out; memory
  headroom with the container running.

## Notes
- calibre's manual: "Users that are only allowed read access cannot sync their reading positions." So the reader user
  needs write access for KOReader sync. Its password stays separate from the admin's so a lost device's login can be
  changed alone. Test in goal 2; `koreader-sync-server` is the brief's fallback.
