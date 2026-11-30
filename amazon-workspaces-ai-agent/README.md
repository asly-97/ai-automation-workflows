# Amazon WorkSpaces AI Agent: The Agentic Preview, Explained and Set Up

On November 29, 2026, AWS announced the preview of agentic capabilities in Amazon WorkSpaces. Every user's cloud desktop now includes an AI agent, configured for their role and governed by organizational policies. There are no separate AI tools to install, configure, or secure, so users start working with their agent from their first login.

This guide covers what shipped, how the control model works, how to try the preview step by step, and the gotchas to know first. It goes with Agentic Pod EP76: https://youtu.be/Iz1rCFZqeA8

## What the agent does

Users work with the agent through chat, a terminal, or the full desktop. AWS gives three example jobs in the announcement:

- A developer asks the agent to write code and review code.
- An analyst asks the agent to explore a dataset.
- A manager asks for a first draft of a document.

The agent runs inside the user's WorkSpace, in a sandbox, using only the files and approved tools each task needs, so work goes from idea to outcome without leaving the WorkSpace.

## The control model: personas, policies, sandbox

Instead of every team installing its own AI tools, IT gets one governed rollout:

- **Personas.** Administrators assign role-based preconfigured WorkSpaces. Each persona bundles the models, connectors, skills, and policies that role needs, and admins can still adjust any individual WorkSpace.
- **Model choice.** In the WorkSpaces console, administrators choose which Amazon Bedrock models each persona can use.
- **Approved tools.** Admins connect the agent to approved tools. AWS names GitHub and Asana in the announcement.
- **Skills and workflows.** Admins publish the organization's standards as reusable skills and workflows, so the agent follows house rules by default.
- **Policies.** Policies govern the agent's internet access, file access, and tools.
- **Credentials.** The agent's model and connector credentials are not stored on the WorkSpace, and administrators decide which folders and tools the agent can use.
- **Billing and audit.** Model usage runs through Amazon Bedrock in the customer's own AWS account, so it appears in existing billing and account controls. Logs of model usage are delivered to Amazon CloudWatch, Amazon S3, or Amazon Data Firehose for audit. Requests are processed in US Regions through cross-Region inference.

## How to try the preview, step by step

1. **Use the right Region.** The preview is available in the US East (Ohio) Region. Point your WorkSpaces setup there.
2. **Create a new WorkSpace.** Per the administration guide, as reported at launch, the agent comes on new WorkSpaces, so plan a fresh desktop rather than expecting an existing one to gain an agent.
3. **Check the requirements.** The administration guide, as reported at launch, points to Windows Server 2025, the DCV protocol, and a Power bundle or larger.
4. **Build the persona as an admin.** In the WorkSpaces console, choose the Amazon Bedrock models for the role, connect approved tools such as GitHub and Asana, publish your standards as skills and workflows, and set policies for internet access, file access, and tools.
5. **Sign in and give it one real task.** Open the chat, the terminal, or the desktop and hand the agent a real job: a code review, a dataset to explore, or a document draft.
6. **Watch the meters and the logs.** The agent capabilities carry no additional charge during the preview, but you pay standard WorkSpaces rates and Amazon Bedrock usage in your own account. Read the usage logs in CloudWatch, S3, or Data Firehose like you mean it.

## Gotchas and limits

- It is a preview, in one Region only (US East, Ohio), and preview behavior can change before general availability.
- New WorkSpaces only, per the administration guide as reported at launch. An existing fleet does not get agents automatically.
- The reported requirements (Windows Server 2025, DCV protocol, Power bundle or larger) rule out the smallest, cheapest desktops for now.
- The audit logs described in the announcement cover model usage. Know exactly what is and is not logged before you roll this out to a whole team.
- During the preview, the agent itself is reported to be Claude Code, preinstalled and running on Amazon Bedrock. Treat that as preview detail, not a permanent architecture promise.

## Who this is for

- IT teams who want one governed agent rollout instead of fragmented, team-by-team AI adoption.
- Regulated teams who need the agent's models, tools, files, and logs under their own AWS account controls.
- Teams already standardized on Amazon WorkSpaces who want agents inside the desktops they already manage.

## Sources

- AWS announcement, November 29, 2026: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-workspaces-agentic-preview/
- Amazon WorkSpaces product page: https://aws.amazon.com/workspaces/
- Episode: https://youtu.be/Iz1rCFZqeA8
