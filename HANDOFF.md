# HANDOFF.md — continue-from-here note (single source, overwritten in place)
Last updated: 2026-12-17 — Response 15 (Shawn back on the reel-scroll track; waiting on his sync-off test result)


## Spider-Man won't play (2026-12-17, media chat) — DIAGNOSED, fix awaiting Shawn's go
- BUG-240: only DV P7+EL file (83 GB, 76 Mbit/s). Chrome step deployed (wrapper strips leftover EL when DV already removed; TV untouched). Waiting on Shawn: Chrome test MobLand S02E10 (control) then Spider-Man.
  Proposed: auto-convert P7 → P8.1 (drop EL) on import + sweep existing. Waiting for Shawn's yes and his on-screen symptom.

## 2026-12-13 R2 — AirPods-case mouse: CODE READ, feasibility for Pixel / Samsung tab / other buds. READ-ONLY. [CHANGE: cowork | 2026-12-13]
- Repo: **github.com/musubipapi/airpointer** (MIT, a73cc79). Read from a throwaway clone in the cloud workspace — NOT cloned on the G14.
- How it works (from Sources/ClosedCaseMotion/CaseSustainedRenewal.m): opens Apple's AACP channel (L2CAP PSM 0x1001) through PRIVATE
  macOS IOBluetooth/CoreBluetooth classes, starts the buds' accel+gyro stream, and keeps the closed case awake by poking the CASE's
  diagnostic (MTIC) channel once a second. Model-checked to AirPods Pro. Firmware ends a session ~30 min after lid close.
- Portable part: Session/Orientation.js (139 lines, gyro+accel -> screen position) + ClosedCaseTap.swift (tap from accel spike).
  Any device that gives raw accel+gyro can reuse these. The Bluetooth half is AirPods-only.
- starman-tech/mousepods (Linux, Python, 2c1ab41): same PSM 0x1001 with NO root on Linux; README says Android "not yet: needs a
  Bluetooth stack that allows the AirPods channel". docs/HEADSETS.md: also reads Android head-tracker HID headsets — **Sony ULT Wear
  listed (experimental)**, Pixel Buds Pro; Galaxy Buds = "planned (Samsung's own protocol)".
- Verdicts given to Shawn: CMF Buds Pro 2 = almost certainly no (spatial audio is HRTF-only, no head tracking; no motion stream known —
  one check left: Gadgetbridge/BudsLink source or an HCI snoop). Galaxy Buds3 = has the sensor, Samsung-locked, proprietary protocol.
  Sony ULT WEAR = best bet he owns; MousePods on the G14 can try it today. Phones: Android app is a new build (accessibility-service
  cursor); AirPods on Android blocked by the BT stack without root; he owns no AirPods anyway.
- G14 paired: Galaxy Buds3, ULT WEAR, CMF Buds Pro 2. Phone Pixel 9, tablet Tab S9+.
- **R4/R5 reel scroll in Shawn's buds app** — repo ~/Projects/earbuds-anc (github vrapatel2002/earbuds-anc; own AGENTS.md + docs/STATE.md;
  NOT part of luminos-os). `app/.../ReelScroll.kt` = accessibility service, Instagram + TikTok only.
  v0.2.0 (rotate -> next/previous): CONFIRMED WORKING by Shawn 2026-12-14, but volume also moved.
  v0.3.0 (released, NOT device-tested): scroll MODE toggled by press-and-hold on the dial (dial hold = Noise control -> buds send EVT_ANC
  -> `Buds.onDeviceAnc` -> toggle, ANC put back); volume HELD while scrolling; presses caught as media keys by a MediaSession that lives
  only in scroll mode: single(skip fwd) = next, double(skip back) = previous, triple(play/pause) = like (double-tap).
  Shawn must map the dial in Nothing X (rotate Volume, single Skip forward, double Skip back, triple Play/pause, hold Noise control), then
  force-close Nothing X (one RFCOMM owner) and have the buds Connected in Buds ANC. Fallback switch in the app: "Start scrolling as soon
  as the app opens".
  **R6 — Shawn tested v0.3.0:** hold/mode OK, DOUBLE (previous) OK, SINGLE (next) + TRIPLE (like) do nothing, volume still moves on turn.
  v0.3.1 released (NOT device-tested, both fixes are GUESSES, no log was available): presses — session also answers transport-control
  calls (onSkipToNext/onPlay/onPause/...) + more key codes; volume — one delayed restore 350 ms after the dial stops instead of an instant
  set-back (theory: instant set-back never reached the buds). Logs every event: `reel key`, `reel control`, `reel vol`.
  **R7 — Shawn: "not working properly", phone volume buttons scroll reels even with no buds; fix that first.** v0.3.2 released: phone-button
  detection was one 400 ms window after the key event; a HELD button (no further key events) or a late volume notice fell outside it.
  Now = key down until 1.2 s after key up (`phoneButton()`), logged `reel phone key`. Untested on device. If it still scrolls and the
  log has no `reel phone key` lines, onKeyEvent is not delivered -> re-toggle the accessibility service, else pick another signal.
  Single/triple press + dial volume results for v0.3.1 still UNKNOWN (he only said "not working properly").
  R8 — Shawn offered the Debug ID. Plan: he turns Live debug ON, pastes the ID, then does phone tap / phone hold / dial turn / single /
  double / triple / hold in Instagram, one at a time; I read ntfy from the G14 and fix from what the log shows.
  **R9 — FIRST REAL EVIDENCE (ntfy topic budsanc-e8125d3f466c4d60bfb9 = the TAB S9+ install, SM-X810, Android 16, v0.3.2; the Pixel
  install has a different ID).** 17:13–17:17 log: phone volume buttons 6x -> all `reel vol real change`, zero scrolls = v0.3.2 FIX PROVEN on
  the tablet. Dial: ONLY `KEYCODE_MEDIA_NEXT` arrived (4x, each scrolled next). ZERO MEDIA_PREVIOUS, ZERO play/pause, ZERO `reel control`,
  ZERO `reel vol dial` although Shawn "tried many clicks". No STATE/rx lines = buds not connected in the app on the tablet (so no hold
  toggle there; scroll mode came on by the auto switch). Reading: on the tablet the dial TURN never changes the tablet's media volume
  (buds change their own volume -> no scroll + real volume change; check Samsung Bluetooth "Media volume sync"), and double/triple never
  reach our session. Earlier "double works / single doesn't" was probably the Pixel = different behaviour per device. No code changed this
  turn. NEXT: same run on the Pixel with ITS debug ID; on the tablet turn on Media volume sync and retry the turn.
  **R10 — Shawn: the scrolls in the log were his DOUBLE presses; single does nothing; "now the scroll is not working".** So the buds' dial
  mapping is double = skip forward; single/triple send nothing that reaches the app (same picture as his first report). Root blocker =
  the DIAL'S OWN SETTINGS, not the app: needs Nothing X (single Skip forward, double Skip back, triple Play/pause, hold Noise control) or a
  captured gesture-set command (earbuds-anc AGENTS: never send guessed commands). Log was SILENT 17:17:32 -> 17:22 with scroll mode ON.
  v0.3.3 released: re-claims media keys every 20 s in scroll mode + `reel alive` / `reel app open` log lines. Untested on device.
  Asked Shawn: which device, and to set the dial in Nothing X or say yes to me researching the set-dial command.
  **R11 — Shawn: turn-to-scroll died because he switched the dial's volume OFF in Nothing X; asked me to RE the dial settings.** Done from
  open source, not guessed: gesture GET 0xC018 / SET 0xF003 `[01][dev][01][gesture][action]`, case dial = device 4, gestures single 1 /
  double 2 / triple 3 / hold 7 / rotate 0x0A, actions 1 none / 2 play-pause / 8 skip back / 9 skip fwd / 0x0A noise control / 0x17 volume
  (BudsLink + ear-web agree; table in earbuds-anc docs/RESEARCH.md). v0.4.0 released: app reads the table on connect (card shows "Dial
  now: …", log `gestures raw=`), button "Set dial for reel scroll" writes single=skip fwd, double=skip back, triple=play/pause, turn=volume,
  hold=noise control. Writes only on tap + only after a full read-back. NOT run on real buds yet. Dial settings live IN THE BUDS -> set
  once on the Pixel (buds must be Connected in Buds ANC), then the tablet gets the same presses. Still unverified: turn -> tablet volume
  (Media volume sync), triple=play/pause reaching our session, v0.3.1 delayed volume restore.
  **R12 — PROVEN via live log (tablet, v0.4.0, buds connected in the app on the tablet):** gesture read matched his settings; set button
  wrote 5 slots, read-back correct; turn -> scroll + volume restore 6->5 every time, no drift; single = NEXT, double = PREVIOUS both
  scroll. Shawn: "working", but the turn still nudges volume + wants long press as the switch. Facts: the nudge is the one-step blip before
  our set-back (buds change their own volume first) -> v0.4.1 cuts the delay 350 -> 100 ms; the slider popup can't be hidden. The hold
  switch ALREADY exists (hold = noise control -> toggles scroll/volume) but has NOT appeared in any log yet, same for triple = like.
  Side effect found in the raw table: writing dial hold = 0x0A also changed both BUDS' hold from 0x14 to 0x0A (bud hold now cycles all
  three ANC modes). Offered to put it back. Watch for a two-step jump ("5 -> 7") in `reel vol dial` = 100 ms too short.
  **R13 — live log: HOLD TOGGLE PROVEN** (mode OFF/ON inside Instagram, ANC restored). Shawn: in scroll mode the volume still moves.
  He was still on v0.4.0 (restore at +350 ms), so v0.4.1's 100 ms is untested. Root cause is physical: dial turn can only be "volume" or
  "nothing" in the buds, the buds apply the step first, and no knob event is pushed to the app. v0.4.2 released: switch "Turning scrolls
  too" in the Reel scroll card. OFF = in scroll mode the app writes dial turn = nothing (zero volume change, no slider), scroll with
  single/double; on leaving scroll mode it writes turn = volume again. Needs the buds connected in the app. Untested on device.
  Bonus: after a hold the buds report ANC value 4 = Adaptive per BudsLink (not added to AncMode yet). Triple = like still unseen.
  **R14 — Shawn asked: why not block/sandbox the volume at phone level in scroll mode ("fake copy").** Answer given: with volume sync
  (AVRCP absolute volume) the loudness knob lives INSIDE the buds; the phone only gets told afterwards, so nothing on the phone can stop
  the sound changing. His sandbox idea IS possible in one case: if, with sync OFF (Samsung: Bluetooth > Advanced > Media volume sync;
  Pixel: Developer options > Disable absolute volume), the buds send plain "volume up/down button" presses instead of changing
  themselves. Then a MediaSession with a remote VolumeProvider (setPlaybackToRemote) would swallow those presses = fake volume, real
  scroll, zero sound change. UNTESTED. Experiment asked of Shawn: sync off, play music, turn the dial -> does the tablet's slider move /
  does the sound change. Slider moves = build the fake-volume version. Sound changes without the slider = dead end, keep v0.4.2 options.
  No code changed this turn.
  DO NOT GUESS AGAIN: get the Debug ID (app -> Live debug ON -> Copy debug ID) and read
  `curl -s "https://ntfy.sh/<id>/json?poll=1&since=30m"` from the G14. Also ask what "volume triggered" means: louder/quieter for real,
  or only the slider popping up (the popup cannot be hidden). Volume at 0/max still gives no step.

## 2026-12-06 R18 — "Spider-Man keeps crashing" — READ-ONLY diagnosis, nothing changed. [CHANGE: cowork | 2026-12-06]
- Not a game (no Spider-Man on the G14). It's the movie "Spider-Man: Brand New Day (2026)" on the server, played on the Roku (JellyRock 3.5.0, 192.168.2.18) 2026-11-29: 3 tries, each stopped by the app at 10 s / 19 s / ~1 min. Server side was fine (FFmpeg DirectStream at 2x, exited on the client's "q").
- File: 83 GB UHD Blu-ray REMUX, Dolby Vision **Profile 7 with enhancement layer**, 76 Mbps average. Jellyfin passes the video through tagged dvh1. Every DV file that plays fine on the Roku is Profile 5/8 at ~15 Mbps (MobLand S2 for 45 min).
- Likely cause: the Roku can't decode DV P7 dual-layer (+ the bitrate is 5x what plays fine). Offered fixes: (a) lossless DV P7→P8 / HDR10 remux with dovi_tool for this file, (b) Radarr custom format so future grabs avoid DV-P7 remuxes (global), (c) re-grab a WEB-DL. Waiting on Shawn.

## 2026-11-21 R2 — "downloaded 22 GB series, not in Jellyfin" — FIXED (no config change). [CHANGE: claude-code | 2026-11-21]
- Gaanth S01 (8 eps). "22 GB" = Sonarr showing the 2.8 GB release once per episode (8x). Real cause: release was a RAR
  INSIDE a RAR; NZBGet unpacked the outer one (SUCCESS) and left a 2.3 GB inner .rar → Sonarr "Found archive file", import
  guard correctly HELD it (not one of its two auto-fix shapes).
- Fix: `unrar x` the inner rar in place as nzbget → Sonarr imported 8/8 to /srv/external/tv/Gaanth → Jellyfin listed the
  series with 0 episodes until a per-item Refresh (Recursive) → 8 episodes. Queue 0.
- Offered, NOT built: teach luminos-import-guard to unpack a nested archive when the HOLD reason is "Found archive file" and
  then trigger Jellyfin refresh (global fix, per standing rule). Waiting on Shawn.

## 2026-11-20 R1 — "saw ads on the TV, we have a network adblocker" — READ-ONLY, nothing changed. [CHANGE: claude-code | 2026-11-20]
- AdGuard (DECISION 169) is healthy: active, protection+filtering on, all 5 lists on, AdGuard is the DHCP server (hub DHCP off),
  TV has static leases .18 (cable) / .13 (wifi). TV IS using it: 36.8k queries from .18 since 11-10, ~67% blocked
  (scribe/liberty.logs.roku.com, googleads.g.doubleclick.net, Amazon/Netflix telemetry, identity.ads.roku.com, display.ravm.tv).
- TV use since 11-19 = YouTube + Roku home/screensaver only. YouTube ads come from the same googlevideo.com hosts as the video →
  DNS blocking CANNOT stop them (already written in DECISION 169 "What DNS blocking cannot do"). Roku home-screen banner ads come
  from api.roku.com / themes-service.sr.roku.com, which the Roku also needs to work → blocking them breaks the home screen.
- Waiting on Shawn: which app showed the ads (YouTube / Roku home / other). Options offered: YouTube Premium; a cheap Android TV/
  Google TV stick on the TV's HDMI with SmartTube (blocks YouTube ads + sponsor segments); Roku debloat track (DECISION 167, parked).

## 2026-11-18 R1 — CMF Buds Pro 2 on Linux: BudsLink installed + verified (DECISION 192). [CHANGE: claude-code | 2026-11-18]
- Flatpak `io.github.maniacx.BudsLink` 0.2.2 (system). Buds Pro 2 (B172) is on its TESTED list. Has its own GUI → no Luminos UI built.
- GTK4 ban: installed on Shawn's ask (hyprmod/Flatseal precedent); GNOME 50 runtime was already on disk. Open: scope the ban to Luminos UI.
- Verified: window lists "CMF Buds Pro 2"; dGPU stayed suspended (gate refuses GTK's renderD128 Vulkan probe → 780M).
- Audio already A2DP AAC. LDAC not advertised: enable once in the Nothing X phone app. Only one buds app at a time (single RFCOMM owner).
- NOT done by me: clicking into the device page (ANC/EQ toggles) — Shawn to try. Screenshot: "Claude outputs/budslink/window.png".



## 2026-11-14 R17 — "how to avoid this in future?" → import guard (DECISION 191), live.
- New `luminos-import-guard` (server/scripts) + .service/.timer (server/systemd), every 10 min as root.
- Auto-fixes only R16's two shapes (already-imported leftover; ID-matched with matching runtime). Anything else → HOLD in
  the journal, untouched. Never blocklists, never deletes library files. Queues were empty at deploy, so the live paths
  (DELETE queue / ManualImport) have not fired on a real item yet — first real case: check `journalctl -u luminos-import-guard`.


## 2026-11-14 R16 — "stuck at 100% since yesterday" — fixed, no config change.
- BCS S02E08/E10: already imported (Season 2 complete E01–E10) but Sonarr kept them "importPending" because each download
  folder still held a leftover .nzb ("no files eligible"). Removed the 2 queue items (removeFromClient, no blocklist) +
  the nzb-only folders. Root cause of the leftover .nzb not proven (only 2 of 12) — if it recurs, look at NZBGet
  cleanup vs Sonarr "remove completed".
- Heart of the Beast: Radarr grabbed "the.beast.2026.1080p…-kyogo" (matched by ID, name differs → importBlocked).
  Verified same film: 101 min = Radarr runtime, same group as the failed "heart.of.the.beast" release. Manual import →
  /srv/external/movies/Heart of the Beast (2026)/; Jellyfin needed a library scan (manual import didn't trigger it); now listed.
- Queues: Sonarr 0, Radarr 0.


## 2026-11-14 R15 — DONE: DECISION 190 (hub + Space responsive, grouped downloads) live and browser-verified at 1600/375 px.
- FOUND WHILE TESTING: NZBGet had been at 0 B/s since the 23:15 -Syu — openssl 4.1 dropped SSLv3, nzbget 26.3 still sets
  it as the TLS floor → every Usenet connect failed. Downgraded to nzbget 26.2-3 (uses openssl-3 compat lib), pinned in
  IgnorePkg with Jellyfin. Proven 115–117 MB/s. Lesson: after -Syu, check bytes move, not just "active".
- Pinned now: jellyfin-server jellyfin-web jellyfin-ffmpeg nzbget. Lift nzbget when upstream fixes OpenSSL 4.
- Next: nothing pending from Shawn except optional Jellyfin-12 prep.


## 2026-11-13 R14 — Shawn signed in OK (R13 was a wrong password, not a bug). New ask: Space + hub look "made for mobile";
make them responsive to window size; long download lists make it worse. Mockup published (NOT built):
https://claude.ai/artifact/C91aQRDz9J8DwBgLBbEWV1 — container-query grid (1 col phone / 2 col tablet / 3 col desktop),
hub hero figure sized to its column (fixes "QUEUED" overflowing left + queue overflowing right), downloads GROUPED by
show+season ("Better Call Saul · Season 2 · 10 episodes") with compact expandable episode rows + icon buttons, list capped
with "show all". Space: hero + mini drive bars on one row; downloads column sticky on the left, library on the right.
NEXT on approval: implement in app.css (shared — check class names vs hub!), space.js, hub.js, luminos-hub/luminos-space HTML.


## 2026-11-13 R12 — Shawn hit "bad origin" signing in to the hub/Space gate. Origin: null (no-referrer policy). Fixed in
luminos-gate (Sec-Fetch-Site fallback), deployed, 4 header cases verified. Waiting for Shawn to retry sign-in + episode picker.


## 2026-11-13 R11 — Server full update DONE (DECISION 189). Shawn is testing the episode picker meanwhile (no result yet).
- 272 pkgs, kernel 7.3.4 (rebooted, verified), ca-certificates 3.133 → security item closed.
- **Jellyfin 12.4 arrived and was ROLLED BACK to 10.11.11 + pinned (IgnorePkg).** 12.x only accepts
  `Authorization: MediaBrowser Token=` → 7 of our scripts, luminos-space, luminos-gate revalidation and jfa-go would 401;
  Intro Skipper wouldn't load. DB restored from pre-start backup; all verified. 12.x migration = separate planned task
  (switch scripts to the new header first; it works on 10.11 too).
- Boot used to wait 2 min for the retired wifi (since DECISION 170) → fixed with RequiredForOnline drop-ins; wait-online 0 s.
- byparr disabled (broken by FastAPI/playwright; only served the disabled 1337x torrent indexer).
- State: `running`, 0 failed units. Next: Shawn's episode-picker result; optional Jellyfin-12 prep task.


## 2026-11-13 R10 — "Production" accounts: BUILT + LIVE (DECISION 187 + 188). Shawn confirmed all Tailscale devices are his.
- **luminos-gate** (127.0.0.1:8101, user luminosspace, secret /var/lib/luminos/gate-secret): hub :443 + Space :8446
  behind a sign-in with the Jellyfin account, allow=shawn only. Closed the hole: :8446 used to hand the Space token to
  anyone on LAN/tailnet. Verified incl. negative tests + real-login success on a temp instance. Rollback
  /etc/caddy/Caddyfile.pre-gate.
- **jfa-go 0.6.0** (headless build, /var/lib/jfa-go, user jfago, Caddy :8452, not gated): invite links. Own hidden
  Jellyfin admin `luminos-invites` (random pw only in config). Default profile "viewer" = watch + request only (no
  delete/download/settings/remote-control, 3 streams, lockout 5). Jellyseerr gives new users perm 32 (requests need
  Shawn's approval). E2E 16/16 PASS (server/tests/jfa-e2e.py). Rollback /etc/caddy/Caddyfile.pre-jfa.
- Space page now skips accounts that can't play media (so luminos-invites never shows as a person).
- **Shawn's to-dos:** (1) sign in once on the hub/Space with his Jellyfin login; (2) make invites at
  https://192.168.2.61:8452 (his Jellyfin login → Invites); (3) for remote guests: share the server in Tailscale + add the
  autogroup:shared grant for tcp 8443/8444/8452 and drop any src:"*" rule; (4) still pending: try the episode picker;
  server `pacman -Syu` for ca-certificates.


## 2026-11-13 R9 — Access audit (read-only, nothing changed)
- Tailscale (from the server's netmap): self + 4 peers, ALL vratik.patel2002 account — luminos-g14, Tab S9+, vela,
  Pixel 9 (100.77.43.36). No device from another account (a shared-in friend would show as a peer with his own login).
  Pending/accepted share invites are only visible in the Tailscale admin console (machine → Share).
- Jellyfin: 1 user (shawn). Every sign-in since 2026-07-29 maps to his devices: TV 65PUL7973 (.13 then .18), Tab S9+
  (.70), Pixel 9 (.34 at home / 100.77.43.36 via tailnet), Chrome on .16/.61/.62. Failed logins: only "shawn".
- Jellyseerr: 1 user (shawn, admin). SSH: one key, all logins from .16 (G14). Router: no open ports (DECISION 51).
- Open question to Shawn: is the Pixel 9 his? (it is on his Tailscale account, so it is either his phone or someone
  signed into HIS account).


## 2026-11-13 R8 — Q answered: at home nothing to install (Jellyfin app/TV + browser for Jellyseerr); 192.168.2.61:8444 is
Caddy `tls internal` → a one-time "not secure" warning on each new device. Away from home: Tailscale app + Shawn shares
the node with their Tailscale account (no router ports — DECISION 51). Still waiting on A/B for logins.


## 2026-11-13 R7 — Q answered: others request through Jellyseerr (:8444) with their own Jellyfin login; requests wait for
Shawn's approval (perm 32). Away from home they need the tailnet (share the node) — LAN-only otherwise. Do NOT give others
the Space page: its /request uses the API key (requests land as Shawn, skip approval) and the page can delete.


## 2026-11-13 R6 — Logins plan (asked, nothing changed)
- Verified: Jellyfin `shawn` IsAdministrator=true (only user). Jellyseerr already lets any Jellyfin user sign in
  (newPlexLogin=true) and gives new users permission 32 = REQUEST only (requests wait for Shawn's approval).
- Shawn wants others to "sign in, make id/pass". Jellyfin has NO self-registration. Offered: (A) I create each account
  (non-admin, no delete, no settings) with a one-time password they change in Jellyfin → Profile → Password; no new
  software. (B) invite links via jfa-go (AUR, extra service behind Caddy) so each person picks their own name+password.
  Waiting on his pick (+ names if A).


## 2026-11-13 R5 — BUILT + LIVE. Storage page (DECISION 185) and Jellyseerr episode picker (DECISION 186).
- **luminos-space** now shows per film/season/episode: length, on-disk-since, each person's progress bar (x/y eps, time,
  last watched), ♥ hearted / "requested" tags, a verdict pill, 4 filters, and a HOLD-ON dialog before deleting something
  someone still wants. Verdict computed server-side (`verdict()`), own Jellyfin key `/var/lib/luminos/space-jellyfin-key`.
  Verified via Caddy on the tailnet name with real data + negative test (missing key → library still renders).
  Gotcha: shared app.css already had `.hint` (hub) → renamed mine `.wwhint`. Check every new class against the hub.
- **Jellyseerr 3.4.1-2**: optional "All episodes ▾" picker per season (patch + generator script in
  server/packaging/jellyseerr/). Backend proven live: Adolescence S1 picks {1:[2]} → only E2 monitored → grabbed only
  S01E02; test fully cleaned up (NZBGet was paused for it and resumed). **Request screen NOT clicked through by a person**
  (built-in browser isn't signed in to Jellyseerr) — Shawn to try.
- Gotcha: pacman on the server is blocked by the `00-informant` hook while Arch news is unread. I marked the 3 items read
  to install. ⚠️ One applies: **ca-certificates-mozilla 3.128 < 3.131.1 (MITM fix)** → server needs a full `pacman -Syu`
  (not done — Shawn's call). php / LUKS items don't apply.
- Backups: /root/bak-20261113-space/ and /root/bak-20261113-jellyseerr/ (old pkg + db + settings).
- NEXT: (1) Shawn tries the picker; (2) per-person logins once he gives names — Shawn admin, others limited
  (Jellyfin non-admin, no delete; Jellyseerr request perms; they set own passwords). Storage page picks them up automatically.


## 2026-11-13 R4 — Mockup v2 published (same link): hearts + Jellyseerr requester now block deletes. Still WAITING ON APPROVAL.
- Rule as mocked: blocker = person not finished AND (started OR hearted OR requested). No blockers → green "safe to delete"
  (incl. "nobody started or wants it"). Pills read e.g. "Mom hearted it, hasn't started" / "Mom requested it, hasn't started".
- Logic unit-tested in node against the mock data (verdicts printed correctly for all 6 items + seasons).


## 2026-11-13 R3 — Q: can each account mark interest in a show and sync it to the storage page? → YES, proposed, not built
- Use Jellyfin's built-in per-user **Favourite (heart)** = "I want to watch this" (UserData.IsFavorite, verified present
  on the server, currently 0 hearts). No new app/plugin; works on TV, phone, web. Plus the person who **requested** it in
  Jellyseerr (24 requests in media_request, each with requestedBy) counts as interested automatically.
- Storage-page rule proposed: a person blocks a delete if they hearted it OR requested it OR started it but haven't finished.
  Nobody in that list = safe. Un-hearting = "not interested any more". No separate "not interested" button (Jellyfin has none).
- Waiting on Shawn: OK to fold this into the mockup / the build (task #2).


## 2026-11-13 R2 — Shawn's real ask (AIM RIGHT NOW). Mockup published, WAITING ON APPROVAL. Nothing changed on the server.
1. **Storage page = luminos-space (:8446).** Before deleting by hand he wants to see, per movie/season/episode: episode count,
   length, size, on-disk-since, and **each person's progress** (done / % / not started, last watched) so he never deletes
   something another person hasn't finished. Verdict pill: "everyone finished" / "X still watching" / "nobody started";
   delete warns + needs a second tap if someone isn't done.
2. **Logins per person** (Shawn's answer). Shawn = most powerful (admin); others limited. TODAY Jellyfin has ONE user (shawn)
   shared by everyone, so per-person progress is impossible until accounts exist. Jellyseerr logs people in with Jellyfin
   accounts, so one Jellyfin login per person covers both. Names: Shawn said "skip for now". Each person sets their own password.
   Play log by DEVICE exists since 2026-07-29 (ActivityLogs in jellyfin.db: TV 65PUL7973, Vratik's Tab S9+, Pixel 9) — fallback for history.
3. **Jellyseerr optional episode picker** — default = all episodes of the season. Seerr (even 3.5) only requests whole
   seasons; Shawn asked "seasons work, so what's the problem with episodes?" → it is doable, it needs a source patch to the
   vendored build (server/packaging/jellyseerr): season modal UI + request storage + Sonarr step (add season, then unmonitor the
   unpicked episodes BEFORE the search fires). Patch must be redone on Jellyseerr updates.
- Mockup (interactive, both screens, fake 2nd person "Mom"): https://claude.ai/artifact/7FvfW8nmndJiMvqmVKxFBy
- NEXT: Shawn approves/changes mockup → build #1 in luminos-space (Jellyfin /Users + per-user UserData; runtime from RunTimeTicks)
  → patch Jellyseerr (#3) → create logins when he gives names (#2). Prove each end to end (memory rule).


## 2026-11-13 R1 — "how much have I watched, so I can delete" (READ-ONLY, nothing deleted)
- Pulled Jellyfin UserData via API (key from ApiKeys.AccessToken in jellyfin.db, user shawn 1C9C4F54…) on 127.0.0.1:8096.
- Fully watched: Eastern Promises 63G (/srv/media), A Silent Voice 32G (/srv/external), Ozark S2 all 10 eps 113G, VisionQuest S1 E1,2,4-8 (E3 not marked).
- Unwatched: Insidious 2026 19G, Ae Dil Hai Mushkil 3.3G, MobLand S2 0/8 56G, Ozark S3 (E1 watched, E2 11 %, rest unplayed) 112G.
- Leftovers outside the library: _dv_hdr10_converted 25G + _dv_p5_originals 18G (old DV conversion copies of Ozark S2E03 + VQ E1/E2 — all watched), _llmtest 28G (GGUF models, not media). ~14 empty movie/series folders (4-28K).
- Disk: /srv/media 487G used / 345G free; /srv/external 53G / 406G free.
- GOTCHA for whoever deletes: delete via Radarr/Sonarr (delete files + unmonitor) or the *arrs re-download. Waiting on Shawn to pick what to delete.

## 2026-11-10 R6 — JellyRock 'problem retrieving data from server' after fast-forward (Rockstar, direct play mkv)
- Server healthy, no Jellyfin errors; PlaybackInfo via shim :8095 (8096 is DNAT'd to the BUG-227 shim) answers 200 in 18 ms. Retry capture 11:30: every request 200/206 incl. a seek. Jellyfin logged 'Lost 1 WebSockets' 11:23:09 right after the failed play = TV dropped off Wi-Fi briefly. Shawn: leave it, it plays. No change made. If it repeats: TV on Wi-Fi (.13) is the common thread with the R4 audio crackle — ethernet for the TV.


## 2026-11-09 R5 — DECISION 177: Radarr profile 7 allows 720p as last resort (upgrades on), ESubs whitelisted. Rockstar (2011) Hindi 720p grabbed+imported+in Jellyfin in ~4 min; DECISION 176 rename proven on a real download. Audio-crackle A/B (R4) still unanswered.


## 2026-11-08 R4 — audio crackle on A Silent Voice (JellyRock, Shawn listens via Roku phone app private listening)
- Stream: full re-encode (PGS burn-in) h264_vaapi at 34 Mbps 1080p + DTS-HD MA -> EAC3 5.1 640k; ffmpeg 2.4x+, no errors; TV buffer full.
- Signal NOT clipping: last ~5 min of cached EAC3 peaks -7.7 dBFS, plain stereo downmix -8.6 dB. DownMixAudioBoost=2 irrelevant (no server downmix).
- Suspect: TV on Wi-Fi (.13) carrying 34-46 Mbps video while also sending private-listening audio to the phone over Wi-Fi (ping jitter to 37 ms). Asked Shawn to A/B with JellyRock quality gear ~10 Mbps; if it fixes it -> server-side cap on transcode bitrate (wrapper) as the global fix. Not changed yet.


## 2026-11-08 R3 — DECISION 176: NZBGet DestDir -> /srv/external/usenet/complete (no more 2x 33GB cross-disk copies). Next movie download = the real test (expect Jellyfin within 1-2 min of 100%).
- Playback -3 on A Silent Voice: JellyRock direct-play of DTS-HD MA + PGS failed twice, 3rd try transcoded and played. Orphan Black Swan transcode killed. Offered: luminos-roku-compat --fix-audio (AC3 track on DTS-only files) — not run.


## Q 2026-11-08 R2 — "100% downloaded but not in Jellyfin" (A Silent Voice, 33.5 GB remux) — answered, no change
- Timeline: grabbed 20:06, NZBGet unpack done 20:19:55, Radarr import = full COPY internal HDD -> USB /srv/external (cross-disk, ~50-75 MB/s) 20:20->20:28:35, luminos-media-fix 20:28:33, Jellyfin refresh 20:29:37, visible ~20:30.
- Offered (unanswered): send new movies to /srv/media (same disk as downloads = instant move). 325G free there.

⚠️ RESET 2026-11-08 under the §0.2 size tripwire (was 537 lines). Full old file: `git show 44f2b89e:HANDOFF.md`
— every parallel track below is cut to its pointer; read the old file for its detail before continuing that track.

## Goal (the durable end objective)
Keep Luminos OS + the home setup working as a daily driver; Vela (gaming OS, `gameos/`) gets more graphics + frames.

## Aim right now — VELA: TWO OS BUILDS (Shawn, 2026-11-08, this chat)
Shawn: "going back to 0". Two Vela variants instead of one image that flips modes:
- **Vela-D (Direct):** MUX 0 — the RTX 4050 drives the panel, no copy to the 780M.
- **Vela-H (Hybrid + frame gen):** MUX 1 — 4050 renders → frame to the 780M → Lossless-Scaling frame gen
  (our lsfg-vk `vela-bridge` fork) on the 780M → panel/TV.
Reason: in the dGPU-direct A/B some games got better and some worse → he reads it as OS-level behaviour.
STATE: R2 (11-10) — Shawn: BOTH games worse in every mode, Wukong input lag too → OS design. Read-only analysis DONE,
plan written: gameos/os/docs/V2-PLAN-01.md (commit afdf135). NOTHING changed on any image. Waiting on Shawn's go for Phase 0/1.
NEW FINDINGS (R2): (1) amd_pstate fails (-19) on EVERY Vela boot, kernel 7.2.6 → acpi-cpufreq/schedutil; Luminos 7.0.5 has
amd-pstate-epp. Control main thread 92–100 %. (2) session forces games to OUTPUT 2880x1800 + HDR (gamescope -w 2880 -h 1800
--hdr-enabled) → gameplay VRAM 5.8–5.99 GB, above the 5760 real ceiling → spill/stalls. (3) fans already max in every game row;
GPU parks at 86–87 °C (0x20); APU heat (CPU + 780M HDR composite) steals 4050 clocks. (4) Hybrid = copy + 780M composite every frame.
R1's claim "Control is VRAM-bound, Wukong copy-bound" was too neat: both sit at the VRAM ceiling in gameplay.

## Why / what a newcomer is missing (Vela, verified 2026-11-08)
- Images: `/vela.img` (main, never touched first) + `/vela-nv.img` (test OS, GRUB "Vela OS - NV test"). Both NVIDIA
  615.71, kernel 7.2.6, gamescope session + Qt Vela Home + Go vela-core. Builder `gameos/os/install/vela-install.sh`.
- LATEST VELA WORK IS ON THE SERVER SEAT, NOT IN THE LAPTOP REPO: seat branch `seat/2026-10-31-stutter` commit 723ff2b
  (`~/vela-remote/gameos-stutter`) + `~/vela-remote/SESSION-LOG.md` (11-01). Laptop gameos HEAD = 3c5fcea. Fetch + merge first.
- dGPU-direct A/B (10-30): Wukong avg 37.1→47.5 (+28 %); Control no gain, more stutter. Why it splits (my reading,
  matches Vela DECISION D5): MUX 0 puts gamescope + Home + scan-out buffers in the 4050's 6 GB, and Control is
  VRAM-bound (5.99 GB ceiling even in Hybrid) → less headroom = more evictions; Wukong is GPU/copy-bound → the removed
  PRIME copy is pure gain. NOT yet measured: VRAM used by the session itself in MUX 0 vs Hybrid.
- dGPU-direct blocker (seat 10-31): bottom-screen corruption = gamescope #2309 (NVIDIA DRM scan-out >1440p). 60 Hz,
  --force-composition, fbdev=0 all ruled out. Fix direction = GBM-allocated scan-out (port farnoy/gamescope
  nvidia-gbm-wayland) — plan `~/vela-remote/build/gbm-scanout/SPEC.md` on the server. Test OS left in HYBRID.
- Frame gen (seat 10-16/17): dual-GPU lsfg works, but real fps 35 → 17 with FG on (out ~34): the 4050 idles at 63 %
  because the layer waits for the 780M round trip inside the game's own queue. Shawn's parked idea: "780M presents"
  (one trip 4050→RAM→780M, which generates AND scans out). amdgpu will NOT scan out an imported NVIDIA dma-buf
  (experiments/cross-gpu/RESULT.md) → the 780M must copy into its own buffer first.
- 11-01 seat: VRAM budget layer (`os/vram-layer`, clamps reported budget 5830→5300 MiB) installed on test OS (was lost
  in the 10-14 rebuild) — effect on Control lows NOT measured yet.
- Wukong needs `wukong-clock` (DECISION 165) on every launch.

## Next steps (ordered) — Vela
0. R3: work moves to the SEAT (media server, claude-vela-rc active). Prompt = gameos/os/docs/V2-SEAT-PROMPT.md, pushed to the
   seat repo as branch laptop/2026-11-10-v2 (laptop gameos main = 7123e74 merge of seat stutter + V2 docs). Shawn boots the test OS,
   opens the seat, pastes the prompt. On return: `git fetch seat`, merge seat/2026-11-10-v2.
1. Shawn's go on V2-PLAN-01 Phase 0 (ruler + same runs on Luminos as control) then Phase 1a (7.0.5 kernel in the test OS)
   — each Phase-1 item alone, measured. R1's 3 questions (fresh vs fork, which image, order) still open.
2. `git fetch seat` + merge seat/2026-10-31-stutter into gameos main.
3. Baseline the same two games (Wukong + Control, same spot/settings) on both variants with MangoHud + telemetry,
   including session VRAM at Home.

## Key decisions & constraints
- Vela rules: gameos/docs/tracks/BOARD.md first; test OS first; Luminos untouched; Luminos always Hybrid
  (luminos-mux-guard, DECISION 166). No leaked DLLs. Lossless.dll comes from Shawn's own Steam copy at runtime only.

## Gotchas
- VELA_FPS_CAP caps the whole gamescope session (Home too) — use DXVK/VKD3D_FRAME_RATE for a game-only cap.
- In MUX 0 `systemctl restart vela-session` can die (gamescope SEGV on stop): stop / reset-failed / start.
- host-shell calls return at ~60 s; long jobs via setsid + log.

## OTHER LIVE TRACKS — pointers only (details: `git show 44f2b89e:HANDOFF.md`)
- Lively web wallpapers interactive (BUG-236 / DECISION 181) — DONE; dpr-1 cap offered, not done.
- Video/YouTube wallpapers + switching (BUG-237) — FIXED + proven live (8-step switch test, /var/tmp/vid-test/switch.sh; set.sh writes wallpaper keys live). Offered: BUG-234 VA-API shim for plasmashell.
- 2026-11-12 'wallpaper paused after sleep with no window' = PauseOnBattery working as designed: woke 19:01 after 43 h asleep, ACAD online=0, BAT1 discharging 13.5 W @56 %, no USB-C partner; pmSource (powermanagement engine) is event-driven and matches hardware. Waiting on Shawn: keep pause-on-battery (+ show why) / drop it / cheap mode on battery; and whether a charger WAS plugged (then = undetected-charger bug).
- Living-room wallpaper (BUG-235) — fixed, Shawn to eyeball.
- Snappy build (docs/snappy/PROMPT.md) — PAUSED step 3: diff idle A vs B in /var/tmp/snappy/.
- Luminos Media (DECISION 180) — live, default for 74 types; waiting on feedback.
- DV purple in JellyRock (BUG-231) — fixed server-side; Shawn's TV check pending.
- Desktop settings window (DECISION 183) BUILT 2026-11-09: plasma-desktop 1.3 installs src/desktop-config-look/{shell,folder}; wallpaper page = src/wallpapers/.../ui/{config,WallpaperGallery,GalleryTile,LxRows}.qml (copied to ~/.local/share). Shawn to report anything off. Filter page done (R2, plasma-desktop 1.4). Not restyled yet: Icons/About pages. Test: ~/builds/style-tuner/desk-run.sh.
- Style Tuner (DECISION 176–179) — live. Files/Dolphin redesign (DECISION 182) BUILT + installed 2026-11-09: kio 1.1, dolphin 1.1, luminos-files-icons 1.0-3 (kdeglobals Icons=luminos-files). R20: tuner bars DONE (Files tab, luminos-style 1.0-11, dolphin 1.2, kio 1.2) — Shawn is tuning; next = bake his values as defaults if asked. Edit scripts/files-look/*.py then make-*-patch.sh. Gap: action bar full-width, not floating pill.
- JellyRock seek (DECISION 175 / BUG-230) — live; TV test pending.
- luminos-focus (DECISION 174) — steps 1–3 live; Phase B KWin patch needs Shawn's yes.
- Strong sleep (DECISION 173) — done; real lid/charger test pending.
- Power/battery investigation (BUG-228) — findings only.
- Sonarr/Radarr RSS (DECISION 171/172) — fixed; NZBGet 26.3 wait for Arch.
- Tablet black screen (BUG-227) — Tab S9+ test pending. Bar clock glyph (BUG-226) — done.
- Wukong crash — ROOT CAUSE time-keyed check; fixed by wukong-clock (DECISION 165).
- GLM Claude window (DECISION 162/163) — done.
- Roku TV (DECISION 167; dumbtv-roku 1.0.3 untested) — parked.
- Still open: BUG-187 Claude Desktop re-login verify; BUG-209 MW4; BUG-199 repro; spectrum/nvdefer tests.
- Shared docs (AGENTS, STATUS, DECISIONS, BUGS) carry other sessions' uncommitted edits — commit only your own files.

## Files touched / relevant files (this chat)
HANDOFF.md (reset), gameos/os/docs/V2-PLAN-01.md (new). Analysis script /var/tmp/vela-plan/tsum.py. Read: AGENTS.md, gameos/{HANDOFF.md, docs/tracks/BOARD.md, os/docs/STUTTER-01.md,
DGPU-DIRECT-01.md, LSFG-01.md, DECISIONS.md}, server ~/vela-remote/SESSION-LOG.md + commit 723ff2b.
