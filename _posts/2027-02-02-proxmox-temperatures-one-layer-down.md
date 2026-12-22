---
layout: post
title: "Proxmox Won't Give You Temperatures. Your Nodes Already Have Them."
subtitle: "The API has no temperature field and lm-sensors isn't installed. The readings were one layer down the whole time."
date: 2027-02-02 00:01:00 -05:00
tags: [proxmox, homelab, monitoring, linux, self-hosting]
devto: true
bsky: |
  Proxmox reports CPU load, memory and disk usage — and no temperatures at all. lm-sensors isn't installed either.

  The readings were already sitting in /sys/class/hwmon, read-only.

  One trap: the hottest chip is not always the CPU.

  Link in bio.
---

I run Proxmox on two old laptops and a TerraMaster NAS, and my dashboard already shows CPU and RAM per node. What it doesn't show is temperatures — and on two nodes that are former gaming laptops doing server duty, that's the number I actually want to watch.

So: add CPU and disk temperatures to the dashboard. It took three passes, because the first two routes dead-end the way most homelab monitoring does.

## Attempt #1 — ask Proxmox

The obvious first move is the Proxmox API. It already knows everything else about the node, so there must be a temperature field.

There isn't. The node status endpoint returns load average, memory, rootfs, CPU usage, uptime — and no temperature anywhere in it. This isn't a field I failed to find: the API has no thermal data at all. The node's own web UI doesn't show it either, for the same reason.

Second swing in the same direction: `lm-sensors`. If the API won't tell me, read the sensors directly. Except `sensors` isn't installed on either node, and the point was to add monitoring without installing anything on two production boxes I'd rather not disturb.

Both of the "obvious" routes are dead. In a lot of homelab write-ups, this is where the project stops and you install `lm-sensors`, or you shelve it.

## Attempt #2 — read what the kernel already knows

The kernel already has every temperature on the board. On Linux, sensor chips are exposed as files under `/sys/class/hwmon`, and reading them is just `cat`. No package, no daemon, no change to the host.

On the Intel nodes, the CPU driver is `coretemp`, which gives you a per-core reading plus a `Package id 0` line — the one you actually want. An NVMe drive exposes a `composite` temperature through its own `nvme` hwmon driver. That's the whole CPU + boot-disk picture, read-only, from files that were already there.

The catch is that `/sys/class/hwmon` doesn't hand you a tidy list of "CPU: 48°C". It hands you a pile of chips with driver names, and several of them are hotter than your CPU.

My first instinct was to grab the hottest reading and call it the CPU. On the Acer, that returns **58°C** — from `pch_cannonlake`, which is the *chipset*, not the processor. The actual CPU package is sitting at **48°C** underneath it. There's also a `jc42` module sensor and an `acpitz` ACPI zone in the same pile, both meaningless for this. On the NAS, the hottest chip is the **network controller** at 42.5°C, ahead of the CPU package at 42°C. A "hottest reading" heuristic would have labelled the NIC as the CPU.

You have to pick by driver, not by temperature:

- `coretemp` on Intel, `k10temp` on AMD — those are the CPU package drivers.
- Within that driver, prefer the label containing `package`, not an individual core.
- Everything else — `acpitz`, `BAT0`, the wireless NIC, the GPU — gets ignored on purpose.

The chips are hotter, colder, and named after hardware you've never thought about. The driver name is the only reliable way to know what a temperature belongs to.

## Attempt #3 — disks, without waking them

Disk temperatures aren't in hwmon. That's `smartctl`.

On the two Proxmox nodes this is easy — a SATA SSD in the Acer, an NVMe in the Omen, both reporting cleanly. The NAS is the problem. It holds four spinning archive drives that spend most of their life spun down. A dashboard widget refreshing every 30 seconds would run `smartctl -A` against them 120 times an hour — and every one of those reads spins a sleeping disk back up, defeating every spin-down the drives have.

The fix is `smartctl -n standby`. That flag makes smartctl return *without touching* a disk that's in standby, so a sleeping drive costs nothing to poll. The temperature comes back absent, and the script turns that into an `asleep` row — the disk is still visible on the card, just labelled "asleep" instead of showing a number. An awake disk is read normally. Now the poll is free on the exact disks most likely to be asleep, and the widget shows the honest state instead of a number that required waking a drive to obtain.

## The bug that looks like "the host has no sensors"

Worth calling out because it cost me a confusing half hour and it fails *silently*.

The remote read runs as a shell script piped over SSH. My first version passed the smartctl flag as an argument after the script — `/bin/sh -s -n standby`. The problem: everything after `-s` is parsed by `sh` itself, not passed through, and `-n` happens to be sh's **noexec** flag.

So `sh -s -n standby` doesn't run the script with a flag and doesn't error. It *syntax-checks* the script, runs nothing, and **exits 0 with empty output**. The dashboard card then renders with no rows and no error — which reads exactly like a host that has no temperature sensors at all. The bug and the absence it imitates look identical.

The fix is to bake the flag into the script text instead of passing it on the command line. Now the command ends cleanly at the shell and the flag travels inside the payload. (The self-test asserts exactly that — `remote_cmd()` must end at `/bin/sh -s` — because it's the kind of thing that's invisible until it silently produces nothing.)

## What it looks like now

One single-file Python service, standard library only, no dependencies. It SSHes to each host — Proxmox as root, the NAS as an unprivileged user with sudo, since that box refuses root by policy — reads the sensors, and serves a small JSON array:

```json
[
  { "title": "Acer · CPU", "label": "47 °C" },
  { "title": "Acer · Disk sda", "label": "35 °C" },
  { "title": "NAS · Disk sdb", "label": "asleep" }
]
```

A Homepage `customapi` widget reads it directly. Each host gets one SSH connection multiplexed over a control socket, so a 30-second refresh doesn't pay a handshake every time. An unreachable host becomes a single `unreachable` row rather than blanking the whole card — one dead node shouldn't take the others' temperatures off the dashboard with it.

Live right now: Acer CPU 47°C, Omen CPU 51°C, NVMe 38°C, and the NAS's four drives at 32/38/40/39°C with the spun-down ones reading "asleep".

## What I'd flag

- **The nodes have no idea this is happening.** Nothing was installed or changed on either box, and the reads are read-only by construction. That was the whole point — I didn't want to touch two hosts that are busy doing other things just to add a thermometer.
- **The PCH confusion will bite anyone reading hwmon directly.** If you skip the driver-name check and take the hottest value, you'll report the wrong chip, and you'll never notice because the number looks perfectly plausible. Naming the driver in the label is the cheap insurance.
- **Silent-empty is the failure mode to watch for in any SSH-piped script.** `sh -s <flags>` running nothing and exiting clean is the worst kind of bug — it produces a blank result that looks like a real answer. Bake flags into the payload, and assert the command shape in a test.

The lesson generalises past temperatures: "the API can't do that" is where most homelab monitoring stops, and it's usually wrong. The data wasn't missing — it was one layer down, in a sysfs file the kernel was already keeping.
