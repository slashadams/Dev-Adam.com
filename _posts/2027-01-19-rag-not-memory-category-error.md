---
layout: post
title: "\"Use RAG, not memory\" is a category error"
subtitle: "RAG is one way to build memory. It isn't the thing memory was supposed to be."
date: 2027-01-19 00:01:00 -05:00
tags: [ai-agents, rag, memory, llm, side-projects]
devto: true
bsky: |
  A beginner asked how to give their agent memory. The top reply: "memory doesn't work, just use RAG."

  RAG is one way to build memory, not a replacement for it. The instinct underneath is half right — and the half that's wrong is the part worth understanding.

  Link in bio.
---

I was reading a thread in the Hermes community this week — someone new to agents asked the obvious first question: *how do I give my agent memory?*

The top reply was four words: **"memory doesn't work, just use RAG."**

I understood the impulse. And the reply is wrong in a way worth pulling apart, because it's the same mistake I keep seeing in agent-building threads, and picking the wrong mental model at that fork costs real time.

## RAG is memory

The first thing to get straight: retrieval-augmented generation is not an alternative to memory. It's one way to *implement* it.

"Don't use memory, use RAG" is like "don't drive, use a car." Retrieval isn't the opposite of remembering; it's the mechanism by which you remember something you didn't hold in your head. Everyone who says "just use RAG" is, whether they know it or not, describing a memory system. They've just replaced the word.

So the real question isn't memory *or* retrieval. It's what belongs in the model's head at all times, what should be fetched on demand, and what should be searchable but rarely touched. That's a design question, and it has more than one right answer.

## The half-truth that makes the comment sound smart

The reply isn't pure noise. There's a real complaint under it, and if you've built an agent that got slower and dumber over a few weeks, you've felt it.

The thing that genuinely doesn't work is a **fixed block of facts injected into every single prompt.**

- It fills up. There's a budget, and once you hit it you start deleting one thing to make room for another — so the store becomes a snapshot of what mattered this week, not what matters.
- It goes stale. A fact you wrote down in March is a lie by June unless something actively retires it.
- It taxes everything. Every token in that block is a token the model attends to on every request, whether it's relevant or not. A bloated memory block makes every answer slightly worse.

That's the real failure mode. And it's a good reason to be suspicious of "memory" if the only memory you've ever seen is an unbounded notes file dumped into the system prompt.

It is not a reason to throw out the idea.

## What memory actually is

Once you stop treating "memory" as one thing, the layered answer falls out:

- **Curated facts that live in the prompt** — small, edited, always present. This is what should be in the model's head whether it needs it or not: who the user is, what the project is, the handful of rules that change how it behaves.
- **On-demand retrieval over those facts** — the fact store can be far bigger than the prompt block, because you only pull the relevant slice when a query calls for it.
- **Search over history** — every past conversation, indexed and queryable. Not "in memory," but reachable in milliseconds when it matters.
- **Procedures** — the steps for a recurring task, loaded only when that task comes up.

None of those is RAG, and all of them are what people mean when they say memory. The trick is that each one has a different cost curve, so you reach for the cheapest one that satisfies the need.

## Where RAG earns its keep — and where it doesn't

The comment's biggest practical problem is that naive RAG is often a *downgrade*, not an upgrade.

Point a vector index at your raw chat logs and the retrieved chunks are noisy. You ask about a decision and get back three paragraphs that *mention* the decision plus two that don't. A curated fact store — one plain sentence per fact, edited by something that knows what matters — usually recalls better than a soup of embedded chunks, because the signal was already extracted.

RAG is expensive, too. Embeddings are either a recurring API bill or a local model to run and re-index, and a vector store drifts away from whatever your source of truth is. That cost only earns its keep for a specific kind of query: **fuzzy, semantic recall.** "That thing I half-remember about the gate operator." Embeddings are good at that.

They are not good at the exact lookups that dominate real agent work — a part number, a hostname, "what did we decide about the blog pipeline." For those, plain full-text search is instant, exact, and free. Matching the retrieval method to the query is most of the skill.

## What this looks like in practice

This is a general concept, but here's the one concrete example I can speak to honestly: my own setup, because I run this split and it's the reason the comment annoyed me.

- A deliberately tiny curated memory block. On the order of 2,000 characters, and when it's full it *stays* full — the agent has to consolidate to make room rather than silently growing. That cap is the feature, not the bug.
- A local SQLite fact store with full-text search and trust scoring on top, so facts can be recalled on demand instead of all being resident.
- Full-text search across every past session, so "what did we work out three weeks ago" is a query instead of a re-derivation.
- Skills — procedures that load only when the task matches.

No vector index anywhere in that list. Not because embeddings are bad, but because nothing in this workload has asked for them yet. When fuzzy recall becomes the actual pain, that's the day to add the index — and by then I'll know exactly what job it needs to do.

That's the honest version of the answer to that beginner's question. Not "memory doesn't work, just use RAG" — but "memory is a stack, and RAG is one layer you add when you can name that layer's job."

The commenter was right that a fixed block doesn't scale. They just answered a bigger question than the one they were asked.

If you want the mechanism rather than my summary, the docs are at [hermes-agent.nousresearch.com/docs](https://hermes-agent.nousresearch.com/docs).
