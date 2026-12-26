---
layout: post
title: "The Backup That Ran All Week and Saved Nothing"
subtitle: "Every night the job logged \"finished\" and exited 0. Two containers had nothing to restore — and the reason was sitting in the log the whole time, in a line nobody was reading."
date: 2027-02-10 00:01:00 -05:00
tags: [proxmox, homelab, backups, devops, automation]
devto: true
bsky: |
  Every night for five nights, my Proxmox backup job ran, logged "finished", and exited 0.

  Two containers had nothing to restore. A migration had moved them, and the script still named the node they used to live on.

  Link in bio.
---

I run two Proxmox nodes, deliberately unclustered. Every night a wrapper script backs up the containers that matter: dump each one locally, pipe the archive to the NAS, delete the local copy. One line per container:

```bash
backup-lxc-to-nas.sh <ctid> node1 suspend
backup-lxc-to-nas.sh <ctid> node1 suspend
backup-lxc-to-nas.sh <ctid> node2 suspend
```

That second argument is the node the container lives on — the pipeline SSHes into that host, runs `vzdump`, and pulls the finished archive back. Explicit, easy to read, and correct right up until it isn't.

Then I moved two containers to the other node. Stop, dump, restore — no live migration, because the nodes aren't clustered. The move went fine. I updated my notes, checked the services came up, moved on.

I did not update the backup wrapper. It still called those two containers on the node they used to live on.

## What the wrong node does

Nothing, and it does it quietly.

`vzdump` run against a host that doesn't have the container doesn't produce a partial archive or a loud error. It produces nothing. The pipeline's next step — find the newest `vzdump-lxc-<ctid>-*.tar.zst` — finds nothing, prints `ERROR: no archive found`, and exits non-zero.

That's where the wrapper's failure guard catches it. It writes one line to the log:

```
--- CTxxx (file-sync) ---
ERROR: no archive found for CTxxx
WARNING: CTxxx backup failed
```

and carries on to the next container. Which is correct behaviour for the run — one bad container shouldn't abort the other five. But look at what the run told the outside world: nothing. The per-container failure went to a log file, and the job finished normally.

Every night said "ran". Nothing was missing until restore day.

## A log line is not an alert

That's the actual bug, and it's one I'd made before. A failure that exists only as text in a file nobody opens is not a notification — it's a diary.

So I added a monitor (a separate change, the day before this one). The wrapper now posts to an alerts room naming every container that failed, and pings a dead-man's switch so a job that never ran at all is distinguishable from a job that ran and failed.

A day later, it fired:

> **Backup failure** — nightly LXC backup
> - the file-sync container
> - the remote-access container
> -> zero archives since the move — 5 nights unbacked.

Five nights. The monitor had existed for one night, and it caught a gap that had been open for five.

## The fix isn't the hostname

The obvious repair is to edit those two lines and point them at the node the containers live on now. That fixes today. It does not fix the class of bug — a human has to notice the move and remember the script, every time, forever.

So the fix removes the hostname instead. The pipeline already had an auto-detect mode; it was just being overridden by the explicit argument:

```bash
# which node holds this container's conf?
if ssh root@node1 "test -f /etc/pve/lxc/${CTID}.conf"; then
  NODE=node1
elif ssh root@node2 "test -f /etc/pve/lxc/${CTID}.conf"; then
  NODE=node2
fi
```

Every wrapper line now passes `auto`:

```bash
backup-lxc-to-nas.sh <ctid> auto suspend
```

If a container moves again, the wrapper needs no edit. There's no mapping left to keep in sync, because the node is derived from where the container actually is rather than remembered.

## The second thing the sweep caught

While testing the fix I found a container whose backups had been reporting failed for days — and hadn't failed at all.

It was a Pi-hole. Its archives were being written to the wrong dataset. The node it lives on has a mount to the NAS that exports a *different* dataset than the pipeline verifies against, so a perfectly good archive landed at one path while the post-copy check looked at another. Healthy backup, false failure — the mirror image of the first bug, where a real failure hid and a fake one kept alarming.

The fix was to route that node's copy through the same path the other branch already used, and move the misplaced archives into the canonical dump directory. Both branches now write to the same place, and the verify checks the file that was actually written.

## Proving it closed, not just patched

Two things I wanted to see before calling it done, because "the script says it worked" is the whole problem I'm trying to solve:

- **re-run each affected container live** — archive produced, copied to the canonical dataset, verify passed, exit 0;
- **check the archive itself** — `zstd -t` integrity clean, not just "a file with the right name exists."

All four containers I re-ran came back clean. The five-night gap is closed, and the archives the drift scattered into the wrong directory are back with the rest.

## What I'd still change

- **The per-container failure should be its own signal.** A container that fails today writes a WARNING line and the job still exits 0. The alert I added catches the content, but the exit code lies by design — I'd rather the run's status say a container failed than rely on a downstream reader to notice.
- **The copy pipes don't set `pipefail`.** `ssh source "cat archive" | ssh nas "tee dest"` — if the source read dies mid-stream, the destination can end up truncated or zero-byte and the pipeline reports success. I left it out of this change on purpose, since it's a separate fix, and it's next.

The lesson I keep re-learning: automation that *names* the thing it operates on goes stale the moment the thing moves. Point it at the source of truth and let it look.
