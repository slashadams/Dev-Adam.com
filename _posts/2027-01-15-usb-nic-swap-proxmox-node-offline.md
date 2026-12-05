---
layout: post
title: "Swapping a USB NIC Took My Proxmox Node Off the Network"
subtitle: "A drop-in adapter swap renamed the interface — and the boot that followed broke two more services."
date: 2027-01-15 00:01:00 -05:00
tags: [proxmox, homelab, networking, nfs, self-hosting]
devto: true
bsky: |
  Swapped the USB NIC on my Proxmox node. It booted offline: the bridge was pinned to the old adapter's name.

  The same boot stranded two NFS mounts and stopped a container pinned to a render node.

  Two devices I thought had moved were two different ones.

  Link in bio.
---

The node's onboard Ethernet is physically broken — the RJ45 port won't hold a plug — so the whole box rides a USB Ethernet adapter. That's been fine for years. When a 2.5G adapter showed up, the swap looked like the easiest thing in the world: pull the 1G adapter, plug in the 2.5G one, reboot.

The node booted to a login prompt and was completely unreachable. No ping, no SSH, nothing in the Proxmox UI — because the UI lives on the node.

## The name is the MAC

USB Ethernet adapters get their interface names from the hardware address. The kernel names them `enx` followed by the MAC address with the colons stripped out. Plug in a different adapter and you get a different MAC, which means you get a *different interface name*.

My bridge config didn't care that the hardware had changed. It was still pinned:

```
auto vmbr0
iface vmbr0 inet static
    address 192.168.1.10/24
    gateway 192.168.1.1
    bridge-ports enx<old-mac>
```

`vmbr0` is the Linux bridge every container hangs off, and its `bridge-ports` line named an interface that no longer existed. At boot the bridge came up with no port — the node had an operating system, a running Proxmox stack, and no network path off the machine.

The fix is one line in `/etc/network/interfaces`. Repoint `bridge-ports` at the new name, then apply it without a reboot:

```bash
cp /etc/network/interfaces /root/interfaces.bak
# edit bridge-ports to the new name
ifreload -a
```

`ifreload -a` re-reads the config and reconciles the running state, so the bridge came up right there. The link negotiated at **2500 Mb/s** — the upgrade worked. Getting to that point meant sitting at the console, because a node with no network is a node with no SSH.

## The mount message I almost ignored

While I was in there I checked for anything else the boot had left broken, and `systemctl --failed` had two units:

```
mnt-pve-nas-media.mount        loaded failed failed
mnt-pve-nas-sync-bind.mount    loaded failed failed
```

Two NFS mounts were down — one was the media export the Jellyfin container reads from, the other a sync export. Not logged-and-recovered: actually not mounted.

The cause follows directly from the network failure. NFS mounts marked `_netdev` are ordered after the network, so at boot they wait for it. But the network never came up — it was waiting on a dead interface name — and a mount with no `nofail` that times out is **failed for good**. Linux NFS mounts don't quietly retry in the background. By the time I fixed the network by hand, the mounts had already waited about ninety seconds, given up, and gone into a failed state. Fixing the network didn't bring them back.

Digging into `/etc/fstab`, there was a second bug hiding: the same export was listed **twice**, on consecutive lines. Duplicate entries make `systemd-fstab-generator` exit non-zero on every single boot:

```
Failed to create unit file '.../mnt-pve-nas-sync-bind.mount', as it already exists.
Duplicate entry in '/etc/fstab'?
```

Nobody had noticed, because the mounts had always come up anyway. It was a landmine waiting for exactly the kind of boot that finally happened.

The fix was to drop the duplicate and add `nofail` to both NFS entries, so a future network hiccup can't strand a mount for good:

```
192.168.1.50:/export/media  /mnt/pve/nas-media      nfs  vers=3,_netdev,nofail,noatime,ro  0 0
192.168.1.50:/export/sync   /mnt/pve/nas-sync-bind  nfs  vers=3,_netdev,nofail,noatime     0 0
```

```bash
systemctl daemon-reload
mount -a
```

Both came back at 11 TB each.

## A container that pinned the wrong render node

The last casualty was the Jellyfin container. It refused to start — in both boots that day — with:

```
Device /dev/dri/renderD129 does not exist
```

Its config hardcoded a specific DRM render node for hardware transcoding. On this boot, only `renderD128` existed.

The obvious explanation is that the kernel renumbered the render nodes and the container was pinned to a stale number. **That explanation is wrong here, and believing it would have sent me to the wrong fix.** `renderD128` is the discrete GPU and always has been. `renderD129` was the *Intel* integrated GPU, and it only ever existed because an earlier session had loaded the `i915` driver by hand.

This boot, `i915` didn't load. It's blacklisted in `/etc/modprobe.d/blacklist.conf`, and `systemd-modules-load` refuses to load a blacklisted module — so a `/etc/modules-load.d` entry pinning it can never actually work. With no driver, the integrated GPU sits on a generic framebuffer with no render node at all.

So the two numbers weren't the same device that moved. They were two different GPUs, one of which had quietly stopped existing.

Repointing the container at the node that *did* exist got it running — the media mount populated and the service answered 200. But there's a real decision underneath it, because the transcoding design here was Intel QuickSync. Pointing it at the other GPU is a working fix, not the intended one. Either the integrated GPU comes back deliberately — un-blacklist the driver and load it after boot — or the transcoding path migrates to the discrete card on purpose. Right now the encoding config still names the device that's gone.

## What I'd do differently

- **Treat an adapter swap as a maintenance window, not a plug-and-play.** You will be at the console, because the failure mode is losing the network. Don't plan it as a five-minute swap you do over SSH.
- **Update `bridge-ports` in the same breath as the physical swap.** Get the new interface name from `ip link` and edit the config before you reboot, not after you've lost access.
- **Put `nofail` on every `_netdev` mount.** A mount that can strand the boot — or silently die for good — is a design flaw, not bad luck.
- **Reference devices by their `by-path` symlink, not by number.** The render node number is not stable across driver changes, and a `/dev/dri/by-path/...-render` link survives whatever the kernel decides to call things next.
- **Read `systemctl --failed` after any reboot where something flashed past.** The flash was the real problem; the thing I was looking at was the second problem.

One adapter. Three services. All of it from a name that changed because the hardware did.
