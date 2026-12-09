---
layout: post
title: "Your \"Zigbee Hub\" Might Only Speak Its Own Brand"
subtitle: "\"Zigbee 3.0\" on the box tells you which protocol the radio speaks. It does not tell you that the Zigbee device already in your drawer can join it. A $48 hub looked perfect until I read one line of the spec."
date: 2027-01-21 00:01:00 -05:00
tags: [smart-home, zigbee, home-assistant, self-hosting, networking]
devto: true
bsky: |
  Hubs are sold by protocol name, not compatibility. I nearly bought a $48 "Zigbee 3.0" hub whose Zigbee radio only pairs the vendor's own devices.

  Zigbee is an open standard. Hub vendors are not.

  Check for third-party support, not the word "Zigbee."

  Link in bio.
---

I run a small homelab and I keep smart-home gear on its own IoT network, away from the machines I actually care about. What I did not have was a Zigbee radio in the house — and that is the piece that had been quietly limiting what devices I could buy.

The plan was one box: add Zigbee and Thread, stay out of a new vendor ecosystem, spend as little as possible. That last part is what made the search interesting, because the cheap box that looked perfect was perfect right up until one line of the spec sheet.

## The buy that looked obvious

Aqara's **Smart Hub M100** is $47.99 on Amazon and its marketing copy checks every box I had:

> Thread border router · Zigbee 3.0 · Wi-Fi 6 · BLE 5.2 · Matter controller and bridge

Thread border router *and* Zigbee *and* a Matter bridge, for under $50. Local automations, no subscription, a USB-A plug with no cable to lose. If you are inventorying features, nothing at three times the price obviously beats it.

Then I read the device list.

## The line that kills it

**The M100's Zigbee side is Aqara-only.** The radio speaks Zigbee 3.0 — and it will pair exactly one brand of Zigbee device: Aqara's. No IKEA. No Philips Hue. No Sonoff. Nothing you already own that is not Aqara.

If you have a drawer of Zigbee sensors from three vendors, that box is a wall in front of all of them. It also caps you at **20 Zigbee devices** in mixed mode (20 Zigbee + 20 Thread; a Thread-only setup goes higher). For a couple of rooms that is plenty. If the plan is "eventually everything," it is a ceiling you will hit and resent.

To be clear, that is not a scam and Aqara is not hiding it — it is in the specifications, and third-party Zigbee support is exactly the thing a spec sheet will not put in the headline.

## "Zigbee" describes the radio, not your device

Here is the mental model that fixes the whole category.

**Zigbee is an open standard at the *radio* layer.** Two Zigbee chips from different vendors can find each other and exchange frames. That part is genuinely interoperable.

**The lock-in lives one layer up, in the hub's device table.** A hub ships an application that decides which devices it will commission and how it exposes them. A vendor can ship a standards-compliant radio and a closed device table — and that is a completely rational business decision, because the hub is cheap and the sensors are the margin.

So the logo on the box — "Zigbee 3.0," "Zigbee," the little zigzag — tells you what the *radio* speaks. It tells you nothing about what the *hub will accept*. The word that matters is not on the box at all: it is **"third-party devices supported."**

Aqara is one example. It is not the only one, and the pattern shows up anywhere hubs are sold by protocol name: the standard is open, the vendor's list is not.

## How to check before you buy

Three things, in order, and none of them are the word "Zigbee":

1. **Look for a *third-party* support line, not a protocol line.** "Supports Zigbee 3.0" tells you the radio. "Works with IKEA, Philips Hue, Sonoff" tells you the device table. If you cannot find the second sentence, assume it does not exist.
2. **Find out what software actually runs the radio.** Two hub designs exist. One exposes a raw coordinator that Home Assistant's **ZHA** or **Zigbee2MQTT** drives — those two projects maintain enormous device databases and will pair almost anything. The other runs only the vendor's own app, where the device list is whatever the vendor decided. A hub that can hand its radio to ZHA or Zigbee2MQTT is a hub with no lock-in. A hub with its own app and nothing else is the opposite.
3. **Match the box to the devices you already own, not to the spec sheet.** The most common way to waste $50 here is to buy the most feature-complete hub and then discover the scanner, switch and door sensor already in your drawer are the wrong brand.

If your answer to "are you staying in one brand?" is yes, a cheap vendor hub is fine — you are buying convenience you do not have to maintain. If the answer is no, no vendor hub is the right shape, however open it sounds.

## The open path, and what it costs you

The alternative is not another hub. It is a **coordinator**: a bare radio stick that plugs into a host you already run and hands its radio to ZHA or Zigbee2MQTT. Same software, no vendor account, and the device database is the community's rather than one brand's.

- **Sonoff ZBDongle-E** — about $18–20, and Sonoff documents the flash path themselves.
- **Pre-flashed sticks** (a Gelidus/`ZB-GW04` style RCP dongle) — around $18, already in the mode you want.
- **SMLIGHT** — roughly $30–70 depending on model, and the interesting one if you want it in the rack: their units run the border-router role on-board over Ethernet and PoE, no host needed, on open firmware.

The trade is real and worth stating plainly: **one radio equals one protocol.** Multiprotocol — Zigbee and Thread on the same stick at once — is deprecated and unstable, which is why the official Nabu Casa stick ($49) does Zigbee *or* Thread, one at a time. A hub that runs both simultaneously is doing it with two chips, which is the thing you are paying the vendor for.

And the coordinator route means *you* build the host: Home Assistant on a VM or LXC, USB passthrough, and the OTBR add-on if you want Thread as well. On a homelab you already run, that is an afternoon. For someone who does not want to run a server, it is the whole problem.

## What I actually did

Given all of that, I moved up one rung rather than down: the **Aqara M200 at $69.99**, over the M100. Not for the radio — it is the same Aqara-only Zigbee — but for the ceiling. **40 Zigbee + 40 Thread** instead of 20 + 20, plus Ethernet and PoE so it can live in the rack on one cable instead of hanging off a USB port in Wi-Fi range. The 127-device tier above it buys capacity I do not need; the M100's 20 is the one that felt genuinely stifling.

A vendor hub, deliberately chosen, on the IoT network, with the Aqara-only Zigbee limitation understood going in. That is the honest version of the decision: not "open," just correctly scoped.

If I were starting from an empty drawer and a rack full of Proxmox, I would do it the other way entirely — a $20 coordinator into Home Assistant, third-party Zigbee and all. That is the option I would point anyone at who asked "which hub should I buy" and had no brand loyalty to protect.

The lesson is smaller than the shopping trip: **"Zigbee" on the box is a radio spec, not a promise.** Read the line about third-party devices — or buy the stick that has no list to check.
