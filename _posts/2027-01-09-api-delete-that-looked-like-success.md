---
layout: post
title: "The API Call That Looked Like Success and Deleted Nothing"
subtitle: "The response body read like a receipt. It was the error page."
date: 2027-01-09 00:01:00 -05:00
tags: [api, pihole, debugging, scripting, homelab]
devto: true
bsky: |
  My delete returned {"took":0.3} — exactly what success looks like. Nothing was deleted.

  The path segment was the list's numeric id; the API wants its address, and the wrong one 404s with an equally harmless body. The status code was the receipt — never the body.

  Link in bio.
---

I was tidying the block lists on my Pi-hole resolvers — two instances, a primary and a replica. Reviewing them, two feeds turned out to be *fully included* in a third I already ran, so they were contributing nothing. Removing them was a scripted API call. I made it, watched a `{"took": 0.30}` come back, and crossed the task off.

Then I re-read the list set. Both feeds were still there. On both instances.

That's the whole bug: the call looked like pure success and changed nothing, and my script had no way to tell.

## What I sent, and what came back

```
DELETE /api/lists/3?type=block
-> {"took": 0.30165886878967285}
```

That body is the API reporting how long the operation took — three-tenths of a second. It is the *same response shape a successful delete produces*. My script did `response.json()`, saw a dict, and treated it as done. Nothing in that output separated "deleted the list" from "did absolutely nothing."

I moved on, because there was no signal to make me stop.

## The path segment was the wrong kind of identifier

So I pulled up the vendor's OpenAPI spec and looked at the delete operation.

```
delete:
  summary: Delete list
  description: |
    `{list}` and `{listtype}` are required.
    *Note:* There will be no content on success.
  responses:
    '204': Item deleted
    '404': Item not found
```

Read the note: **"There will be no content on success."** A successful delete returns `204` with an *empty body*. I never got that. I got a body — and on a delete, getting a body back is itself the tell. It's the not-found branch, and in this API the not-found body happens to be the same harmless `{"took": …}` shape.

The `{list}` parameter is the list's **address** — the URL of the block list — not its numeric id. The numeric id is right there in the object, so it reads like the obvious key to put in the path. It isn't the key the endpoint accepts. Pass it and you get a 404 with a payload that looks like a slow, successful nothing.

## The fix is two lines and one habit

The call:

```
DELETE /api/lists/<url-encoded address>?type=block   ->   204
```

And the check around it — capture the status code, accept only the documented success, and treat anything else as a failure:

```python
r = requests.delete(url, headers=headers)
if r.status_code != 204:
    raise RuntimeError(f"delete failed: {r.status_code} {r.text!r}")
```

That last line is the entire fix. The version that lied to me printed `r.json()`. The version that tells the truth reads `r.status_code` and refuses to move unless it's the code the spec promised.

## The body is not a receipt. The status code is.

This is the part that generalizes past one router's block-list API.

Plenty of APIs answer not-found — or a validation error, or a no-op — with a payload that a happy-path script will happily accept. If your code keys off *"did it return JSON I recognize"*, it will report success on calls that did nothing, and it will do it confidently, because the response never looked like a failure.

The HTTP status code is the contract. The body is a message *about* the contract. A dict coming back tells you the server understood you; it does not tell you the server did anything.

## The actual safety net is the re-read

Even the status check only catches the failure class you already know about. What caught this one was reading the state back and comparing it to what I expected.

A delete is not verified by its response. It's verified by the object being gone.

That's a bigger net than any status-code check, because it catches the two failure modes at once: the call that silently 404'd, *and* the call that succeeded and did the wrong thing. If you can only adopt one habit, adopt this one — but do the cheap status check first, so the script stops lying before you get around to looking.

## The number moved the wrong way

One more thing from the same cleanup, because it's the same lesson wearing a different hat.

After the removals, the blocked-domain count went **up**: 1,673,460 → 1,850,977. Removing two feeds should make the total smaller. It grew because one of the remaining feeds had been parsed from a stale, short copy of itself — 876,394 entries against a published build of about 1,049,427. The rebuild pulled the current one.

Had I trusted "the delete went through, coverage is fine," I'd have missed that the count was wrong in the first place. Reading the state back is how you catch a broken call and a stale number in a single look.

## Where this bites elsewhere

- Scripts that `print(response.json())` and call it success.
- Wrappers that catch *exceptions* but never check for non-2xx statuses — a 404 isn't an exception in most HTTP clients, so it sails straight through.
- Any idempotent-looking endpoint, where "already absent" and "not found" come back with the same shape as "done."

## What I'd still fix

The re-read is manual right now — I went back and looked. The honest improvement is to make the script assert the outcome itself: after a delete, re-fetch the collection and fail loudly if the item is still present. That turns the net I used by hand into the default path, which is where it belongs.

Two lines to stop the call lying. One re-read to catch everything else. That ordering matters — the check is cheap and the re-read is the truth.
