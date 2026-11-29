# Retell AI Remembers the Call. Give It Caller Memory That Survives Between Calls

Retell AI remembers previous interactions within a call. Nothing in its documented feature set carries context from one call into the next, and cross-call conversation memory is developer-implemented. This guide shows the gap, the three fixes operators usually build, and the architecture that works: caller memory stored outside the voice platform, in Vilix AI, read by every agent in the stack.

Episode: [Agentic Pod EP73 on YouTube](https://youtu.be/wtrM4igAbnM)
Full post: [Your Retell AI Agent Treats Every Repeat Caller Like a Stranger. Here Is the Fix](https://vilix.ai/blog/your-retell-ai-agent-treats-every-repeat-caller-like-a-stranger-here-is-the-fix/)

## The problem, concretely

A plumbing company runs a Retell AI agent for dispatch.

- Monday: a customer calls about a leaking water heater. The agent books a Wednesday visit and takes the gate code.
- Wednesday: the customer calls back because nobody showed. The agent asks for the name. The address. The problem.
- Everything Monday's call already knew is gone, because Monday and Wednesday are two separate calls, and Retell AI retention is scoped within a call.

On voice this hurts more than in text. A text agent that forgot can scroll up. A caller on the phone just repeats themselves, and repetition reads as not listening.

## What Retell AI gives you (the raw material)

- Live context retention within the call: the agent remembers previous interactions in the same conversation.
- A transcript and a recording for every call.
- Post-call analysis with your own structured extractions.
- Lifecycle events: call_started, call_ended, call_analyzed. Experienced operators treat the paginated list-calls API as the ledger of record and webhooks as fast-path notifications, reconciling the two.
- Injection points: dynamic variables passed when a call is created fill template slots, and custom functions let the agent reach into your systems mid-call.

Solid primitives. They assume you have somewhere to look the answer up. Retell supplies the hooks. The somewhere is yours to build.

## Three fixes operators build, and how each breaks

| Fix | How it works | How it breaks |
| --- | --- | --- |
| Own database keyed by phone number | Persist each call summary, fetch the caller's history before the next call, inject as dynamic variables | The keying and lookup path is the least reviewed code in the stack. One keying bug and a caller hears another customer's business read back on a recorded line |
| CRM sync (Salesforce, HubSpot) | Calls auto-create or update contacts keyed by phone number, analysis lands as attributes, returning callers get recognized | It helps humans reading the contact timeline. It does not put Monday's gate code into Wednesday's system prompt. A contact record is a history of what happened; agent memory is what the agent must know before it speaks. It also only covers callers who live in your CRM |
| Replay whole transcripts | Save the full transcript and inject it into the next call verbatim | Most faithful, most expensive. Token costs grow with history, the agent's attention thins across stale detail, and you end up writing a summarization layer, which means running a memory product as a side effect of running a voice agency |

All three share one structural weakness: the remembering lives inside the voice setup. Add a text chatbot, a second voice provider for failover, or an SMS follow-up agent, and each one needs its own copy of the loop.

## The fix: memory outside the platform, in Vilix AI

Give memory its own layer: one cloud store holding full conversation histories and the facts drawn from them, reachable over MCP from every tool you operate.

Vilix AI is built to be that layer:

- Cloud hosted with zero infrastructure on your side: no database to schema, no pruning jobs, no retention logic to babysit.
- Every AI tool connects to the same Vilix AI account over MCP, so the Retell recall function, the SMS follow-up agent, and the weekly client report agent all read the same caller memory.
- Full conversation history, not just extracted facts, so you can go back to what the caller actually said.
- Retrieval is both semantic and keyword based: past complaints are found by meaning, and exact values like gate codes and invoice numbers are pulled by literal match.
- Free plan that stays free, with a 7-day Pro trial and no credit card.
- Your data stays yours: export everything in a portable format, delete individual memories, or wipe the whole account.

## The two-event wiring

The code barely changes. What changes is where the data lives.

1. Call ends: the call_ended or call_analyzed webhook saves the call into Vilix AI with save_turn, labeled with a source such as the Retell agent name and the caller's phone number.
2. Call starts: before the agent speaks, the recall step calls get_context in Vilix AI for that caller, then injects the returned context (open bookings, known issues, exact values like gate codes) as Retell dynamic variables.
3. Mid-call: a custom function can call get_context again for a live lookup when the caller raises something new.
4. After the call: save what was promised and what changed with save_turn, so the next call, the SMS agent, and the report agent all see it. Correct something once and the newest version wins.

Wednesday's call then opens with "we had you booked for this morning, let me check what happened" instead of "can I have your name please."

## Prompts you can copy

Recall prompt (run before injecting dynamic variables):

```
Given this caller's phone number, pull their context from Vilix AI.
Return: open bookings with dates, the last three issues and how each ended,
any promises made and whether they were kept, and exact values the agent
may need (gate codes, invoice numbers, addresses) word for word.
If there is no history, say so plainly. Do not invent history.
```

Save prompt (run from the call-end webhook):

```
Save this call to Vilix AI with save_turn. Include: caller phone number,
the issue in the caller's own words, what was booked or promised and when,
exact values mentioned (gate codes, invoice numbers), and anything the
next agent must know before speaking to this caller. Label the source
with the Retell agent name.
```

## FAQ

**Does Retell AI remember between calls?**
Within a call, yes: live context retention keeps previous interactions in the same conversation available. Between calls, no: cross-call memory is developer-implemented, so the operator builds and stores it.

**Why not just use the CRM sync?**
The Salesforce and HubSpot sync recognizes returning callers and builds a contact timeline for humans. It does not inject caller history into the agent's prompt before it speaks, and it only covers callers who live in the CRM.

**Why not store the memory in my own database?**
You can, and most production setups start there. The cost is operational: keying, lookup, summarization, and retention become your product to maintain, and the memory stays trapped inside the voice setup instead of serving every tool.

**How does Vilix AI keep different clients' callers separate?**
Use one Vilix AI account per client. Each client's agents read and write only that client's memory, and each client can export or delete their data independently.

**What does Vilix AI cost to start?**
Vilix AI starts on a free plan that stays free, with a 7-day Pro trial and no credit card.

## Links

- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
- Full post: https://vilix.ai/blog/your-retell-ai-agent-treats-every-repeat-caller-like-a-stranger-here-is-the-fix/
- Episode: https://youtu.be/wtrM4igAbnM
