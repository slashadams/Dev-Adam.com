---
layout: post
title: "Your Monitor Said \"All Clear.\" It Wasn't Looking."
subtitle: "A health check that had been silently skipping the one drive it existed to watch."
date: 2027-02-08 00:01:00 -05:00
tags: [self-hosting, monitoring, homelab, zfs, storage, agents]
devto: true
bsky: |
  My NAS drive check had been reporting "all clear" for weeks. It was only reading three of the four drives.

  The drive it skipped was the oldest and most worn — the exact one it existed to watch.

  A monitor with a hole reads healthy. Link in bio.
---

Every morning at 6am, a script on my NAS wakes up, checks the health of every drive in my ZFS pool, and — if everything is fine — says nothing. That silence is the all-clear. No news is good news.

It had been silent for weeks. It was also only reading three of the four drives.

## The check that passed

The script discovers which drives to check by asking ZFS itself, rather than hardcoding `/dev/sdX` names (those shift between reboots). It pulls the pool members out of `zpool status`, strips the partition suffixes, and loops over the result — SMART health, reallocated sectors, pending sectors, temperature.

The discovery step was one line of `awk`, and that line had a hole. It matched a field that was exactly `sdX` — the device name and nothing after it. But one member of my pool isn't a whole disk. It's a partition: `sda1`. The trailing `1` meant the pattern didn't match, so `sda1` was quietly dropped from the list.

The script checked `sdb`, `sdc` and `sdd`, found nothing wrong, and reported healthy. It never opened `sda` at all.

Here's the part that stings. I'd swapped that specific drive in two months earlier, when it replaced one that had started throwing pending sectors. The replacement is *used* — about 61,000 power-on hours, roughly seven years of spinning. It is, by a wide margin, the drive most likely to fail and the one most worth watching. And the daily check that was supposed to watch it had been skipping it the entire time.

## A green checkmark is only as good as what it inspects

The fix is two characters. Broadening the pattern to `sd[a-z]` and stripping the trailing digits means the partition matches, gets normalized to `sda`, and ends up in the list like everything else. Now the check reports all four drives.

But the bug is more interesting than the fix, because it isn't really about `awk`.

A monitor has two jobs, and we only test one of them. The first is *liveness*: did the job run? The second is *coverage*: did it actually look at the thing it's supposed to look at? A liveness ping — a heartbeat, a "job completed" timestamp — proves the first and says nothing about the second. And the failure modes are indistinguishable from the outside. A monitor that runs perfectly and checks nothing produces the same output as a monitor that runs perfectly and finds nothing: silence.

That's the trap. "It's been quiet, so it must be fine" is only true if the check is looking. A monitor with a hole in it reads healthy.

## The same bug, one room over

What made this worth writing up is that the *same day*, the same mistake turned up somewhere else.

I run a small triage reader alongside the alerting: it scans the alert channel, picks out the messages that are actually incidents, and flags them. It decides what's an incident by looking for a marker — an emoji signature at the top of each alert. Those markers had been written when only three sources existed, and had never been updated as more alert streams were added. So when the SSD-wear check, the public-site check and the network monitor started posting their own alerts, they carried no marker the reader recognized. The reader walked right past them.

Same shape as the drive bug. The mechanism was healthy and running. Its list of things-to-watch was stale, so half the alerts it existed to catch never got caught. The reader had no hole in its code — it had a hole in its coverage, which is worse, because there's no error and no symptom.

Fix was to extend the marker list to every surface's signature, and — because two alert streams turned out to be delivering to rooms the reader never scanned at all — to point those streams at the room the reader actually reads. An alert that arrives somewhere nobody is looking is the same as no alert.

## How to test a monitor

The lesson I've kept from both of these: **don't test that your monitor ran. Test what it looked at.**

The way I do that now is to make the check print every item it claims to be watching. If I think I have four drives in the pool and the morning output lists four, coverage is real. If it lists three, I've found the hole before it ever matters. For the alert reader, the equivalent is a dry run that prints every marker it knows — if a stream is posting alerts that no marker covers, that shows up immediately instead of silently.

A heartbeat proves the pulse. It doesn't prove the eyes are open.

## What I'd still tighten

The discovery is still string-matched against `zpool status` output, which is one format change away from breaking in a new and creative way. The more durable version reads the member list straight from a structured source, so a partition, a label, or a `/dev/disk/by-id` path all land in the same place. That's the next pass.

Until then: the daily output now prints all four drives, including the old one — and for the first time in weeks, that check is actually looking at the drive that matters.
