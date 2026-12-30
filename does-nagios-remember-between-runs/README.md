# Does Nagios Remember Between Runs? retention.dat, status.dat and the Object Cache

Episode: [Agentic Pod EP136 on YouTube](https://youtu.be/2aZZcMyM4wk)

Source: https://vilix.ai/blog/does-nagios-remember-between-runs/ (Vilix AI blog post "Does Nagios Remember Between Runs? retention.dat Keeps the State. It Never Kept the Response.", read in full 2026-12-30).

## The three keepers

### 1. retention.dat holds the state across restarts

State retention in Nagios Core is controlled by the `retain_state_information` option in the main configuration file. Set it to 1 and Nagios saves host and service state before it shuts down or restarts, then reads that state back in at startup, using it to set the initial states before monitoring resumes.

- The file is named by the `state_retention_file` setting, conventionally `retention.dat`.
- During normal operation Nagios refreshes it on an interval set by `retention_update_interval`, which defaults to 60 minutes, so a crash loses at most the most recent hour of changes.
- Once Nagios has read the file at startup, the file is deleted and rebuilt as new state is saved.
- What it holds: current state and state history of each host and service, check attempt counts, last check times and next scheduled check times, notification state, acknowledgements, comments, and scheduled downtime entries.
- Since Nagios Core 3, comments and downtime live in the status and retention files, and comment and downtime IDs are retained across restarts.
- Modified attributes are retained too: runtime changes made through the web interface or external commands (notifications disabled for one service, flap detection turned off) are recorded through the `modified_attributes` mechanism, so a restart does not silently undo them. Program-wide settings can be carried over when `use_retained_program_state` is enabled.

### 2. status.dat holds the present, and only the present

While Nagios runs, the live picture lives in the file named by the `status_file` setting, conventionally `status.dat`. Nagios rewrites it on the `status_update_interval`, which defaults to 10 seconds, and the web interface CGIs read it to draw what is up, what is down, and what has been acknowledged right now.

The status file is deleted every time Nagios stops and recreated when it starts. It is a snapshot for display, not a memory. If retention is disabled, or the retention file is removed while Nagios is stopped, the next start rebuilds the picture by checking everything fresh, and acknowledgements, comments and downtime that existed only in that state are gone.

### 3. The configuration and object cache hold the setup

The object configuration files define the hosts, services, contacts, commands and time periods that make up the monitoring setup, and at startup Nagios compiles them into the object cache file. That layer answers "what should be checked, how often, and who gets told." It changes when an administrator edits it, not when a check runs.

Around these keepers sits the log file and its rotated archives, which record state changes and notifications as a historical trail. Useful for an audit or a post-mortem search, that trail is a log to be read line by line. It is not structured state a tool can pick up and continue from.

## The gap: the state survives, the response does not

Put the three keepers together and a restart loses almost nothing that Nagios itself owns: the setup in the configuration, the present in status.dat, and the recent state, acknowledgements and downtime in retention.dat.

What none of them stores is the response that surrounds an alert. A scheduled AI agent that triages Nagios problems wakes up, reads that a service is CRITICAL and acknowledged, and finds no shared record of why it was acknowledged, which checks were already run, which change was ruled out, or what fixed the identical failure last month. The retention file gives it a state and a comment field. The reasoning has to be reconstructed, usually by a person re-briefing the agent from scratch, or by the agent filling the gap with a plausible guess.

## The fix: give the automation one memory that outlives the state file

That missing layer is a different job from monitoring state, and it belongs in a memory built for agents rather than in a retention file. Vilix AI is that layer: a cloud-hosted memory service that AI tools and scheduled automations read and write over MCP, so there is zero infrastructure to run or maintain next to the monitoring server.

1. Connect each tool once over MCP: https://vilix.ai/get-started
2. At the start of a run, the agent calls `get_context` to pull the shared context: what was checked, what was ruled out, and what resolved the last identical failure, in the order it happened. Retrieval is semantic plus keyword.
3. At the end, it calls `save_turn` to store the full exchange, not a summary, with a source label for the tool and session that produced it. Failures are saved too.
4. When records disagree, newest wins. Projects keep clients separate, project rules scope each project, user rules follow you everywhere, skills store reusable runbooks, and the agent inbox passes notes between agents.
5. A scheduled agent wakes up into Vilix AI, pulls its last runs, and continues the work instead of starting blank.

The free plan is free forever, and the Pro plan comes with a 7-day free trial with no card required. Records can be exported or deleted at any time.

## Prompts

- "Before you triage this alert, pull the last three runs for this service. List what was already checked and ruled out, then continue from there."
- "Save this run in full: the alert, the checks you ran, what you ruled out, and the fix that worked, so the next run starts from this record."

## FAQ

- Does Nagios remember between runs? Its state, yes: retention.dat carries host and service state, acknowledgements, comments and downtime across restarts when retain_state_information is 1. Its live display file, status.dat, is deleted at every stop.
- What is not remembered? The response around an alert: the reasoning, the checks already run, the changes ruled out, and what fixed the same failure before.
- How does Vilix AI differ from retention.dat? retention.dat is Nagios state for Nagios. Vilix AI is a shared memory for the agents and tools around Nagios, storing full history with source labels that every run can read over MCP.

## Links

- Blog post: https://vilix.ai/blog/does-nagios-remember-between-runs/
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
