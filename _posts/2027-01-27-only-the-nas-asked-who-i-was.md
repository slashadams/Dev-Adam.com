---
layout: post
title: "Only the NAS Asked Who I Was"
subtitle: "Every other service on the LAN just opened a socket. SMB was the one that went through a Windows credential — and the fix for it was written down, but never actually on the machine."
date: 2027-01-27 00:01:00 -05:00
tags: [self-hosting, nas, smb, windows, credentials, homelab, troubleshooting]
devto: true
bsky: |
  Every restart, both mapped drives to my NAS came back red-X. The server was fine the whole time.

  SMB was the only service on the LAN that asked Windows who I was — which is why the NAS broke and Jellyfin and Pi-hole never did.

  And the check I used to verify the fix was lying to me.

  Link in bio.
---

Every time I restarted my laptop, both mapped drives to my NAS came back with a red X. Not sometimes — every time. The NAS itself was up, the shares listed fine, and a ping was clean. So the drive was dropping for a reason that had nothing to do with the drive.

Here's what it turned out to be, and the two things that made it take longer than it should have: a fix that was written down as done but was never actually on the machine, and a check that told me the opposite of the truth.

## The theory that looked right and wasn't

The laptop runs a VPN, and the SMB client log was full of *"the network path cannot be located"* warnings pointing at the NAS, on both the SMB port and the QUIC port. VPN, plus LAN reachability, plus those warnings is a tidy story: the VPN is grabbing routing and blocking the LAN.

It was wrong, and the reason it was wrong is the useful part. **If the VPN were blocking the LAN, it would block *everything* on it.** Jellyfin, Pi-hole, Syncthing — all on the same subnet — worked flawlessly. So the VPN was not the problem.

Why was the NAS the only thing that broke? Because of how each service authenticates. Jellyfin, Pi-hole and Syncthing all speak plain HTTP: an app opens a socket to a port and gets data back. There's no login tied to your Windows account and no credential store involved. SMB is the one service in that list that goes through **Windows' Credential Manager and an NTLM login** — the NAS has to know *which user* you are. Nothing else in the stack ever asks.

So the NAS was the single thing downstream of a credential. Which meant the credential was the place to look.

## The mapping was persistent. The credential wasn't.

`net use` showed both drives `Unavailable`:

```
Status       Local     Remote              Network
--------------------------------------------------------------
Unavailable  R:        \\<nas>\<share-a>   Microsoft Windows Network
Unavailable  Z:        \\<nas>\<share-b>   Microsoft Windows Network
```

Both mappings *are* persistent — they live under `HKCU\Network`, so Windows tries to reconnect them at every logon. That's the whole trap: the mapping comes back, so the drive appears and tries to authenticate, but with no saved credential it logs in as my *Windows* account — which the NAS has no Samba user for, so it's rejected. Red X, every boot.

The way to see the missing piece:

```
cmdkey /list
```

Zero stored credentials. The mappings were persistent; the credential they needed was not.

## The check that lies to you

This is the part I'd want someone to hand me earlier. I was working on the laptop over SSH, and from that session `cmdkey /list` said **`* NONE *`** — even after the credential had been created. The same command, run in the machine's own interactive session, listed it fine.

The reason is that Windows refuses a **non-interactive logon** access to the credential vault at all. Reading the store from a fresh SSH session returns **error 1312, `ERROR_NO_SUCH_LOGON_SESSION`** — "no such logon session" — and the enumeration comes back empty. It isn't saying "there are no credentials." It's saying "you're not allowed to see them from here," and it says it by looking exactly like an empty vault.

So the two facts that had been fighting each other were both true: the notes said the credential had been stored, and my check said it hadn't. The check was the liar.

## The fix

One persistent credential, then remap — from a **normal** prompt, not "Run as administrator," because credentials and mappings made in an elevated session live somewhere your normal login can't see:

```
cmdkey /add:<nas> /user:<NAS-HOST>\<user>     # prompts for the password, masked
net use R: /delete /y
net use Z: /delete /y
net use R: \\<nas>\<share-a> /persistent:yes
net use Z: \\<nas>\<share-b> /persistent:yes
```

Leaving `/pass` off is deliberate — it prompts, so the secret stays out of your shell history and out of the process list.

Then check the persistence, because that's the whole ballgame:

```
cmdkey /list:<nas>
```

The entry has to read **Persistence: Enterprise** (or Local). If it says **Session**, it's thrown away at the next reboot and you've just reproduced the bug.

And **don't reset the SMB password on the NAS.** Every device that ever connected holds a saved copy of it; a reset invalidates all of them at once, and the mismatch you're staring at becomes one you created.

## How I knew it stuck

The reboot is the test — not the moment it reconnects, because "it reconnects" was exactly the thing that was session-only and fake.

Restart. Both drives come back on their own, no prompt, no red X. Done.

What I'd still improve: none of this is visible from the error. Windows gives you the same "password incorrect" for a missing credential, a stale one, and a genuinely wrong one — and the one place that would tell you the difference, the credential store, refuses to show it to you from a remote session. That's an evening lost to a diagnostic that answers a question you didn't ask.

## The one thing to take

When one thing on a network breaks and everything else on the same subnet is fine, stop looking at the network. Ask what's *different* about that one service. Here it was the only one that needed a credential — and that's where the bug was the whole time.
