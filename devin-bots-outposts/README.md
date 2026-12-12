# Devin Bots and Outposts: run a cloud agent on machines you own

On December 11, 2026, Cognition announced that Devin Bots can now control any machine you own: a laptop, a GPU box, a Modal container, or even a Roomba. The mechanism is Devin Outposts, a named queue of Devin sessions served by workers running on your own machines. This guide walks through how outposts work, how to set one up, and where the sharp edges are. Product claims are as Cognition and the Devin documentation state them.

- Episode: EP100 on Agentic Pod: https://youtu.be/jedCbpK-COo

## What changed on December 11

- Outposts launched in July 2026 for regular Devin sessions. The December 11 news is that Devin Bots, the always on Devins that own an outcome and manage child sessions, can now set up and use outposts.
- Cognition's announcement, in its own words: "Devin Bots live in the cloud. Now, they can control any machine you own. Your laptop, a GPU, a Modal container, or even your Roomba. (Yes, really!) Just ask your Devin Bot to set up an outpost."
- A Bot can send a child session to any outpost it can already reach, with no per-Bot sharing step for organization outposts.

## How an outpost works

- An outpost is a named queue of Devin sessions. Sessions started on an outpost wait in its queue until one of your machines picks them up.
- Every machine that serves sessions is a worker. Devin's agent loop (inference and planning) stays in Devin Cloud; every command, file edit, and repository operation runs on your machine.
- The worker opens an outbound connection to Devin Cloud and watches the queue. Workers only need outbound HTTPS: no inbound ports, public IPs, or VPN tunnels.
- Sessions execute on the machine with your user's permissions, with your repositories, toolchains, GPU drivers, and internal network access.
- Scaling is linear: N workers serve N concurrent sessions, and the rest wait in the queue. Since September 30, 2026, queued sessions wait for a free machine instead of failing.

## Step by step: your first outpost

You need a Devin Pro, Max, or Teams account (the plans outposts are available on), plus a machine you are comfortable letting an agent work on. The Devin docs recommend a dedicated directory, or better, a machine reserved for long running agentic work, like a Mac mini on your desk.

1. Install the Devin CLI on the machine:

```bash
curl -fsSL https://cli.devin.ai/install.sh | bash
```

2. Create the outpost in Devin Cloud: Settings, Environment, Outposts, Create Outpost. Give it a name (for example `gpu-h200` or `mac-mini`) and pick the machine platform (Linux, Windows, or Mac). You get an outpost token that is shown only once, so save it immediately.
3. Start the worker from the directory you want sessions to work in. Repositories live under a `repos` subdirectory of that directory, so pre-clone there to skip the clone at session start:

```bash
cd /path/to/worker/directory
devin worker start --outpost=<your-outpost-name> --token=<your-outpost-token>
```

4. Start a session on the outpost: in Devin Cloud, pick the outpost under Configuration, Virtual environment. From Slack, use the bang command, for example:

```text
@Devin !outpost gpu-h200 profile the training loop and fix the slowest kernel
```

5. Or skip the manual setup: ask your Devin Bot to set up an outpost, which is the flow Cognition announced on December 11.

The only hard requirement on the machine is git. Optional extras switch features on: ffmpeg for screen recording, Chrome or Chromium for browser use (point `DEVIN_CHROME_PATH` at it), and a display for computer use (on macOS, grant Screen Recording and Accessibility permissions to the worker process).

## Personal versus shared outposts

- A personal outpost is created when you run `devin worker start` signed in with `devin auth login` and no token. Only you can start sessions on it. Automations, service users, and other members cannot.
- A shared outpost is created by an account admin, or anyone with the Outposts write permission, under Settings, Environment, Outposts. Members of the organizations it is shared with can start sessions on it, and so can automations and sessions started with a service user's API key.
- To run new sessions on a shared outpost by default, an admin can set it as the organization default under Settings, Devin, Default platform.

## Examples Cognition gives

- A GPU box: Devin debugs a failed training run on the machine where it happened, with the real drivers and data.
- A VM inside your network: the session reaches internal services and staging databases that a cloud sandbox cannot see.
- A Mac mini on your desk: Xcode builds and Apple silicon tests run end to end.
- Launch demos also showed a Bot selecting a training checkpoint on a Modal H100 container, tuning a robot arm on an NVIDIA DGX Spark, and driving a Roomba.

## Gotchas and limits

- The big one, from the Devin docs warning on Bots: anyone who can message the Bot can have it run commands without approval on any outpost it can use, including outposts available through its organization. Whoever can talk to the Bot can, in effect, talk to your machine. Keep Bots that can reach outposts on a tight leash.
- One worker serves one session at a time by default. A Bot whose job is spawning child sessions can starve the worker its children need; raise `--concurrency` deliberately, or add machines.
- Outposts shift real infrastructure responsibility to you: provisioning, isolation, capacity, monitoring, patching, and recovery. Cognition describes the operational complexity as comparable to a VPC deployment and aims outposts at tech native organizations and small trusted teams. Most teams should stay on the managed hosting.
- Passwordless sudo is only for dedicated machines that are recycled between sessions, per Cognition's guidance.
- Only roles with an Outposts permission see the Outposts tab, and Dedicated Tenant accounts have outposts off by default.

## Who it is for

Teams already on Devin Pro, Max, or Teams whose work breaks in a cloud sandbox: GPU training jobs, Xcode and Apple silicon builds, and code that must run inside a private network. Start with a personal outpost on a spare, dedicated machine, watch the first sessions closely, and only go shared when the team and the machine are both ready.
