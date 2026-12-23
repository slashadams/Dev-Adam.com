---
layout: post
title: "Your RetroArch Games Aren't Missing — They're Unindexed"
subtitle: "Two failures that both read as \"it's broken\": two-thirds of a ROM library absent from the menu, and a controller that was alive at the kernel and bound to nothing."
date: 2027-02-06 00:01:00 -05:00
tags: [retroarch, emulation, self-hosting, proxmox, linux, troubleshooting]
devto: true
bsky: |
  RetroArch showed a fraction of my library, and my controller died the moment a stream started.

  Neither was broken. RetroArch lists playlists, not ROM folders, and a playlist needs an installed core.

  The pad was alive; nothing matched its profile.

  Link in bio.
---

I set up an emulation container on my Proxmox node, pointed it at the ROM set on my NAS, and started streaming games to the TV. Two things went wrong, and they have the same shape: something that looks completely dead and is actually just unconfigured.

The first was the controller. It paired fine with the Google TV Streamer, it drove the Android TV interface, and the moment I started a stream it stopped existing — in RetroArch, in Dolphin, everywhere.

The second was the library. My ROM set is 36 system folders and roughly 14,000 files. The menu showed a fraction of it. Nintendo 64 games were there on disk and the Nintendo 64 entry was simply **absent** from the list. Not empty — absent. As if the system didn't exist.

## Problem one: "my games are missing"

The instinct is that the mount failed, or permissions are wrong, or the scan didn't run. So I checked all three. The ROM folder was mounted read-only into the container, readable, 55 top-level folders, about 1,500 files visible from inside. The files were fine, and the emulator could read them.

**RetroArch's menu does not list ROM folders. It lists playlists.**

That's the whole thing. RetroArch never walks your ROM directory for the menu; it reads `.lpl` playlist files. On a fresh install there are no playlists, so the menu is empty regardless of how many perfectly good ROMs you have mounted.

And a playlist can only be built for a system whose emulator **core** is actually installed — because each entry in a playlist stores the path to the core that runs it. No core, no playlist, no menu entry. The system vanishes entirely rather than showing up as empty.

Here's the arithmetic from my box. Debian ships a handful of libretro cores. I had five installed, which covered ten systems:

**NES · SNES · Genesis · Master System · Game Gear · Game Boy · Game Boy Color · Game Boy Advance · 32X**

Five cores → 10 playlists → **7,367 games indexed**. The N64 folder had 24 ROMs in it and no core at all, so nothing could ever index it. Same story for the arcade set, which is most of what I actually own.

The fix is to install the missing cores, then rebuild the playlists. I added eleven cores — three from Debian's packages, eight as standalone `.so` files from the libretro buildbot (including the MAME core, which is 415 MB on its own) — and regenerated everything.

Result: **33 playlists, 14,243 games.** N64 showed up with its 24 titles. So did PlayStation, PSP, Dreamcast, Naomi, Saturn, DS, Virtual Boy, WonderSwan, Atari 2600, MSX, PC Engine, the whole MAME and FinalBurn Neo arcade set.

Two details worth knowing if you do this yourself:

**Cores live in two different directories.** Debian packages them under `/usr/lib/x86_64-linux-gnu/libretro`; buildbot cores land in `~/.config/retroarch/cores`. Any script that only looks in one of them will silently skip half your systems.

**Only build a playlist for a system whose core is present.** A playlist that points at a missing core is worse than no playlist — you get a menu entry that exists and fails when you pick it.

## Problem two: the controller that wasn't broken

This one is the better story, because the controller was never broken at any point.

The symptom: both controllers — a Stadia pad and a Nintendo Switch Pro Controller — paired with the Google TV Streamer, drove its interface fine, and went dead the instant a stream started. Every layer above looked correct. Moonlight was sending input. Sunshine was creating a virtual pad on the host and logging that it had done so. The container could read raw input events off the virtual device — I sat there and watched axis and button events arrive.

So the pad existed, the input was arriving, and nothing in RetroArch responded. "Not broken" and "not configured" look identical from the couch.

There were two separate causes, and they were both mine.

**One: the only autoconfig profile installed was for a different controller.** RetroArch maps a gamepad by matching its name against a profile in an autoconfig directory. My container had exactly one — `Xbox Series X Controller.cfg`. The pad I was actually using reports as a Nintendo Switch Pro Controller. RetroArch found the device, matched nothing, and ran on fallback bindings that mapped nothing useful.

The success signal in RetroArch's log is a single line, and it's worth knowing:

```
[Autoconf]: Nintendo Switch Pro Controller configured in port 1.
```

The failure version of that line is `not configured, using fallback`. If you're chasing a dead controller, grep for one and then the other. It tells you in one line whether the mapping layer is the problem or something further down.

The fix was to copy all 81 stock profiles into the directory RetroArch actually searches. Which is the second trap: **RetroArch looks for autoconfigs in the user config directory (`~/.config/retroarch/autoconfig/<driver>/`), not in `/usr/share/libretro/autoconfig`.** I'd been populating the system path and wondering why the profile folder looked correct and never matched.

**Two: my launch wrapper was waiting for the wrong controller name.** The virtual pad is created about 40 seconds *after* a stream starts, but the emulator gets launched immediately — so it finishes scanning for controllers before the pad exists, finds nothing, and stays input-less. That's the whole reason a manual launch worked and picking the app from the menu didn't.

So I made the launcher wait for the gamepad to appear before starting the emulator. It matched the pad by name against `/proc/bus/input/devices` — with the pattern `X-Box|Xbox`. Which, for a Switch Pro Controller, matches nothing. Every launch waited its full timeout, gave up, and started the emulator with no input anyway.

The log was telling me the entire time:

```
TIMEOUT waiting for gamepad
```

Two keystrokes of pattern-matching separated "fixed" from "has never worked once."

While I was in there I also hit a subtler one: **an appendconfig is applied last, so explicit button bindings in it override a working autoconfig.** I'd written out per-button SDL indices as a backstop, and that backstop was actively suppressing the profile that would have worked.

## How to tell "not indexed" from "broken"

These are the checks that separate the two, and each one is a single command or a single log line:

- **Menu entry missing entirely for a system** → no core installed for it. The ROMs are fine; nothing can index them.
- **Games in the folder, menu empty** → no playlists. RetroArch doesn't scan for the menu.
- **`not configured, using fallback`** in RetroArch's log → the pad was detected and no autoconfig profile matched its name.
- **`configured in port 1`** → the mapping layer is done; look elsewhere.
- **The pad is present but sending no events** → the virtual pad is created by the stream session and dies with it. Restarting the emulator does *not* recreate it. Quitting and reconnecting the stream does.

That last one bit me twice. If you restart the app to refresh your library and the controller stops responding, you're holding a dead device node, not a broken configuration.

## What I'd do differently

I lost most of a session because I was diagnosing a process I wasn't running — test launches inherited a stripped environment, started with no config directory, and ran on built-in defaults. I was reading the input driver that a *different* RetroArch had chosen. `ps` and the log path it was actually writing to would have told me in one command: confirm you're testing the thing the user is running.

The other lesson is narrower but sharper. Every one of these failures presented as "nothing happens," which is why they took so long. The fixes were config-file edits that take a few minutes. Finding them meant checking each layer in order — device exists, events arrive, application enumerates, profile matches, launcher waits for the right name — instead of guessing at the top one. "It doesn't work" is almost never one problem.
