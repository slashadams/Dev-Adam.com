---
layout: post
title: "Your Jellyfin Poster Looks Broken Only on Android TV"
subtitle: "It renders fine in the browser and on your phone. Two properties of the image — not a client bug — decide whether the TV can draw it."
date: 2027-02-04 00:01:00 -05:00
tags: [jellyfin, self-hosting, media-server, android-tv, homelab]
devto: true
bsky: |
  A movie poster looked fine in Jellyfin's web UI and on my phone — mangled on the Google TV Streamer.

  Not a client bug: the image was stored as AVIF, which Android TV can't decode, and padded square on top.

  Two properties, one fix.

  Link in bio.
---

I added a movie to Jellyfin, the artwork came in wrong, so I replaced it by hand. Fine. Then the poster looked mangled in the Jellyfin app on my Google TV Streamer — squashed and stretched — while the same movie looked completely normal in the web UI and on my phone.

"Fine everywhere except the TV" sounds like the TV client's fault. It wasn't. It was two properties of the image I'd dropped in, and Android TV was the only client that couldn't compensate for either one.

## Attempt #1 — assume it's the client

The first hypothesis is the obvious one: the Android TV app renders posters badly. But if that were true, every poster would look wrong — and they don't. One title out of the whole library was mangled. The web UI and the phone, reading the same library from the same server, showed it correctly.

So it isn't the client in general, and the art isn't missing — it's there, just drawn wrong. The problem is specific to this one image. Time to look at the actual file the server was handing out.

## Attempt #2 — find the file, and read its format

Jellyfin keeps its metadata in its own store, not next to the media. The movie's folder held only the video and an `.nfo`; the artwork lived under Jellyfin's data directory. Listing the movie's image folder showed the usual suspects — poster, backdrop, landscape — plus a **logo at 14,481 × 3,568 and 13 MB**, which is its own story for another day.

The poster file was not `poster.jpg`. It was `poster.avif`.

That matters because of what AVIF is: a modern image format browsers and phones decode natively, and that **Android TV clients cannot decode at all**. This isn't a hunch — it's `jellyfin-androidtv` issue #5320, "Android TV client does not render AVIF image files," where a reporter tested across Android TV 11, 12 and 14 and got a placeholder on every one. JPEG renders; AVIF doesn't.

And Jellyfin can't fix it for you server-side. Its image pipeline can't transcode AVIF, so it hands the raw file straight to the client and lets the client deal with it. The browser can. The phone can. The TV can't.

How did a JPEG become an AVIF? The server's own log answers it. When I added the replacement artwork, it printed `Deleting previous image ".../poster.jpg"` and wrote back `poster.avif` — the file type of the image I supplied is the file type it stored. The library's current tally is **1,118 JPEG posters and exactly one AVIF** — this one. The single AVIF file in the library is the single poster that looks broken.

## Attempt #3 — the shape, which compounds it

One property down. But AVIF alone explains "doesn't display," not "stretched." So I measured the image and found the second problem.

The poster was **2000 × 2000 — perfectly square**. The actual artwork inside it, though, only occupied **x=340 to x=1660** — a 1320 × 2000 region, a normal 2:3 portrait poster. The rest was **340px of pure white padding on each side**, added to force the image square.

Jellyfin's TV tiles are 2:3. The web view shows a poster close to its native shape, so a square image with white bars looks roughly fine there. The TV tile is a fixed 2:3 frame, so a square image gets stretched or cropped to fill it — bars and all. Two faults, compounding: a format the TV can't decode, and a shape its tile can't display without mangling.

## The fix — let Jellyfin fetch the poster

The fix I'd already been half-using turned out to be the whole answer: the in-app image search. Open the movie's artwork in the Jellyfin app, search for alternate posters, and pick a provider image. Those are normal 2:3 JPEGs.

That one move fixes both properties at once — correct aspect (no square padding to squash) and correct format (it writes `poster.jpg`, not `poster.avif`). And because it happens *through* Jellyfin, the database stays consistent. Swapping the file on disk behind the server's back is exactly what you'd rather not do when the server keeps its own copy of the metadata.

The rule going forward is one line: **if you add your own image, make it a 2:3 JPEG.** Those two properties — format and aspect — are the entire difference between "looks right everywhere" and "broken on the Streamer."

## What I'd flag

- **"Works everywhere except the TV" is two questions, not one.** The format question ("can this client decode it at all?") and the shape question ("does this client's tile match the image's aspect?") are independent — and here both were wrong. Either one alone would have looked like a different bug.
- **JPEG-versus-AVIF is invisible until one client can't read it.** The server accepted the file, the browser drew it, the phone drew it. The TV is where the format finally mattered.
- **The server can't always rescue a bad upload.** Jellyfin's pipeline can't transcode AVIF, so "the server will fix it" isn't guaranteed. Fetching a good image through the app is more reliable than supplying one and hoping it propagates.

The general shape is worth keeping: when one client renders something wrong and every other client is fine, the difference is usually a property of the asset that one consumer can't handle — not a bug in the client everyone else has already worked around.
