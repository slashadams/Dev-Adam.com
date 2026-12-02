---
layout: post
title: "P2P isn't private: what \"no port-forward\" actually exposes"
subtitle: "Every camera guide says don't port-forward — use P2P instead. That isn't the safe option. It's the same exposure moved behind the vendor's cloud relay, and for a whole device class it lands somewhere worse."
description: "P2P doesn't remove the exposure of a remote-viewing camera — it moves it behind the vendor's cloud relay, where reachability comes from a guessable serial number rather than a port."
date: 2027-01-11 00:01:00 -05:00
tags: [networking, security, homelab, cameras, p2p, nvr]
devto: true
bsky: |
  Every camera guide says don't port-forward — use P2P instead.

  P2P doesn't remove the exposure, it moves it behind the vendor's cloud relay. One 2026 campaign reached cameras behind NAT on a guessed serial number alone.

  Link in bio.
---

When people ask how to check their security cameras from their phone, there's a piece of advice that comes back every time: **don't port-forward — use P2P instead.**

It sounds like the careful answer. P2P needs no open port, no DDNS hostname, no hole punched in the firewall. The camera sits behind NAT, dials out to the vendor's cloud, and the phone app finds it there. On a network diagram it's invisible, and "invisible on the network diagram" reads as safe.

I went down this one properly while weighing whether to add cameras at the house. It isn't safe. P2P doesn't remove the exposure — it moves it off your firewall and into the vendor's cloud relay, and for a whole class of devices the place it lands is worse than the port-forward it replaced.

Here's the actual mechanism, because once you see it you can't unsee it.

## "Behind NAT" is not the protection you think it is

The whole promise of P2P is NAT traversal. Your device has no routable address, so nothing out on the internet can start a connection *to* it. That's the part people carry away: reachable means an open port, no open port means unreachable.

But for the vendor's relay to do its job, the reverse has to be true. The device registers outbound with the cloud, and it identifies itself with — of course — its serial number. So the relay can reach any registered device, from anywhere, by serial number. Reachability didn't disappear. It moved behind a login screen you don't control.

Which raises the only question that matters: how hard is it to *guess* a serial number?

## Failure one: the serial number is guessable

Dahua's Easy4IP relay is the case study, and ITRES Labs tore it apart in detail. A Dahua device registers with a 15-character serial: the first ten characters are a model prefix — identical across every unit of the same product family — and the last five are a hex counter that increments almost sequentially. Once you know the prefix (from your own hardware, or a leaked list), the randomness left is about 20 bits. A million candidates, and the relay applied no rate limiting or lockout to lookups. Enumerating all of them was just time.

On firmware before mid-2024, a valid serial was all it took. The relay opened a tunnel to the device's web console with **no credential check at the relay**; the login check happened later, at the device's own web app. And because the tunnel arrives via the cloud, that login shows up on the device as coming from `127.0.0.1` — it looks local.

That's not theoretical. In Operation CameraSwarm — a campaign Hunt.io documented, running from 17 June to 22 July 2026 — a single operator compromised more than 14,530 Dahua devices in 35 days. 12,324 came through credential brute-force on the exposed management port; **283 were reached through the cloud relay using nothing but a serial number**, on devices with no routable address at all. The operator's own tooling logged that **89.4% of live serials returned an open channel with no authentication.**

Sit with that for a second. Nearly nine in ten of the devices probed didn't *fail* authentication. They never asked.

(One caveat on the numbers: the 14,530 total and the 89.4% figure are Hunt.io's, from recovered operator code. ITRES and Dahua confirmed the underlying relay mechanism — reachability by serial, no auth at the relay — but didn't independently reproduce the campaign counts.)

## "But P2P requires a login"

This is the part I pushed back on, and it's a fair objection: the vendors say plainly that access still requires the correct credentials, and in the intended design that's the protection. The problem is that *requires a login* is not the same as *protected by one*. It fails in three separate places.

**1. Reachability comes free, before the login.** On pre-mid-2024 Dahua firmware, the relay tunnel opened on the serial alone, and the password check came *after*, at the device. An attacker doesn't need to break the login to reach it — they point the relay at a guessed serial and land on the login page. The 89.4% figure is about that reachability, not about cracking anything.

**2. Current firmware gates the stream, but the door is still there.** Dahua reworked it after mid-2024 so credentials are verified before the stream, and a serial alone no longer opens it. But the reachability surface doesn't go away, so grinding common defaults — `admin/admin`, `admin/1234` — is still worth an attacker's time. The password moved from being the only thing standing to being *a* thing standing. Better, not gone.

**3. Sometimes the transport was the leak, not the login.** This is the one a strong password cannot fix. CISA advisory [ICSA-21-019-02](https://www.cisa.gov/news-events/ics-advisories/icsa-21-019-02) covers Reolink's P2P implementation: the video and audio moving across the relay was **cleartext** (CVSS 9.1), alongside a hard-coded cryptographic key (7.7). Nozomi's research behind that advisory also found the relay path exposed local user credentials. A login only protects you if the channel carrying it is protected — here it wasn't.

So the rule worth memorizing: **a password protects you only if all three hold** — the attacker can't reach the login in the first place, the device enforces strong credentials, and the transport is encrypted. P2P historically failed the first and the third, and the field data says the second fails on defaults. "It needs a password" is doing a lot of work in that sentence, and it can't carry it.

## What to do instead

The punchline is boring, and the vendors and CISA say the same thing: **turn P2P off and use a VPN.** Concretely:

- **Disable P2P where you don't strictly need it.** That's "UID" on Reolink, "Platform Access" / Hik-Connect on Hikvision, P2P on Dahua. It's on by default on a lot of gear, so an out-of-the-box device is sitting in the vendor path until you turn it off.
- **Skip the port-forward too.** Put the recorder behind a VPN you already trust, and let remote viewing go through the tunnel like everything else you reach. You get the same convenience, and none of the cloud relay.
- **Segment the cameras and recorder** onto their own network with no internet access. If one gets popped, it can't phone out or walk sideways into the rest of the house. Same reasoning as putting any black-box device on its own VLAN — [I did that for my set-top boxes](/blog/xfinity-set-top-vlan/) and the logic transfers directly.
- **Don't trust the device's "up to date" banner.** Both ITRES and Hikvision's own support docs describe firmware/auto-update mismatches where the UI claims "latest" while the vendor's site has a newer build. Verify against the vendor site, not the device.

## The honest caveat

None of this makes a camera or an NVR "not a security risk." The risk in these devices lives in two places — the vendor's cloud and always-on, internet-adjacent firmware — and the goal was never a magic brand. It's whether you take the cloud out of the path. Strip P2P and the public port, keep it LAN-only behind a VPN, and almost any of them drops to low-risk. Leave P2P enabled and you've bought the same exposure, just with a friendlier setup screen.

"No port-forwarding" is real advice. It just isn't the whole sentence. The whole sentence is "no port-forwarding **and no P2P**" — the thing that makes the setup safe is the VPN, not the NAT.
