---
sidebar_position: 10
title: The Agent Dashboard
description: Track your Autobot and SageCode usage — messages, tokens and summaries for today, 7 days, 30 days or all time, every message you sent today with its cost and tools, per-tool statistics, and your remaining free messages.
---

# The Agent Dashboard

The **Agent Dashboard** shows how you're using AutoSage's assistants — what you asked, what it cost, which tools and models did the work, and how much of your daily free allowance is left. Open it from **Agent Dashboard** in the left navigation, the chart icon in the Autobot chat header, or **View Agent Dashboard** on the main [Dashboard](/docs/dashboard). Its address is [autosagex.web.app/agent/dashboard](https://autosagex.web.app/agent/dashboard).

It has two tabs:

- **Autobot (web)** — Autobot in the web app. The sections below describe it.
- **SageCode (terminal)** — [Sage](/sagecode/guides/sage), the assistant in the SageCode terminal app. See [the SageCode tab](#the-sagecode-tab).

## Time range

A picker at the top switches every number on the tab between **Today** (since 00:00 UTC), **7 days**, **30 days** and **All time**.

## The five tiles

| Tile | What it shows |
| --- | --- |
| **Messages** | Messages you sent. The hint shows how many **model calls** answered them — one per tool round, so a message that took four rounds counts four calls. |
| **Tokens** | Prompt + completion tokens of every model call, including summaries. |
| **Per message** | Average tokens per message (and per model call). |
| **Personal · free** | Tokens on your [personal models](/docs/autobot/personal-models) vs on the free models. If most of it is free and you hit the daily limit, that's your cue to add a personal model. |
| **Summaries** | Tokens spent condensing [long chats](/docs/autobot/long-chats-and-summaries), how many summaries, and their share of all tokens. |

For what drives these numbers and how to bring them down, see [Tokens & efficient use](/docs/autobot/tokens-and-efficiency).

## Today's messages

On **Today**, a table lists every message you sent today, newest first:

| Column | Meaning |
| --- | --- |
| **Time** | When you sent it. |
| **Message** | The start of what you wrote, the `/` action if you picked one, the chat's title, and **No reply** if it ended without an answer. |
| **Mode** | Research, Generation or Execution. Messages sent before modes were recorded show "—". |
| **Took** | From sending to Autobot's last step. |
| **Tokens** | Total for the message; hover for prompt vs completion. |
| **Calls** | Model calls it took. |
| **Tools** | Each tool used, how many times, with failures marked. |
| **Model** | The model that answered, and whether it was a personal or free one. |

Click a row to open that chat. The table shows up to the latest 100 messages.

## Tools

For the selected time range, one row per tool Autobot used:

- **Calls** and **Failed** — how often it ran and how often it returned an error.
- **Avg time** — from the model asking for it to its result.
- **Result tokens** — what its results added to the prompt. A `~` means some results are from before exact counting and are estimated.
- **Call tokens** — tokens of the model calls that chose this tool, shared between the tools each call asked for.

A tool with large result tokens is one whose output is worth asking about more narrowly — for example *"just the last error"* rather than the whole log.

## Modes and models

- **Modes** — how many of your messages were sent in each mode.
- **Models** — model calls per model, most useful when you switch between several personal models.

## Free messages today

Next to the time range, a meter shows your free messages used today out of your daily limit. It turns amber at 80% and red at the limit, and it's hidden when the limit is off. The allowance is **shared by Autobot and SageCode**: a free request to Sage in the terminal counts the same as an Autobot message.

:::info Where the allowance resets
The free allowance resets at **00:00 UTC**. If you've used it up and don't want to wait, add a [personal model](/docs/autobot/personal-models) — messages on your own models don't count against it.
:::

:::note The execution quota is separate
The free allowance is about **LLM usage** on the free models. Actually *running* scripts and workflows from chat is metered by a **separate execution quota** that applies even on personal models (so uncapped chat never means uncapped compute). It isn't shown on this dashboard — if you hit it, the chat tells you. See [the execution quota](/docs/autobot/limits-and-privacy#execution-quota).
:::

## The SageCode tab

The **SageCode (terminal)** tab covers [Sage](/sagecode/guides/sage), the assistant in the SageCode terminal app. Its time range picker offers **Today**, **7 days** and **All time**, and it shows:

- **Requests** — one per message you sent Sage, with how many conversations and tool calls they took.
- **Tokens**, **Per request** and **Personal · free** — the same meanings as on the Autobot tab.
- **Requests per day** — a chart of the last 7 days (UTC).
- **Devices** — which machines you talked to Sage from. Manage them on the SageCode tab of your profile.
- **Models** — requests per model.

All time covers your saved conversations: Sage keeps your latest 100, and deleting a conversation removes its usage too. In the terminal app, the **Sage Today** block and `/usage` show the same numbers.

## Getting to archived chats

The dashboard is also the **only** entry point to your [archived chats](/docs/autobot/chat-interface#archived-chats). Click **Archived chats** at the top of the page to open the archived view, where you can unarchive or delete old threads. This is intentional — it keeps the archived list out of your main sidebar.

## A note on "Stats unavailable"

If a usage card or the dashboard shows **"Stats unavailable"**, the analytics endpoint is briefly unreachable. Refresh in a minute. The **chat itself still works** — only the stats are temporarily down. See [troubleshooting](/docs/autobot/limits-and-privacy#troubleshooting).

## What's next

- [Personal models](/docs/autobot/personal-models) — uncap your usage and split it off from the shared pool.
- [Tokens & efficient use](/docs/autobot/tokens-and-efficiency) — where the tokens go.
- [Limits & Privacy](/docs/autobot/limits-and-privacy) — what each quota and rate limit actually means.
