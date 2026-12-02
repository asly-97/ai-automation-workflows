# Shopify Sidekick Remembers the Chats. Give Your Store Automations Memory That Lasts

Since the Winter '26 update, Shopify Sidekick remembers between sessions: past conversations for about three months, the preferences you state explicitly, how you like information presented, and your recent admin activity from about the last 12 hours. That memory is real and useful inside the admin. It is also time-boxed, it belongs to one user rather than the store team, theme editor conversations never enter it, and it lives only inside Shopify. The Flow workflows and scheduled automations around your store never see any of it. This guide shows what actually persists, the two clocks and three boundaries that catch operators out, and the architecture that fixes the gap: memory stored outside every tool, in Vilix AI, read by your whole stack.

Episode: [Agentic Pod EP79 on YouTube](https://youtu.be/GBkNK7TYHgk)
Full post: [Does Shopify Sidekick Remember Between Sessions? What Actually Persists](https://vilix.ai/blog/does-shopify-sidekick-remember-between-sessions/)

## The problem, concretely

- You talked a seasonal decision through with Sidekick in October. In February you ask about it, and it is simply gone.
- You decided something important inside the theme editor, and Sidekick has no trace of it in a normal chat.
- Your agency staffer opens Sidekick on your store and starts from an empty memory, because memory lives with your login, not your store.
- Your Monday report agent re-derives everything from scratch, because nothing Sidekick learned in your chats reaches it.

Sidekick memory is doing its job. The problem is what sits around it.

## What actually persists

- Past conversations: Sidekick can recall earlier chats for about three months. It is a rolling window, not a permanent record.
- Explicit preferences: details you tell Sidekick about yourself, your store, or how you want work done. This is the part designed to persist, so state preferences explicitly.
- Implicit preferences: Sidekick adapts to your communication style and how you prefer to receive information.
- Recent activity: what you were just doing in the admin, for about the last 12 hours. Yesterday's editing session is not part of it.
- Chat history is stored across browser sessions, and you can resume from the conversation list instead of starting a parallel thread.

## Two clocks and three boundaries

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| The three-month clock | Past conversations fall out of recall after about three months | A seasonal decision from last quarter is outside the window when you need it again |
| The twelve-hour clock | Recent admin activity covers only about the last 12 hours | Yesterday's work session is not context today |
| Theme editor exclusion | Conversations with Sidekick inside the theme editor are not added to its memory | Decisions made there must be restated in a normal chat or they are lost |
| Per user, not per team | All memory is at a user level, tied to one login | Teammates, contractors, and agency staff each start with their own empty memory on the same store |
| Locked inside Shopify | Sidekick memory serves Sidekick only | Flow workflows, n8n or Make scenarios, and scheduled agents never see what Sidekick learned |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Fields and tags as run memory | A run saves outcomes into metafields, tags, or notes and reads them back next time | Works for a handful of values you designed in advance, and nothing else |
| A spreadsheet or CRM as run memory | Each run writes a row, the next run reads the sheet | Inspectable, and it becomes the thing nobody wants to maintain |
| A shared memory layer outside every platform | One store outside every tool: each run reads what is relevant before it acts and saves what it learned when it finishes | Fixes all the boundaries at once: no three-month window, shared across the team and the stack, reachable from every tool |

## The fix: one memory for every tool, in Vilix AI

Vilix AI is a cloud-hosted memory layer your tools and agents reach over MCP, so there is no database to run and no schema to design. The n8n scenario that syncs your orders, the scheduled agent that drafts your Monday report, and the AI assistant you plan in all read and write the same memory, instead of each one keeping a private notebook.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search with keyword matching, so concepts are found by meaning while exact strings like order IDs and SKUs are matched literally.
2. `save_turn` stores what the run learned when it finishes: what it decided, what it rejected and why, what failed, and what is still open.

What Vilix AI holds for you:

- Full conversation history, not just extracted facts, so a later run can revisit why a decision was made.
- No three-month window on your permanent record. Decisions that must outlive a season live outside any one assistant.
- One memory for the whole stack and the whole team, instead of one memory per login inside one platform.
- Correct a fact once and the newest version is what every tool sees.
- One Vilix AI account per client for agencies, so each store's context stays separate.
- Your data stays yours: export everything in a portable format anytime, or delete individual memories or wipe the account instantly.
- The free plan is free forever, and the 7-day Pro trial needs no credit card.

Sidekick does not need replacing. It needs company: its three-month, per-user memory handles your chats inside the admin, and Vilix AI handles everything your automations learn outside it.

## Prompts to copy

For Sidekick, state preferences explicitly so they persist:

```text
Remember this for future conversations: our reports use net revenue after refunds, thresholds are in USD, and I want summaries as short bullet lists, numbers first.
```

For any scheduled agent or automation that should use shared memory, put the loop in its instructions:

```text
First, search memory for what previous runs decided about this store, including anything already chased or flagged. Then do the work. Then store the key findings, decisions, and open items back to memory before you finish.
```

## FAQ

**Does Shopify Sidekick remember between sessions?**
Yes. Sidekick recalls past conversations, explicit preferences, implicit style preferences, and recent admin activity across sessions. Past conversations are remembered for about three months, and recent activity covers about the last 12 hours.

**Is Sidekick memory shared with my team?**
No. Shopify states that memory is at a user level. Each staff member's Sidekick builds its own memory from their own conversations.

**Does Sidekick remember theme editor conversations?**
No. Shopify states that conversations with Sidekick in the theme editor are not added to Sidekick's memory. Include the relevant details again when you continue the work in Sidekick chat.

**Can Sidekick memory help my scheduled automations remember their last run?**
No. Sidekick memory lives inside Sidekick. Flow workflows and external automations in tools like n8n or Make need their own state or a shared memory layer like Vilix AI to remember what previous runs did.

**How does Vilix AI give a scheduled automation memory?**
Vilix AI is a cloud hosted memory layer connected over MCP. The automation calls get_context before it acts and save_turn after it works, so each run starts from what every previous run learned, and the same memory is reachable from every tool in the stack.

## Links

- Full post: https://vilix.ai/blog/does-shopify-sidekick-remember-between-sessions/
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
- Episode: https://youtu.be/GBkNK7TYHgk
