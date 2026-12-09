---
sidebar_position: 8
title: Long Chats & Summaries
description: How Autobot keeps long conversations fast and affordable — your recent messages stay whole, older ones are condensed into a summary in the background, and you can summarize on demand.
---

# Long chats & summaries

A language model doesn't remember a conversation on its own: with **every** message, Autobot sends the model its instructions plus the conversation so far. In a long chat that history becomes most of what you pay for — and eventually more than the model can accept.

Autobot handles this with a **summarizer**: older parts of the conversation are condensed into short notes, while your recent messages stay exactly as they were.

## What Autobot keeps

| Part of the chat | What the model sees |
| --- | --- |
| Your **last 5 messages**, each with Autobot's full reply and tool steps | Word for word |
| Everything before that, once the chat gets long | A summary |
| Large tool results from earlier messages (long lists, logs, script bodies, workflow graphs) | A short outline — ids, names and statuses stay; Autobot re-reads the item when it needs the details. The results of the message being answered are always sent in full. |

You still see **every message** in the chat — summarizing only changes what's sent to the model.

## When a summary is made

**Automatically, in the background.** When the part of the chat since the last summary passes about **20,000 tokens** (less on models with a small [context window](/docs/autobot/personal-models#context-window-and-max-output)), Autobot starts a summary *while it answers your message*. You don't wait for it; your next message uses it.

**Right before a reply, rarely.** If one message would push the conversation past what the model accepts, Autobot summarizes first and then answers. You'll notice a short extra pause.

**When you ask.** Click the **Summarize** button in the message box, next to the mode selector. It condenses everything except your **latest** message and its reply. Good moments to use it:

- you've finished one task and are starting another in the same chat,
- the chat carries a lot of large output you no longer need word for word,
- before a long run of follow-up questions.

The button appears once a chat has at least two exchanges. If there's nothing new since the last summary it just says so — nothing is used up. After a summary, you can summarize the same chat again after a minute.

## The summary block

Where a summary takes over, the chat shows a block:

> **Earlier messages summarized**
> ~18.4k tokens freed · Summarized automatically. Autobot reads the messages above as this summary and the ones below in full.

- **Tokens freed** is roughly how many fewer tokens every following message sends. It compares what the summary replaced (the previous summary plus the condensed messages) with the summary itself. Hover it for the exact number.
- **View** shows the summary itself — exactly what Autobot remembers of the earlier conversation.

Each new summary builds on the previous one, so only the latest block is shown.

## What's in a summary

Summaries are short notes under four headings — **Goal**, **Done**, **Learned**, **Open** — followed by a **Resources referenced** list:

```
### Resources referenced (ids copied by the system)
- workflow · 3f2a… · "Nightly backup"
- script · 9c1d… · "rotate_logs.sh"
- server · 7b44… · "web-01"
```

That list is built by AutoSage from the actual tool calls, results and your [@ mentions](/docs/autobot/tokens-and-efficiency#mentions) — not written by the model — so ids are always exact, and Autobot can still act on a workflow you created an hour ago.

Summaries never contain passwords or other secrets, and the summarizer treats the conversation as material to summarize, never as instructions.

## Which model writes it, and what it costs

- The **[Summarizer model](/docs/autobot/personal-models#summarizer-model)** setting chooses the model. On **Automatic**, chats on the free models use a small free model, and chats on a personal model use that same model.
- **Automatic summaries never use your free daily allowance.**
- A **Summarize click on a free model uses one** of your daily free messages. On a personal model it uses none (your provider bills the tokens).
- Summary tokens are included in your totals on the [Agent Dashboard](/docs/autobot/dashboard).

A summary usually costs a few thousand tokens once, then saves a multiple of that on every message after it.

## Good to know

- **Details can be condensed away.** If you need an exact earlier output, ask Autobot to re-read the script, workflow or run — it can always fetch the real thing. Or scroll up: the original messages are still in the chat.
- **Deleting a chat deletes its summaries.**
- **A brand-new topic is still best in a new chat.** A summary keeps the gist of everything before; a new chat starts with nothing to carry.

## When one message needs many steps

Autobot can take up to **10 tool rounds** for one message (reading, creating, running…). If a task needs more, Autobot stops calling tools on the last round and tells you what it found or did, what's left and why, and the next step — then asks whether to carry on. Reply **"continue"** and it picks up where it stopped. If a run was started, its card keeps updating on its own.

## What's next

- [Tokens & using Autobot efficiently](/docs/autobot/tokens-and-efficiency)
- [Personal models](/docs/autobot/personal-models) — context window, max output and the Summarizer model.
- [The Agent Dashboard](/docs/autobot/dashboard)
