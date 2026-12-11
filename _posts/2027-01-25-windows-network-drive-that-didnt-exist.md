---
layout: post
title: "Windows Showed Me a Network Drive That Didn't Exist"
subtitle: "The share was connected and authenticated the whole time — it just had no drive letter. Explorer drew the rest, including a remove button that couldn't work."
date: 2027-01-25 00:01:00 -05:00
tags: [self-hosting, nas, smb, windows, homelab, troubleshooting]
devto: true
bsky: |
  Windows showed a network drive as unavailable, then refused to remove it.

  net use said the share was connected all along — with no drive letter attached. The "drive" was a phantom icon for a letter that was already released.

  Read the live connection before you trust Explorer.

  Link in bio.
---

A mapped network drive on my laptop went "unavailable," and Windows refused to remove it. A little later a share I opened looked like somebody had swapped my media library for a folder of backups. Neither thing was real. Both were Explorer showing me a picture of a state the machine was not in.

Here's the whole thing, and the one command that would have skipped straight to the answer.

## The drive that wouldn't go away

The drive showed up in This PC with the usual "unavailable" treatment. Fine — dead mappings happen. I right-clicked to remove it and Windows told me the network drive was unavailable. It wouldn't delete the thing it was complaining about.

So I went to the command line, where dead mappings are usually trivial to clear:

```
net use Z: /delete /y
```

And got:

```
The network connection could not be found.
More help is available by typing NET HELPMSG 2250.
```

`2250` means *the connection isn't in this session*. Which is a strange thing to hear about a drive that is visibly sitting in This PC.

## It's got to be a stale registry entry, right?

Persistent mappings live in the registry, so the next assumption was a leftover key that Explorer was still painting. That's usually where a "can't delete it" mapping is hiding:

```
reg query "HKCU\Network"
reg query "HKCU\Network\Z"
```

Both came back empty. No `Z` key, no mapping under the user hive at all. So it wasn't a stale persistent entry either — there was simply nothing there to delete, in either place Windows keeps these.

## The one command that explains it

`net use` with no arguments prints the live connections. Here's what it showed:

```
Status       Local     Remote                    Network

-------------------------------------------------------------------------------
OK                     \\<nas-ip>\<share>        Microsoft Windows Network
```

Read the columns. **Status: OK.** The share is connected and authenticated right now. **Remote:** the real share path. **Local: empty.**

That empty `Local` column is the whole story. It's a *deviceless* connection — an authenticated SMB session with no drive letter attached to it. It works, you can open the share, and it never appears as a drive letter. Which means `Z:` did not exist as a mapping anywhere on the system: not in `net use`, not in `HKCU\Network`, not in `subst`. There was nothing to delete, because the thing Windows was showing me was a **phantom icon for a letter that had been released**.

Explorer will happily draw a drive for a letter with no mapping behind it, and its own remove option then fails because it can't act on a connection that isn't in the session. The icon is a rendering, not a fact.

## The fix is to give the letter back to the connection that already works

The share is already authenticated in this session, so attaching a letter to it is instant and prompts for nothing:

```
net use Z: \\<nas-ip>\<share> /persistent:yes
```

`/persistent:yes` is the part that matters — that's what makes the mapping come back at the next logon. A bare `net use \\<nas-ip>\<share>` (no letter) is a deviceless connection, and Windows does not restore those at boot, which is a very easy way to end up right back here.

Then store the credential so a reboot doesn't ask again:

```
cmdkey /add:<nas-ip> /user:HOMENAS\<user>
cmdkey /list
```

Note the missing `/pass` on purpose — let it prompt, so the secret stays out of your shell history and the process list. When `cmdkey /list` comes back, the entry should read **Persistence: Enterprise**. If it says *Session*, that's the entry Windows throws away at reboot, and you've just re-created the bug.

Run those from a **normal** Command Prompt, not an elevated one. Mappings and credentials made in an admin shell live in a different session than your everyday login, so they're invisible when you're back as yourself — and a `cmdkey /list` from your normal prompt will show nothing.

## The trap that cost me more than the bug

When I re-attached the letter, I pointed it at the wrong share — not the one I actually browse, but a different one on the same NAS. The drive opened to a folder full of virtual-machine backups, and my media library looked like it had been replaced.

It hadn't. The files were exactly where they'd always been; I was looking at a different share. **An unreachable share and a wrong share both render exactly like an empty one**, which is a genuinely alarming thing to see when the folder in question is your movie library.

The fix is the same one command. Read the `Remote` column in `net use` and map *that* path — don't type the share name from memory:

```
net use Z: \\<nas-ip>\<share> /persistent:yes
```

## What I'd do first next time

Run `net use` before touching anything else. It prints two facts the GUI never shows together: the exact remote path of each connection, and whether a drive letter is attached. That single line tells you whether you're looking at a dead mapping, a deviceless connection, or a share you simply never mapped — three problems that Explorer renders with one identical "unavailable" icon.

I lost time to a drive letter that didn't exist and a share I wasn't actually pointed at. Both were visible in one command I didn't run until the end.

What I'd still improve: Windows gives the same broken-drive presentation to a released letter, a stale persistent mapping, and an offline NAS, and offers a remove option that silently can't work on two of the three. There's no hint in the dialog that you should go look at the live connections. The command line knows the difference; the shell doesn't tell you to ask it.
