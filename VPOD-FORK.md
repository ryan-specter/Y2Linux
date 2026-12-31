# vPod on Y2Linux / Y2Reborn — what this fork is for

This is Ryan Specter's development fork of Y2Linux. Upstream builds the
Y2Linux system and the Y2Reborn player for the Innioasis Y2. This fork exists
for one purpose: **vPod, the iPod Classic emulator, running as a first-class
Y2Reborn application** — the full vPod experience on an unmodified
Y2Linux / Y2Reborn system, through the drive/folder approach.

## What this fork carries

- **vPod as an installable Reborn application.** An `Apps/vpod/` folder with a
  `manifest.json` (the upstream app schema), the vPod runner and the guest
  body, installable from the player's Apps drawer — copied on by USB or SD
  card, no firmware reflash, no Iridium required. A store listing can follow
  later through the upstream store process.
- **The drive/folder store.** vPod's writable volume lives inside
  `<location>/.vpod-store/` on the card or folder the user picked (the whole
  card, a folder on the card, or the app's own folder), guarded by an
  ownership marker. Files outside the store are never touched; media beside
  the store stays available to the guest as read-only music.
- **No onboarding needed.** The app starts on the card it finds. Nothing is
  erased on first run; the keep-or-fresh question appears only when a library
  already exists and the user asks for a fresh start.
- **An Alpine `apk` package feed** (planned) so vPod and Iridium userspace can
  update between firmware releases without a reflash.
- **Upstream-fresh Y2 firmware packages.** The build recipe pairs Iridium and
  vPod builds with a pinned, current upstream Y2Linux release tag so packages
  stay bootable and current with upstream work.

## How this fork relates to upstream

- `main` starts from the upstream `main` tip and carries only additive fork
  files — this document first; vPod-specific code lands on fork branches and
  is merged when it is ready.
- Fixes and features that every Y2Linux user would benefit from go back
  upstream as pull requests when they are genuinely needed — never routine,
  and never a history rewrite.
- The upstream `readme.md` is kept untouched so `main` can always follow
  upstream cleanly; this file is the fork's own front page.

## Related projects

- **vPod** — the iPod Classic emulator: one shared Classic machine, hosts for
  macOS, Windows, Linux, Android, iOS, web and the Y2, and the guest
  firmwares it runs.
- **Iridium** — Ryan's own Y2 Linux distribution and front end; a separate
  endeavour with its own repository, releases and website presence. vPod does
  not require Iridium; Iridium may bundle vPod.
- Firmware-specific flavour repositories stay separate: one repository per
  firmware.

Credits for the people whose work this project builds on are kept in the
vPod project's `docs/CREDITS.md` and `www/credits/`.
