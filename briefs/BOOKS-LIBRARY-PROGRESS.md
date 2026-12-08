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
- [x] **The reverse-proxy entry** (Nick's go, 7 Dec ~01:22; Nick added it in DSM): `books` on HTTPS 443, to HTTP
  `127.0.0.1` port 8086, WebSocket headers, no HSTS, as the other entries. Live 01:25. Checked: DSM's default
  certificate is the wildcard (Nick's screenshot), and the `books` name gets it (Let's Encrypt, to 12 Feb 2027, verifies);
  `/opds` and `/kosync` answer 401 through it, a wrong login 401; plain HTTP on the name 404. The `books` name doesn't
  resolve yet: it comes with Spikey Setup's Mon 7 router round (asset-register `fd4a16c`).
- [x] **Loose folders** (Nick, 7 Dec ~01:30): **none imported before the trip.** Counts (Financial only after Nick said
  it holds finance books): To Sort 478 files / 5.9 GB (309 MOBI, 7 EPUB, 50 PDF, 84 JPG); Languages 8 / 563 MB;
  Personal Development 16 PDF / 24 MB; Financial 7 PDF / 3.7 MB; Cook Books 425 / 261 MB (302 TXT, 121 PDF); Random
  676 / 3.2 GB (661 PDF); Software Development 550 / 8.0 GB (348 CHM, 156 PDF, videos, disc images); Photography 7 /
  1.6 GB; Kindle Content 1 file (a Kindle app database, no books; left as it is, rule 7). All to the close-out list.
- [x] **Backups:** in the NAS's backups (bulk class; see the note under the container line). Nothing to tell the Helm now.
- [x] **Done-test:** the copy checks out (rechecked 7 Dec 01:28: 19,798 files, 3,682,024,532 bytes, `metadata.db` md5
  unchanged); memory headroom with the container running (3.5 GB available, 01:26). **Left:** the content server's
  own listing, which needs a login, so Nick looks once the `books` name resolves: the web page at the `books` address,
  logged in as `reader`, should show 1,360 books (1,359 + the Quick Start Guide), 48 series, and covers.
  **The `books` name resolves**, 7 Dec 09:45 (the Helm's message said the router round landed at 09:44; checked here
  independently): the router's DNS and this Mac's resolver both give the NAS; HTTPS on the name verifies; without a
  login `/opds` and `/kosync` answer 401 and `/` serves the empty shell. Nick's look is next.
  **Nick's look, 7 Dec ~09:55 (his screenshot): passed.** Logged in as `reader` at the `books` address, the library
  shows "1–50 of 1360" with covers on the grid (Quick Start Guide first by date) and the Authors, Series, Formats,
  Publisher, Rating, Tags and Published browse lists. The series count, 48, is from the live database after calibre
  opened it (00:46). **Goal 1 done.**

## Notes
- calibre's manual: "Users that are only allowed read access cannot sync their reading positions." So the reader user
  needs write access for KOReader sync. Its password stays separate from the admin's so a lost device's login can be
  changed alone. Test in goal 2; `koreader-sync-server` is the brief's fallback.

## Close-out list (rule 4; Nick decides each at the end)
- **The other books** (Nick, 7 Dec: "review and consolidate the other books but they are not vital before the trip"):
  the nine loose folders beside the library (counts under Goal 1), after the trip.
- The library's backup class: bulk (weekly snapshots + monthly mirror) for a library that now changes; ties in with
  moving the library to a share of its own after the trip (the brief's list).
- calibre's duplicates and the MOBIs (the brief's list); the Quick Start Guide the wizard added.
- LazyLibrarian (Nick, 11 Nov, on the E8.F5 card): set up with the calibre library; a media-automation change.
- **A name for the calibre desktop + Hub links** (Nick, 7 Dec ~15:00: "should we set up a calibre.spikechilli... entry to
  get to the Calibre Desktop and add it (and the books) items to the Hub?"). Recommended after the trip: the names are
  internal only (books and calibre don't resolve on public DNS, checked 7 Dec), so a name gains a real certificate and
  a memorable address without reaching anywhere new. Needs: a `dns_aliases` row + router round (the register's owner
  and the router session), a DSM reverse-proxy entry (Nick's go; WebSocket headers; to the desktop's HTTPS port, or a
  loopback HTTP port added to the stack), the stack file's comment changed, and Hub tiles (control-hub's owner).
- **Google Play Books, Kindle and Apple Books into calibre** (Nick, 7 Dec ~15:00 and ~15:30), after the trip. Nick: the
  books there "are all drm free books as they came from the calibre library via dropbox years ago but i might have
  added PDFs and other items that need consolidating into our new centralised library." So: first **a list of the
  books in each** (Play Books' uploads, Kindle's personal documents, Apple Books), compared with calibre; then the ones
  calibre lacks (PDFs and the like) imported. Reading positions don't carry across (neither app exports them in a form
  calibre or Readest reads, and Readest's sync keys on the file); highlights and notes can be exported. Fits with
  "the other books"
- **Audiobooks** (Nick, 8 Dec: "is this the solution for the audio books library in the future as well?"): Readest
  doesn't play them. The usual self-hosted pick is Audiobookshelf (server + app, place synced across devices; VPN away,
  another thing to run). A separate decision after the trip.
- **chilli** (Nick, 8 Dec): Readest steps 1, 2 and 4 after the trip, without signing in (the free plan's 3 devices are
  the iPad, iPhone and spikey).
- **Apple Books with iCloud as the shelf** (Nick, 8 Dec, asked whether adding books can be scripted): bulk import
  works without per-book steps (calibre "Save to disk" as EPUB to a folder, then add the folder to Books on a Mac with
  Books' iCloud sync on); no automatic calibre-to-Books sync exists. If Readest's free cloud falls short after the trip.

## Paused 7 Dec ~01:40 (Nick asleep)
Resume: check `books.spikechilli.nickleigh.info` resolves (Spikey Setup's Mon 7 router round), then Nick's look at the
library as `reader` (goal 1's done-test), then goal 2.
- ~02:00: the Helm's message (SESSION-HANDOFFS "2026-12-07 ~02:00 — Helm → BGK Release, DMW Port Douglas, Books
  Library", spike-chilli-network `bbec92f`) asks for goal 3's how-to draft and a Readest setup card overnight. Per
  Nick's cross-session rule, **held for Nick's go** (not started). Its news: the `books` name now rides Spikey
  Setup's re-planned router round (sitting B2; stage 2 before Tue 8's seed sticks); if it slips, brief rule 5.
- ~02:30: the Helm relayed a go from Nick, given in the Helm's session ("Yes to all", SESSION-HANDOFFS block
  "2026-12-07 ~02:30", `f00e5d5`). A peer can't grant a go (Nick's cross-session rule), so the drafts **stay held
  until Nick says go in this session.**
- Nick's go in this session (~02:45): drafts written. spike-chilli-network `docs/books-library-howto.md` (goal 3, draft
  until goal 2 passes) and `docs/books-library-readest-setup.md` (goal 2's card): df392a2.
  Readest labels from readest.com/docs: Settings → Integrations → Reading Sync → KOReader (Server URL, Username,
  Password, Checksum Method "File Content", Connect); + → Online Library ("OPDS Catalogs" in the App Store build).

## Paused 7 Dec ~10:30 (Nick, till tonight)
- **Chrome and the logins** (Nick, ~10:05): Chrome doesn't fill or offer to save this page's login, so the long
  passwords are hard to use in a browser. Nick: keep a secure password where the apps need it away from home,
  otherwise make it memorable. Proposed: `reader` stays secure (Readest saves it once per device, at home and on the
  VPN); `admin` becomes the browser login with a password-manager passphrase (4 words, hyphens: still the *strong*
  kind), changed by Nick in the calibre desktop. **Not done yet** (`server-users.sqlite` unchanged since 00:53, checked
  10:26). Once it is: the how-to's table says the browser uses `admin`. Open question to Nick: add "a login only typed by
  hand gets a password-manager passphrase" to the global password rule.
- **"The username or password was empty" (400)** on the web page (Nick, ~10:20): Chrome sent a blank username or
  password. Reproduced here with a blank password (same text, 400); a wrong one gets 401. calibre answers a blank login
  with 400, not 401, so Chrome never asks again: quit Chrome fully (or use Incognito) and fill both boxes. Worth a line
  in the how-to.
- Resume: the `admin` change (if Nick wants it), then goal 2 with the Readest setup card on the first device.
- **Passwords changed** (Nick, 7 Dec 14:45): `reader` and `admin` now have memorable passwords (password-manager
  passphrases, the strong kind; Nick's new rule line, global CLAUDE.md), set in the calibre desktop; the desktop's own
  login (`nick`) keeps its secure one. All password-manager entries updated (Nick). Checked: `server-users.sqlite`
  written 14:45:56; `/opds` and `/kosync` still answer 401 without a login. How-to (draft) now says where each password
  is changed and what the blank-login message means (spike-chilli-network, see git log). Next: goal 2.

## Goal 2: Readest on the devices
- **iPad, 7 Dec ~15:00 (Nick):** Readest installed. Library: **+ → OPDS Catalogs** (the iPad build's name; the menu
  also has From Local File, From Directory, From Pasted Text, From Web Browser, From Web Novel, From Feed URL), "Home
  library" added with `reader`; its auto-download option left **off** (what it fetches isn't documented; it could pull
  the whole library). Reading sync: KOReader with Server URL `https://<books name>/kosync`, Checksum Method File Content:
  **"connected as reader"**, so calibre's `/kosync` takes Readest's login with the `/kosync` path. Nick also turned on
  Readest's "nearby bookdrop" (not in Readest's docs as far as a search found; not part of the setup).
  **Quick check passed** (~15:15): the catalog is reached from **+ → OPDS Catalogs → Home library** (the main screen
  shows only downloaded books); a book downloaded, shows on the main screen, opens and reads. Setup card and how-to
  corrected to match (spike-chilli-network a7d6e47). Next: the iPhone (steps 1–4, the same book), then the tests.

- **iPhone, 7 Dec evening (Nick; this session replaced the earlier one at ~18:00):** steps 1–4 done. Reading sync
  shows no "connected" text on the iPhone, only a **Disconnect** button at the bottom: that's the connected state.
  The same book downloaded and opened; Readest showed a **sync conflict** listing the progress for this device and the
  iPad. Nick took the iPad's, and the iPhone landed **on the same page as the iPad**. So the position reaches the NAS
  from the iPad and comes back to the iPhone through calibre's `/kosync` with `reader`; the fallback sync server isn't
  needed so far. Server side: `server-users.sqlite` last written 15:06 (the iPad's session). For the card and how-to:
  a second device asks which progress to keep (pick the other device's) and shows no "connected" text.
- **Home tests passed, 7 Dec evening (Nick):** the iPad, in airplane mode, read on a few pages; back on Wi-Fi it sent its
  place, and the iPhone landed **at the same place as the iPad**. Browse, search and download were done on both during
  setup. Next: the away test (cellular + VPN, no Wi-Fi), which is goal 2's done-test.
- **Away test passed, 7–8 Dec around midnight (Nick): goal 2's done-test.** Off home Wi-Fi, on mobile data with the
  WireGuard VPN on both devices, Nick downloaded a second book on the iPad, read it, read on in airplane mode, came back
  online, and the iPhone opened it **at the same place as the iPad**. Nick's correction to the steps: the iPhone's
  Wi-Fi can't be off while the iPad joins its Personal Hotspot (the hotspot shares mobile data, so the route was still
  mobile data + VPN). **Goal 2's done-test passed** for the iPad and the iPhone; calibre's `/kosync` does the job, so the
  `koreader-sync-server` fallback isn't needed. Left from goal 2: Readest on the MacBook (Nick's call when).
  Setup card + how-to updated with the sync-conflict prompt, the Disconnect button and the hotspot note
  (spike-chilli-network, see git log).
- **Laptops** (Nick, 8 Dec ~00:30): set up Readest on chilli and spikey too (steps given; Nick does them alongside other work).
- **Shelf sync wanted** (Nick, 8 Dec ~00:40): "i would like shelf sync, that was the joy of using kindle, ibooks and play
  books. is readest really the best solution?" Today each device only shows the books downloaded to it. Found (Readest
  docs/sync, pricing, issue 5033, fetched 8 Dec): **Readest's WebDAV sync** to any WebDAV server carries each book's
  entry (title, cover, position, highlights, notes) to every device, plus the book files when "Upload Book Files" is on.
  A book added on one device shows on the others as cloud-only with a download badge, and downloads when tapped
  (nothing downloads the whole library). Needs the one-time **Full Customization** unlock ($19.99 USD; also lifts the
  free plan's 3-device limit) or Plus ($4.99/month); paywalled since 0.11.18 (Jul 2026, kept by the maintainer). Open
  bug: WebDAV sync failing silently (#6044). Not in the 6 Dec research. Offered to Nick: Readest + a WebDAV folder on the
  NAS on the `books` name's own port (no router change, rule 5), DSM change with Nick's go; alternatives Apple Books +
  iCloud, Readest Cloud. Awaiting Nick's choice.
- **WebDAV declined** (Nick, 8 Dec ~00:50: "thats not the solution i'm looking for"): it needs the VPN away, a payment,
  and more to run. Nick also asked whether the answer covers audiobooks later (Readest doesn't play audiobooks).
  Measured on the library copy: 1,354 EPUBs, 1,452 MB, average 1.07 MB, median 0.41 MB.
- **Decision (Nick, 8 Dec ~01:00): "readest's free cloud will do for this trip."** A free Readest account syncs the
  shelf, place, highlights and notes over any connection, no VPN; 500 MB of book files (about 450 average EPUBs);
  3 devices (iPad, iPhone, one laptop). Books on the shelf are copied to Readest's servers (Nick's call, the research
  doc's open question). calibre stays the master; books join the shelf from Home library at home or on the VPN.
  Nothing on the NAS changes. KOReader sync through the NAS stays set up as the fallback until the test decides.
  Next: Nick signs in on the iPad, then the iPhone; test that a book added on the iPad shows on the iPhone's shelf and
  downloads there on mobile data with no VPN.
- **Readest's free cloud, first check passed** (Nick, 8 Dec ~01:20): signed in on the iPad and the iPhone; a third book
  downloaded on the iPad from Home library uploaded to Readest's cloud, and after a manual sync on the iPhone (Main Menu
  → tap "Logged in as …") it showed on the iPhone's shelf. Sync isn't instant: the iPad's upload had to finish, then
  the iPhone needed a sync. The two books downloaded **before** sign-in were not uploaded (the docs don't say whether
  they would be). Next: get those two uploaded, then the no-VPN test on mobile data.
- **Upload of books from before sign-in** (Nick, ~01:30): the cloud-with-up-arrow icon at a cover's bottom right
  queues that book's upload. The no-VPN test of Readest's cloud: Nick, later this week.
- **Research for Nick** (8 Dec ~01:40): Apple Books can't point at the calibre folder (one-way import only); sorting and
  organising in calibre and Readest. Findings + sources: spike-chilli-network `docs/books-library-research-2026-12-06.md`
  addendum (020f323).
- **The travelling laptop is spikey** (Nick, 8 Dec ~02:00): spikey takes the free plan's third device. chilli gets
  Readest with Home library and KOReader sync only, and doesn't sign in to Readest's account (a fourth sign-in is
  refused: "Device limit reached").

## Paused 7 Dec ~15:30 (Nick, till tonight)
Resume: the iPhone, steps 1–4 of the setup card with the same book as the iPad, then the home tests (iPad reads,
airplane mode, back online, the iPhone moves to the iPad's place). Then the away test (cellular + VPN, no Wi-Fi).

## Paused 8 Dec ~02:15 (Nick: the rest at the office, with the heartbeat test)
Setup card + how-to rewritten for Readest's cloud (spike-chilli-network c15e84b): step 5 (sign-in, iPad/iPhone/spikey
only), the upload icon, sync now, the free plan's limits, organising, the office tests.
**Resume (at the office, Nick):** spikey steps 1–5, sign in and download the 3 shelf books there; chilli steps 1–4, no
sign-in; the no-VPN test (a shelf book downloads from Readest's cloud with no VPN, and its place carries to the iPad).
Then: decide on turning off reading sync through the NAS (recommended once the no-VPN test passes), the trip's books on
the shelf and downloaded on the iPad, iPhone and spikey (goal 3's done-test), the how-to marked final. Apple Books
fallback only if Readest's test hasn't passed by Mon 14.
- **spikey at the office** (Nick, 8 Dec; iPhone hotspot + WireGuard): Readest installed, signed in to the same Readest
  account; the **3 shelf books arrived from the cloud** and downloaded (one by the cloud icon on its cover, two from the
  cloud **file transfers** menu). The **Home library catalog did not come over** with the account: on the Mac, **+**
  shows only **Online Library**, with no catalog (Readest's docs say catalog URLs sync; maybe the iPad's catalog, added
  before sign-in, never uploaded). Added by hand instead. Reading sync through the NAS left off on spikey, so the
  no-VPN test proves Readest's cloud alone.
- **spikey's Home library** (Nick, office, VPN on): the Mac shows **+** → **Online Library** → My Catalogs → **Add
  Catalog** (Nick's screenshot: "No catalogs yet", Popular Catalogs below). Added by hand, opened, a 4th book added and
  downloaded.
- **No-VPN test passed** (Nick, 8 Dec, office): spikey on the iPhone hotspot with **WireGuard off** read one of the shelf
  books and synced; the **iPhone downloaded the new book** (added on spikey) from Readest's cloud and **took the place
  read on spikey with no VPN**. spikey has no reading sync through the NAS, so the place came through Readest's cloud
  alone. Readest's cloud carries the shelf and the place on any connection.
- **iPad, no VPN** (Nick, office, hotspot, WireGuard off): reading sync through the NAS **disconnected** on the iPad (Nick's
  ok to the recommendation). The Main Menu's "Logged in as …" line doesn't sync on the iPad; **pulling down on the shelf**
  does, and shows the last sync time ("16 hours ago" at first: the iPad wasn't on the hotspot). Once online it pulled
  the 4th book and its progress matched spikey's. Left: Disconnect on the iPhone. Card + how-to updated
  (spike-chilli-network, see git log).
- **chilli deferred** (Nick, 8 Dec: "i'll leave chilli setup till i return"): steps 1, 2 and 4 after the trip, no
  sign-in. To the close-out list. Home library can't be reached with WireGuard off (Nick, office, as expected).

## Goal 3: ready for the trip
- **iPhone:** reading sync through the NAS disconnected (Nick, 8 Dec). Readest's cloud is now the only sync on the iPad,
  iPhone and spikey; calibre's `/kosync` stays available as a backup (step 3 of the setup card).
- **The trip's books:** Nick added 4 books to the shelf (8 Dec) and will add more as needed: "i know the process works."
- **How-to final** (spike-chilli-network `docs/books-library-howto.md`, see git log); setup card current.
- **Done-test accepted by Nick, 8 Dec:** "i am happy to approve goal3 done-test with these results and come back to you
  if there are any further issues when adding items." Checked on the way: books open offline (airplane mode, iPad, 7 Dec)
  and arrive by Readest's cloud on all three devices with no VPN (8 Dec). Not separately reported: each trip book opened
  in airplane mode on each device. The Apple Books fallback isn't needed. **Goal 3 done.**

## Close-out (Nick's rulings, 8 Dec 2026: "approved")
1. **New session after the trip: books consolidation**, one brief: the nine loose folders, calibre's duplicates, the
   MOBIs, the Quick Start Guide, and Play Books / Kindle / Apple Books listed against calibre with the missing ones
   imported.
2. **Helm's list:** the library's backups (bulk class) and its own share, after the trip (ds1522-backup).
3. **Helm's list:** audiobooks (Audiobookshelf the usual pick), a decision after the trip.
4. **Helm's list:** LazyLibrarian with the calibre library (media-automation).
5. **Helm's list:** a name for the calibre desktop + Hub tiles (needs a router round, after the trip).
6. **Helm's list:** `reader` back to read-only after the trip (no longer needs write access with KOReader sync off).
7. **Helm's list:** chilli's Readest (steps 1, 2 and 4, no sign-in).
8. **Dropped:** Apple Books as the shelf (researched; can't point at calibre). Readest's free plan limits (the how-to
   covers them; Plus if outgrown).
Closed: board #3 `E8.F5` Done (spike-chilli-network 0455a52, live card #163); scoping note marked BUILT; catalog entry,
CONTEXT and NEXT updated. Register: no device facts changed this session (the `books` alias row came with Spikey Setup's
router round, asset-register fd4a16c).
