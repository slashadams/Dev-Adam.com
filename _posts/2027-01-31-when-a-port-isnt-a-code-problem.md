---
layout: post
title: "Your App Port Isn't Blocked by Code. It's Blocked by Calibration."
subtitle: "I asked whether an iPhone TV-calibration app could become an Android one. The answer wasn't in the code."
date: 2027-01-31 00:01:00 -05:00
tags: [android, ios, porting, side-projects, developer-tools]
devto: true
bsky: |
  I asked whether an open-source iPhone TV-calibration app could become an Android APK.

  The UI was the small problem. The app is secretly a colorimeter: a per-phone camera profile fitted against a physical meter, plus sensor controls Android won't expose.

  The real cost of a port hides in the hardware and data, not the code.

  Link in bio.
---

There's an open-source app called [TV Calibrator](https://github.com/slidebean/tv-calibrator). You point your iPhone at your TV, play test patterns, and the phone's camera measures the screen so you can tune the picture properly — no colorimeter, no laptop, no account.

I'm on Android. So my first question was the obvious one: *can we turn this into an Android APK?*

The answer is no. But not for the reason I expected. I assumed it was a code problem — Swift to Kotlin, SwiftUI to Compose, a few weekends of translating UI. That's the frame everyone reaches for when they see an app they want on another platform: it's just software, port it.

The repo says otherwise, and the lesson generalizes to almost any port: **before you read a line of code, inventory what the app depends on that isn't code.**

## The UI is the small problem

The UI is the biggest pile of *work* — roughly 150,000 characters of SwiftUI across a guided flow, a TV home screen, a walkthrough, and a design system. Nothing transpiles SwiftUI to Android, so it's a from-scratch Kotlin/Compose rewrite. The engine underneath (more on that below) is plain Swift with no UI at all, so that part is a straight port.

But a big rewrite is *labor*. It's knowable, finite, and it doesn't kill the project. It just sets the price.

## The meter is the real blocker

Here's the part that isn't a code problem.

The whole product works like this: the app pulls Bayer RAW frames off the camera, locks focus, ISO, and aperture, averages the centre ~10% of the frame, and then runs those numbers through a **per-iPhone-model 3×3 colour matrix that was fitted against a physical Calibrite Display Plus HL colorimeter.** Each supported phone model has been measured side-by-side with a real meter on real TVs. The result is a little camera profile that turns the sensor's readings into actual colour.

That profile is data, not code. It's the entire reason the readings are trustworthy.

Now ask what happens on Android. A straight port doesn't just need a UI. It needs a camera profile for every Android phone it might run on — and there are none. None in the repo, and none anywhere else, because building one means owning a colorimeter and repeating the measurement process for each device. And that's before you hit the platform's own limits:

- Android hands you Camera2 RAW **only if the device exposes the RAW capability** — usually flagships, rarely budget phones.
- Android has **no aperture control API at all.** The iPhone build locks aperture because the hardware lets it; the Android camera layer simply doesn't offer that knob, which breaks the "locked sensor settings" the maths assumes.

So the UI is portable and the meter is not.

## The license is a third wall

The project is CC BY-NC 4.0 — attribution, non-commercial. Personal use, study, and modification are fine. Shipping it inside a paid product is not, without asking the authors first. If you were eyeing this as the basis for something you sell, that closes the door before the technical questions even come up. Worth checking on any open-source port, and worth checking *early*.

## The design choice that makes the port pointless

The detail that actually settled it for me is a design decision, not a limit.

When the locked camera settings don't match a profile it has, the app **refuses to measure** rather than returning an approximate number. That's the right call — bad calibration data is worse than none, because you can't tell it's wrong.

It also means a straight port to Android wouldn't fail loudly at build time. It would install, launch, walk you through setup, and then quietly tell you it can't measure on your device. A port that works everywhere except the one thing the app exists to do.

## What actually does transfer

The engine is genuinely portable: colour maths, CIEDE2000, PQ, pattern timelines, the guided hints, the "point finder" that works out which grey each of the TV's multipoint controls really moves. A few thousand lines of Kotlin, and there's a Python sibling of the whole thing plus test fixtures you can check the port against.

That's the useful half of the answer. The unusable half is the meter, and no amount of Kotlin fixes it.

## The triage I run now

When I'm tempted to port something, I ask these before I care about the code:

1. **What hardware does it assume the user has, and can the target platform even ask for it?** Capability flags, sensor controls, locked settings — the physical layer has its own feature set.
2. **What data or models does it silently carry?** Per-device calibration, trained models, fitted matrices. If it was measured against specific hardware, it doesn't travel.
3. **What's the license actually allow?** Non-commercial and "ask first" are different from do-whatever.
4. **What does it do when it can't do its job?** Refusing is safer than guessing, but it's also the failure mode you'll inherit on hardware it doesn't know.

Code is the visible cost and usually the smallest one. The invisible dependencies — a physical meter, a calibration file, a capability the target OS never exposed — are what decide whether a port is a weekend or a dead end.

## What I'd do instead

For calibrating my own TV, there's a cheaper path than any port: the test-pattern videos are free on the project's YouTube channel. Play them and tune by eye — that covers the common case. The only thing that beats it is owning an actual colorimeter, at which point you're re-running the measurement process, which is a bigger project than the app port ever was.

The port wasn't blocked by code. It was blocked by a meter I don't have and a profile that doesn't exist.
