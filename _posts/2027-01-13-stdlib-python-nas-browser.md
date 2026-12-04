---
layout: post
title: "No SSH Library, No Dependencies: Browsing a NAS with Stdlib Python"
subtitle: "Downloads worked on the first try. Folder listings came back empty. The bug was one line up from the code I was staring at."
date: 2027-01-13 00:01:00 -05:00
tags: [python, self-hosting, nas, ssh, debugging, stdlib]
devto: true
bsky: |
  I wanted a web page to browse my NAS. House rule: single file, Python stdlib only.

  Python ships no SSH client, so it drives the OpenSSH binary. Downloads worked first try; folder listings came back empty — the format string was passed as an argument, so %% never collapsed.

  Link in bio.
---

I wanted a simple web page to browse my NAS from any browser on the LAN: log in, walk the folders, click a file to download it. Nothing fancy. The catch is a house rule I've been keeping for small tools like this — **one file, Python standard library only, zero dependencies.**

Here's why that rule earns its keep. These tools run on a small LXC container. Every `pip install` is one more thing that can break on an upgrade, one more version to pin, one more supply-chain surface to think about. For a tool this small, "there is no install step" beats "the library is nicer." The whole thing ships as a single `.py` file you drop on the box and point systemd at.

That rule is also what made the interesting bug possible.

## The obvious library is a dependency

The normal way to speak SSH from Python is Paramiko. It's a dependency.

Python, famously, ships no SSH client in its standard library at all. There's no `import ssh`. So the tool does the unglamorous thing instead: it drives the **OpenSSH binary** that's already on the box, through `subprocess`. One command in, one blob of bytes out.

That turned out to be the whole design. The app needs exactly two read-only operations against the NAS — list a directory, and stream a file — and both are single shell commands:

- listing runs `find` remotely
- download runs `cat` remotely

Nothing on the NAS changes. The key is already trusted on the box, so there's no new credential, no agent to install, no service to enable on the storage server. Connection multiplexing (`ControlMaster`) keeps a socket open so repeat requests don't pay a full handshake each time.

## Downloads worked. Listings didn't.

The first end-to-end run was genuinely confusing.

Downloading a file worked immediately, including a 2.3 GB video that pulled end-to-end with a checksum identical to the source. The part that touches the most data — a long streamed transfer — worked on the first try.

Listing a folder returned **nothing**. Every directory came back empty.

The listing runs `find` remotely with a formatted print, and Python parses the tab-separated lines that come back. Roughly:

```bash
find /mnt/media -maxdepth 1 -mindepth 1 -printf '%y\t%s\t%T@\t%f\n'
```

And in Python, I assembled that command with `%`-formatting:

```python
fmt = "'%%y\\t%%s\\t%%T@\\t%%f\\n'"
cmd = "find %s -maxdepth 1 -mindepth 1 -printf %s" % (shlex.quote(remote_dir), fmt)
```

Look at that for a second, because I didn't.

## The bug: a format string passed as an argument

`%`-formatting only collapses `%%` when the escapes are in the **format string** — the value on the *left* of the `%`. In the line above, the string containing `%%` is on the *right*, as an argument. Arguments are substituted verbatim. So `%%` stayed `%%`... no, worse — it stayed as-is and never became `%`.

Which means `find` never received `%y\t%s...`. It received the literal text `%y\t%s\t%T@\t%f\n` and obediently printed that string back, once, as a single glossed line. The parser split it on tabs, found columns that weren't real columns, and returned an empty list. Every listing, empty. No error, no exception, just a page with nothing on it.

**Why did downloads work?** Because in the download path the escapes sat in the format-string position and collapsed correctly. Two code paths doing "the same thing" with `%` — one had the format string on the left, one had it on the right. The listing logic was never wrong. The command *assembly* one layer up was.

## The tell was raw bytes

What finally pinned it wasn't a cleverer assertion. It was printing what actually came back and looking at it.

A correct line from the remote side looks like this:

```
b'd\t4\t1792727114.2001414260\tdownloads\n'
```

That's a directory marker, a size, a timestamp, a name. Real data.

What the app was getting back looked like this:

```
'%y\t%s\t%T@\t%f\n'
```

That's not data. That's the format string, echoed. One glance at those two lines tells you the fault is above the parser, in the string that was sent.

The fix is a single character of intent:

```python
# fmt is interpolated as an *argument* (not a format string), so the
# percent signs must be single; \t is passed through for find to expand.
fmt = "'%y\\t%s\\t%T@\\t%f\\n'"
```

Single `%`, because this string is data being handed to another format operation, not itself a format string. If you ever genuinely need a literal `%` to survive one, escape it explicitly at the boundary — `text.replace('%', '%%')` — so the next reader can see the intent.

## Why the tests didn't catch it

The self-test suite passed **6/6** the entire time this was broken.

It covered path-traversal blocking, session tokens (tamper and expiry), password verification, and the login limiter. It also covered "listing parse" — it took a fake listing string and confirmed the parser turned it into the right structure. The parser was fine. It always was.

The test never exercised the thing that was broken: the actual command string handed to `find`. The parser sat *downstream* of the bug, and I tested the parser. Every assertion was green and the page was half-broken.

I'd love to tell you a better test would have caught it. The honest answer is the check that caught it wasn't an assertion at all — it was printing the raw bytes and reading them. The lesson isn't "write more tests." It's "when a layer returns empty, print the exact bytes that crossed the boundary, before you reason about the layer above it."

## Verifying the fix against real data

A green test suite doesn't mean much when it already lied once, so the fix got checked against the live NAS, not a mock:

- A directory tree expected to have N children listed **exactly N rows**, matching a direct `find` count.
- A genuinely empty share rendered as empty — not as an error, not as a phantom row.
- Path-traversal URLs on both browse and download returned **400**.
- Unauthenticated requests redirected to the login page (303).
- A 2.3 GB file downloaded end-to-end with a **checksum identical to the source**.

The self-test still fails (5/6) if I mutate the traversal rule on purpose — so the suite isn't a no-op, it just wasn't pointing at the bug.

## What I'd still change

Two things I keep relearning:

**Format strings are a boundary, and boundaries deserve names.** Passing a format-like string as an *argument* to another format operation is the kind of bug that looks like data corruption and reads like a logic error. Keep the escaped string in the format position, or escape it explicitly where you assemble it so the intent is visible.

**Driving the OpenSSH binary is a good trade, not a hack.** It gets you host-key checking, the ssh-agent, `~/.ssh/config`, and multiplexing for free, on any box that already has `ssh` — which is every box I own. The standard library gap isn't a wall you have to paper over with a dependency. Sometimes it's a hint that the thing you actually want is already installed.
