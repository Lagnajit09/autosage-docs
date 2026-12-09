---
sidebar_position: 7
title: Personal Models (BYO)
description: Connect your own LLM provider key — which providers and model ids work, what the Context Window and Max Output fields do, choosing a Summarizer model, and how to pick a model that works well with Autobot.
---

# Personal models (bring your own key)

By default Autobot runs on AutoSage's **free models**, which come with a daily allowance. A **personal model** is your own provider account — your API key plus the model you want — and Autobot uses it instead.

| | Free models | Personal model |
| --- | --- | --- |
| Daily limit | 30 messages / day (shared with [Sage](/sagecode/guides/sage)) | None from AutoSage — your provider bills you |
| Choice of model | AutoSage picks | Any supported provider and model |
| [Execution mode](/docs/autobot/execution-copilot) (running scripts and workflows) | Not available | Available |
| Who pays for tokens | AutoSage | You, through your provider |

## Add a personal model

1. Open **Customize** (the settings icon in the Autobot header) → **LLM Keys** → **Add new**.
2. Give it a **name** you'll recognise, like *"Groq — Llama 3.3"*.
3. Pick the **provider** and type the **model id** (see the table below).
4. Paste your **API key**.
5. Optionally fill in **Context Window** and **Max Output** — see [below](#context-window-and-max-output). Leaving them blank is fine for most models.
6. Turn on **Set as Default** if every new chat should use it, then **Add**.

To use it in a chat, pick it in the **model picker** above the message box. The default is used when a chat hasn't picked one.

### Providers and model ids

| Provider | Model id example | Extra field |
| --- | --- | --- |
| Gemini | `gemini/gemini-2.0-flash` | — |
| Groq | `groq/llama-3.3-70b-versatile` | — |
| OpenRouter | `openrouter/meta-llama/llama-4-scout-17b-16e-instruct:free` | Base URL (optional) |
| Anthropic | `anthropic/claude-sonnet-4-5` | — |
| OpenAI | `gpt-4o-mini` | — |
| Azure OpenAI | your deployment name | API version |
| NVIDIA NIM | `nvidia/nemotron-3-super-120b-a12b` (keep the `org/` part) | — |
| Custom | any id your OpenAI-compatible server accepts | Base URL |

The provider prefix (`groq/…`) is optional — Autobot adds it when it's missing.

## Context Window and Max Output {#context-window-and-max-output}

Both fields are **optional**. They tell Autobot how big your model is, so it can keep long chats inside the model's limits.

**Context Window** — how many tokens the model accepts in one request (instructions + conversation + your message).

- As you type the model id, the form shows the window Autobot **detected** for it and where the number came from (for example *"from LiteLLM's model list"*). Leave the field blank to use that.
- If the form says Autobot **doesn't recognise** the model, it falls back to 32,000 tokens. Look up the real value on your provider's model page and enter it.
- Too **high** a value can make long chats fail with a "context length" error from your provider. Too **low** a value only means older messages get [summarized](/docs/autobot/long-chats-and-summaries) earlier than they need to be.
- Accepted range: 4,096 – 10,000,000.

**Max Output** — the longest reply the model may write, sent to your provider as the reply limit.

- Leave it blank to use your provider's default.
- Autobot keeps this many tokens of the window free for the reply, so a long chat never leaves the model without room to answer.
- Setting it **low** caps cost per reply, but a reply that needs more space gets cut off. If answers stop mid-sentence, raise it or clear it.
- It must be at least 256 and can't be larger than the Context Window.

Clearing a field and saving goes back to automatic.

## The Summarizer model {#summarizer-model}

In long chats, Autobot condenses older messages into a summary (see [Long chats & summaries](/docs/autobot/long-chats-and-summaries)). **Customize → Personalization → Summarizer Model** chooses which model writes it:

- **Automatic** (default) — a small free model on chats that use the free models, and the chat's own model on chats that use a personal model.
- **One of your personal models** — used for every summary, in every chat.

A fast, inexpensive model is the best choice here: a summary is a short writing job. **Reasoning ("thinking") models** work, but they can spend several thousand tokens thinking before they write a few hundred, which makes summaries slow and more expensive.

## Choosing a model that works well with Autobot

- **It must support tool calling.** Autobot reads, creates and runs things through tools. A model without tool support can chat, but it can't act on your library.
- **Prefer a context window of 32k tokens or more.** Autobot's instructions and tool list alone take several thousand tokens; bigger windows hold more of the conversation before summarizing.
- **Fast models feel better.** One message can take several model calls (one per tool round), so a model's speed is multiplied.
- **Watch reasoning models' output.** They're often strong at fixing failures, but their thinking counts as output tokens on your bill.

## Security

Your API key is **encrypted at rest** (the same encryption AutoSage uses for [Vault](/docs/key-vault) credentials), decrypted only in memory for each request, never logged, and never sent back to the browser. Editing a config without retyping the key keeps the stored one.

:::tip From the terminal
[SageCode](/sagecode/guides/models) manages the same personal models: `sagex create model` adds one (the key at a hidden prompt) and `sagex use model <name>` makes it the default for both Autobot and [Sage](/sagecode/guides/sage).
:::

## Managing several models

- Keep one per provider or job — for example a fast one for everyday chat and a stronger one for fixing failed runs — and switch per chat with the model picker.
- **Deleting** the model that's your default falls back to the free models. If it was your Summarizer model, summaries go back to **Automatic**.

## What's next

- [Long chats & summaries](/docs/autobot/long-chats-and-summaries) — what the window is used for.
- [Tokens & using Autobot efficiently](/docs/autobot/tokens-and-efficiency) — where tokens go and how to spend fewer.
- [Execution copilot](/docs/autobot/execution-copilot) — what a personal model unlocks.
