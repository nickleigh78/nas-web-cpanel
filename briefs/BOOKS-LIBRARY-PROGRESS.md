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
- [ ] **The container** (Nick's go, rule 2): Portainer stack `calibre` from this repo's file.
- [ ] **The content server** set up in the desktop: port 8081, basic auth, two users (a reader that can sync, and an
  admin), run automatically.
- [ ] **The reverse-proxy entry** (Nick's go): the `books` name over HTTPS to the loopback port.
- [ ] **Loose folders:** ask Nick folder by folder (Kindle Content and Financial first); import with calibre's
  duplicate check.
- [ ] **Backups:** is the library's folder in the NAS's backups? If not, tell the Helm.
- [ ] **Done-test:** the content server lists all 1,359 books with series and covers; the copy checks out; memory
  headroom with the container running.

## Notes
- calibre's manual: "Users that are only allowed read access cannot sync their reading positions." So the reader user
  needs write access for KOReader sync. Its password stays separate from the admin's so a lost device's login can be
  changed alone. Test in goal 2; `koreader-sync-server` is the brief's fallback.
