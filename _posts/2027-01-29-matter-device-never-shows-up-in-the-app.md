---
layout: post
title: "Why Your Matter Device Never Shows Up in the App (Two Isolation Switches, One of Them Wrong)"
subtitle: "\"The device never appears\" is the most common Matter complaint there is. Almost every guide points at mDNS and firewalls. Almost none of them name the SSID-level client-isolation switch hiding underneath."
date: 2027-01-29 00:01:00 -05:00
tags: [smart-home, matter, thread, networking, self-hosting]
devto: true
bsky: |
  My Matter hub had internet and answered voice commands. It never showed up in the app.

  Two "isolation" switches look the same and do different jobs. Turning off the wrong one — or the right one — is the whole fix.

  Link in bio.
---

I plugged a Matter hub into my isolated IoT network. It came up, took a lease, and did exactly what it was supposed to do over the internet — I could talk to it and it answered. Its own app, on my phone, never showed it. No error, no "device offline," nothing to tap. It just wasn't there.

That's the single most common Matter complaint there is, and it's maddening precisely because half the device works. The hub is fine. The Wi-Fi is fine. The problem is that Matter is not only an internet protocol — commissioning and local control happen *on the local link*, and something on that link was throwing the packets away.

I chased it across two attempts. The first suspect was the obvious one and it was wrong in an instructive way. The second was a switch I had walked past a dozen times.

## Attempt #1 — blame the network isolation (real, and not the bug)

My network is segmented. The IoT network is a real VLAN with **network isolation** turned on — the setting that keeps it off my main network and off the rest of my infrastructure. That's the flag I *want*. But it's also the first thing that looks guilty when a device on one side can't be reached from the other.

So I tested it properly instead of guessing. From a host on my main network:

- The IoT network's **gateway** answered a ping in about half a millisecond. So routing between the two existed — the two networks were not silently firewalled apart at the top.
- The **clients behind that gateway** returned **100% packet loss**. Not refused — dropped. And the ports that Matter and its discovery layer actually use were filtered too.

That told me something real: **a hub or a phone on my main network cannot reach a device sitting on the IoT network.** The gateway is reachable; everything behind it is walled off. That is exactly the shape of "the device never appears," and it is not a device fault — it's segmentation doing precisely what I told it to do.

The temptation here is to punch a firewall hole so the two networks can talk. **Don't.** That throws away the reason the IoT network exists. The fix for *that* symptom is placement: the hub belongs on the same network as the devices it controls, not on the main network reaching across a boundary.

But placement alone didn't explain what I was seeing, because I *had* put the hub on the IoT network with everything else. Its neighbours were on the same VLAN. And it still never appeared.

## Attempt #2 — blame mDNS (the guide's default answer)

Ask why a Matter device won't commission and you'll get one answer over and over: **mDNS.** Matter announces itself with multicast DNS / DNS-SD, multicast doesn't cross a router by default, so the advice is to turn on an mDNS reflector or proxy and re-broadcast discovery across the boundary.

That's sound advice — and it was irrelevant here. The hub and its devices were on the *same* subnet, so nothing had to cross a router for them to find each other. Multicast discovery within one link was never the thing at risk. On the network itself, IGMP snooping was off and mDNS was on, which is the benign, "leave discovery alone" state.

I checked it because it's cheap to check. It was not the problem. But it did sharpen the question: if the devices share a link and the link is allowed to carry multicast, what's left that could stop two devices on it from reaching each other?

## The actual bug — two isolation switches, one of them wrong

There are two settings in this class, they live in different places, and their names are close enough that it's easy to treat them as the same switch. They are not:

- **Network isolation** — a property of the *network* (the VLAN). It blocks that network from every other internal network. This is segmentation. It's the one you want on.
- **Client isolation** (sometimes "L2 isolation" or "device isolation") — a property of the *Wi-Fi SSID*. It stops two clients **on the same SSID** from talking to each other. Not other networks — each other.

My IoT SSID had **client isolation turned on.** Which meant that on the IoT network, no device could reach any other device *at all*. A hub and a bulb sharing that SSID could not exchange a single packet. Matter commissioning needs exactly that link — the controller handing the device its credentials over the local connection, and discovery resolving between them once they're on it. With client isolation on, the hub could reach the internet and do nothing else. It was, for Matter's purposes, marooned.

I turned **client isolation off** and left **network isolation on**. The hub appeared in the app immediately — same device, same cable, one switch flipped. The IoT network still cannot reach my main network or anything on it; only device-to-device traffic *inside* the IoT network became possible.

The two switches side by side, since this is the thing that eats an evening:

- **Client isolation ON + network isolation ON** → devices can't reach *each other* and can't reach other networks. Matter can never work. *(This is where I was.)*
- **Client isolation OFF + network isolation ON** → devices can reach each other on the same link, and still can't reach anything else. **This is what Matter wants.**

Whichever router or access point you own, the shape is the same: look for a **client / device isolation** setting *on the SSID or wireless network*, separate from the **network isolation** setting on the VLAN. Vendors call both of them "isolation," which is the entire trap.

## Why commissioning needs the two devices to share a link

It's worth knowing *why*, because it tells you when this bites and when it doesn't.

Matter runs over IP, and its operational traffic is **IPv6** — unicast and multicast. Discovery between a controller, a hub, and a device is **mDNS / DNS-SD**, which is *link-local multicast*. Multicast does not cross a router unless you explicitly make it, so:

- If the hub and the device are **on the same link**, discovery and commissioning are supposed to just work over that link. No routing, no reflector, nothing.
- If they're **on different VLANs**, you're now doing real work: an mDNS proxy scoped to both, IPv6 enabled on both, and firewall rules that let the pair talk — the fragile path.

Client isolation breaks the first case by making a single link behave like many. You've set up the "easy" topology and then quietly disabled the one thing it depends on.

There's a commissioning detail that follows from this: **during pairing, the phone has to be on the same link as the device too.** The phone hands the Wi-Fi credentials over the local connection. So the sequence that works is: join the phone to the IoT SSID, pair the device, then move the phone back to your main network. After it's paired, day-to-day control runs phone → cloud → hub → device, so the phone's network stops mattering.

## The trade, honestly

Turning client isolation off is a real change, not a free one. With it on, a compromised IoT device is boxed in — it can't even probe its neighbours. With it off, it can. That's a genuine loss of defence in depth.

What it is *not* is the same as letting those devices onto your main network. The comparison that matters is between two different-sized holes:

- **IoT devices with client isolation off** → a bad device can reach the other appliances in that VLAN. It still cannot reach your main network, your DNS resolvers, or anything wired off it.
- **The same devices parked on your main network to dodge the problem** → a bad device shares a broadcast domain with your infrastructure.

The second is a much bigger bite. Keep the network isolation, drop the client isolation, and keep the vendor gadgets in their own lane.

## What I'd still tighten

Two things I'd do before a bigger Matter rollout:

**One — give the IoT network a routable IPv6 prefix, even though same-link works without it.** Matter's operational traffic is IPv6-only, and within a single link, link-local addresses plus the RAs already present are enough — which is why my setup came up at all. But the moment anything becomes prefix-dependent (a second subnet, a Thread border router, the mDNS-proxy path), link-local isn't enough. A **ULA (`fd00::/8`)** on that VLAN fixes it with no ISP involvement and doesn't change when your provider hands you a new prefix. This is the cheapest robustness you can buy.

**Two — re-check this after any firmware update or SSID edit.** Client isolation is one checkbox, it's easy to re-enable while "tidying up," and its symptom is invisible: the device keeps working over the internet and just stops existing in the app. If a hub that used to be visible goes missing, this is the first thing I'd look at.

The short version: when a Matter device has internet but never shows up, don't reach for the firewall or the mDNS reflector until you've checked the **client isolation** switch on the SSID. There are two isolation switches. One is segmentation you want. One makes your own devices strangers to each other.
