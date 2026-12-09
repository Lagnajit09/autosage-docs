---
sidebar_position: 9
title: Tokens & Efficient Use
description: What a token is, where Autobot's tokens go on every message, how to read the numbers on the Agent Dashboard, and practical habits that get better answers for fewer tokens.
---

# Tokens & using Autobot efficiently

Everything a language model reads or writes is measured in **tokens** — pieces of words, roughly **4 characters or ¾ of a word** of English. Code, ids and JSON use more tokens per character than prose.

Tokens matter for three reasons:

- **Cost.** Providers bill per token. On a [personal model](/docs/autobot/personal-models) that's your bill.
- **Speed.** More tokens to read means a slower first word.
- **Limits.** Every model has a [context window](/docs/autobot/personal-models#context-window-and-max-output) — a maximum it can read at once.

On the free models you're limited by **messages per day**, not tokens — but the habits below still make answers faster and more accurate.

## Where the tokens go

Each time Autobot calls the model it sends:

| Part | Roughly | Notes |
| --- | --- | --- |
| **Instructions** | a few hundred to several thousand tokens | How AutoSage works, safety rules, your [customizations](/docs/autobot/customizing) — only the parts this message needs ([below](#only-what-the-message-needs)). |
| **Tool list** | up to a few thousand tokens | Descriptions of what Autobot can do in the current [mode](/docs/autobot/chat-interface#modes). |
| **Conversation** | grows with the chat | The [summary](/docs/autobot/long-chats-and-summaries), if any, plus your recent messages and replies. |
| **Your message** | usually small | Plus a short note for each [@ mention](#mentions). |

### Only what the message needs {#only-what-the-message-needs}

Autobot doesn't send its whole instruction set every time. It reads your message (and what the last few messages were about) and includes only the guidance that job needs:

- **Small talk** — *"thanks"*, *"hi"* — gets a tiny prompt with no tool list at all.
- **Other messages** get the guidance their topic calls for; AutoSage widens this trimming step by step as it's proven not to affect answers.
- **Picking an action with `/`** is the most precise signal: Autobot sends that action's guidance and only the tools it can use for it (every read tool stays available).

If Autobot turns out to need something it left out — say, it decides mid-answer to edit a workflow — it switches to the full instructions for the rest of that message, and any change it was about to make waits until it has re-read the full guide. So trimming saves tokens without changing what Autobot is allowed to do or how carefully it does it.

These are **prompt** (input) tokens. What the model writes back — its reply and tool calls — are **completion** (output) tokens, usually priced higher per token.

### One message can be several model calls

When Autobot uses a tool, it calls the model again with the tool's result added — and the **whole prompt is sent again** each time:

```
You: "Why did last night's backup fail?"
  call 1  prompt: instructions + tools + chat + message          → get_execution_histories
  call 2  prompt: … everything above + the run list             → get_workflow_run
  call 3  prompt: … everything above + the run details          → read_run_logs
  call 4  prompt: … everything above + the log tail             → the answer
```

So a message's prompt tokens are the **sum of every call**. A four-round answer typically costs 4–5 times what a one-round answer does. Big tool results (a long log, a large workflow) are paid for again on every later round of the same message. Up to 10 rounds are allowed per message — see [When one message needs many steps](/docs/autobot/long-chats-and-summaries#when-one-message-needs-many-steps).

## Reading the numbers

On the [Agent Dashboard](/docs/autobot/dashboard):

- **Messages** — messages you sent; the hint shows how many **model calls** answered them (one per tool round). Your free daily allowance counts messages, however many rounds each took.
- **Tokens** — prompt + completion of every model call, **including summaries**.
- **Per message** — the average message's tokens; a good way to spot expensive habits.
- **Personal · free** — tokens on your personal models vs the free models.
- **Summaries** — tokens spent condensing long chats.
- **Today's messages** — each message with its time taken, tokens, model calls and the tools it used, so you can see exactly which ones were expensive.
- **Tools** — per tool: calls, failures, average time, the tokens its results added, and the tokens of the model calls that chose it.

Your provider's own dashboard is the authority for what a personal model actually cost; Autobot's counts come from the provider's replies and are very close.

## Habits that save tokens (and get better answers)

### Pick an action with `/`

Type `/` (or click the **/** button) to choose what you want: *Create workflow*, *Update script*, *Run workflow*, *Investigate a failed run*, *Find servers & credentials* and more. Autobot then knows the job up front: it sends only that job's instructions and tools ([see above](#only-what-the-message-needs)) and goes straight to work instead of exploring first.

### Point at things with `@` {#mentions}

Type `@` to pick a specific workflow, script, server or credential. Autobot gets its exact id, so it doesn't have to list your library to find *"the backup one"* — often saving a whole round, and avoiding the wrong match.

### Use the lowest mode that does the job

**Research** for questions, **Generation** to create or edit, **Execution** only to run. Lower modes describe fewer tools, so every call is a little smaller — and nothing can touch your servers by accident.

### One task per chat; new topic, new chat

A chat about a backup workflow doesn't need to be re-read while you write a log-rotation script. When you switch topics, start a new chat — or click **Summarize** to condense the finished part first. See [Long chats & summaries](/docs/autobot/long-chats-and-summaries).

### Be specific in the first message

*"Add a step to **Nightly backup** that emails **ops@example.com** when the upload fails"* is one or two rounds. *"Can you improve my backup?"* is several rounds of reading before Autobot can even ask what you meant.

### Don't paste what Autobot can fetch

Autobot can read your scripts, workflows, run status and run logs itself — and it only reads the parts it needs (for example the tail of a log). Pasting a 2,000-line log puts all of it in the conversation, where it's re-sent with every later message until it's summarized.

### Let runs report back

After starting a run, the run card updates live on its own. Asking *"is it done yet?"* repeatedly costs a message and a model call each time; open the card or ask once when it's finished.

### Choose the model for the job

On personal models: a fast, inexpensive model for everyday questions and drafting, a stronger one for tricky fixes — switch per chat in the model picker. For the [Summarizer](/docs/autobot/personal-models#summarizer-model), a small fast model is ideal. Reasoning ("thinking") models bill their thinking as output tokens.

## Quick reference

| Situation | Do this |
| --- | --- |
| Asking about a specific item | `@` mention it |
| Starting a clear task | Pick it from the `/` menu |
| Finished one task, starting another | New chat, or **Summarize** |
| Need a log or run result | Ask Autobot to read it — don't paste it |
| Hit the free daily limit | Wait for 00:00 UTC, or add a [personal model](/docs/autobot/personal-models) |
| Replies cut off mid-sentence | Raise or clear **Max Output** on your [personal model](/docs/autobot/personal-models#context-window-and-max-output) |
| "Context length" errors from your provider | Check the model's **Context Window** value isn't set higher than the real limit |

## What's next

- [Long chats & summaries](/docs/autobot/long-chats-and-summaries)
- [Personal models](/docs/autobot/personal-models)
- [The Agent Dashboard](/docs/autobot/dashboard)
