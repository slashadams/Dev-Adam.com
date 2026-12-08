---
layout: post
title: "The NAS Password That Was Never Wrong"
subtitle: "Windows was replaying a saved credential instead of sending the one you typed — and resetting the password makes it worse."
date: 2027-01-17 00:01:00 -05:00
tags: [self-hosting, nas, smb, windows, credentials, homelab]
devto: true
bsky: |
  Windows asked for the NAS password after every reboot, then rejected the one you just typed.

  The password wasn't wrong — Windows replayed a stale copy it saved as "Session" and throws away at boot.

  The fix is one cmdkey line, not a password reset.

  Link in bio.
---

Every few restarts, Windows would ask for the NAS password, I'd type it, and it would tell me the password was wrong. Same password. Same NAS. Same every reboot.

The password was correct. The server was fine. The thing rejecting me was my own laptop — replaying a saved copy of an old credential and comparing the password I typed against the wrong one. Once that clicked, a single confusing problem fell apart into two obvious ones.

Here's the loop, why the obvious fix makes it worse, and the one command that actually ends it.

## The reflex fix is the wrong one

When a share starts rejecting a password, the first move is to reset the password on the NAS. On a machine that's looping like this, that's the worst thing you can do.

Every device that has ever connected has a saved copy of that credential. A reset invalidates all of them at once. Now the NAS holds a new secret, the laptop still holds the old one, and the mismatch you're staring at is one you just created. The reset doesn't fix the loop — it deepens it, and it does it on every device at the same time.

The password change is a red herring. Mine had actually been changed the day before this started, which is exactly what broke the copy the laptop was holding.

## Prove the server isn't the problem

Before touching anything on the client, exonerate the server. Mine runs Samba on Linux, so the checks look like this:

```
sudo pdbedit -Lv <user>     # Account Flags [U] = normal, [D] = disabled; Bad password count; Password last set
sudo passwd -S <user>       # Unix account not locked or expired
sudo testparm -s            # shares and their valid users
smbclient //<nas>/<share> -U '<user>%definitelywrong' -c ls   # a clean NT_STATUS_LOGON_FAILURE proves auth works
```

The number that matters is **Bad password count**. If it stays at zero while the client keeps failing, Windows isn't even sending the password you typed — it's replaying something out of its own vault. That one field tells you which side of the wire the bug is on.

One trap: failed auth is *invisible* by default. At Samba's log level 1, wrong passwords aren't logged, and a failed login never opens a PAM session — so both `auth.log` and `journalctl -u smbd` stay silent on failures. A quiet log is not evidence your password was accepted. Only a *successful* auth writes `pam_unix(samba:session): session opened for user <user>`, and that line shows up *after* the reset, not after the failures.

## What Windows actually did

The Explorer **"Remember my credentials"** checkbox is the culprit. It stores the entry with **Persistence = Session**, and Windows throws session credentials away at reboot. So you get prompted again — and meanwhile a stale saved entry for the share is still in the vault, offered up first, so your correctly typed password gets compared against the wrong login. Hence "rejects the one I just typed."

There's a second failure that looks identical: if the server runs `map to guest = Bad User`, an unrecognized username silently becomes *guest*, the share's `valid users` list turns that into access-denied, and the client reports it as invalid credentials. Enter the username explicitly as `HOSTNAME\user` and that whole class of confusion disappears.

## The fix that survives a reboot: cmdkey

The durable fix is a **persistent** stored credential, written from the command line rather than Explorer's checkbox:

```
cmdkey /list                      # note the exact target — IP or hostname, they're different entries
cmdkey /delete:<target>           # clear the stale one
net use * /delete                 # drop stale mapped sessions ("connection could not be found" is harmless)

cmdkey /add:<nas-ip> /user:HOMENAS\alex   # note: no /pass — it prompts, so the secret stays out of your command history
net use \\<nas-ip>\<share>
```

Omit `/pass` on purpose. Letting it prompt keeps the password out of shell history and out of the process list, and it still writes the credential persistently.

Then confirm it. In **Credential Manager → Windows Credentials**, the new entry must read **Persistence: Enterprise**. If it says *Session*, you've reproduced the original bug and it will vanish at the next reboot.

## The other half: the drive letter that doesn't come back

A bare `net use \\<nas>\<share>` is a *deviceless* connection. It works for that session and Windows does not restore it at boot, so even with the credential fixed you can reboot to an empty "This PC."

Map it with a drive letter and make it stick — from a **normal Command Prompt, not "Run as administrator"**:

```
net use Z: \\<nas-ip>\<share> /persistent:yes
```

That elevated-prompt detail matters. Mappings and credentials made in an admin prompt live in a different session than your normal login, so they're invisible when you're back as your regular user. If an earlier `cmdkey /add` was run as admin, a normal `cmdkey /list` will show nothing — re-add it from the normal prompt.

One expectation to set: the NAS may never appear under Explorer's **Network** node, because nothing advertises WS-Discovery for it. Use `\\<nas-ip>` in the address bar and let the `Z:` mapping be the thing that persists. And if you type the password, type it — a pasted trailing space is enough to fail a credential that's otherwise perfect.

## How I knew it actually stuck

Reboot. Open the share. If it comes back with no prompt, you're done — and the check is the reboot, not the moment it connected, because the whole failure was about what survives a restart.

What I'd still improve: none of this is discoverable. Windows gives you "password incorrect" for a stale cached credential, a guest fallback, and a genuinely wrong password alike, with no way to tell them apart from the dialog. The tell is server-side and invisible unless you go looking for it. That's an afternoon lost to a checkbox most people never uncheck.

If a reboot fixes the prompt but the drive letter still disappears, that's the second problem above — not the credential. Two bugs wearing one error message.
