# UiPath Automation Suite 2.2610: Run Agents Inside Your Own Walls

UiPath announced Automation Suite 2.2610 on December 7, 2026. UiPath says the release shipped on December 2, 2026 as the 2026 long term support (LTS) release. It brings the UiPath agentic stack to every self hosted deployment option, so agents, robots, and people can work in one governed platform inside your own perimeter.

Primary sources: UiPath Automation Suite product page: https://www.uipath.com/product/automation-suite and the UiPath announcement of December 7, 2026 (Business Wire).

## What shipped

- The agentic stack on AKS, EKS, OpenShift, GKE, Rancher, and Linux: Maestro Orchestrate, Agent Builder, Context Grounding, and GenAI Activities
- Conversational Agents: governed assistance for employees, with answers grounded in internal enterprise documents indexed on customer infrastructure
- Delegate: a governed desktop agent that completes manual desktop tasks across applications, under the platform's unified identity and audit controls
- UiPath IXP for unstructured documents: LLM based extraction from non templated documents, including contracts and correspondence, without requiring dedicated GPUs
- Maestro Flow and Case: run agents, robots, and people in one end to end process, and manage long running exceptions as cases
- No platform shift required: existing team skills, security reviews, and operational requirements still apply, per UiPath

## Step by step

1. Pick the Kubernetes you already operate: AKS, EKS, OpenShift, GKE, or Rancher. With no cluster practice, use the Linux flavor, which provisions an embedded Kubernetes.
2. Install the suite with the single command line installer, uipathctl. One install, one operating model, end to end support from UiPath.
3. Design your first agent in Agent Builder. Start with one narrow, high volume workflow.
4. Ground it: index the internal documents it may use with Context Grounding, on your own infrastructure.
5. Orchestrate it in Maestro: Flow for the end to end process, Case for long running exceptions and investigations.
6. Add Delegate for the manual desktop steps that have no API, and Conversational Agents as the staff facing front door.
7. Choose your model policy: route inference to OpenAI GPT, Anthropic Claude, or Google Gemini, or run UiPath recommended open source models entirely on premises.
8. Plan the operating rhythm: this is an annual LTS release with cumulative updates every three months, and your team runs them.

## Governance checklist

- Keep process logic, agent configurations, grounded knowledge, and audit trails inside your own infrastructure and jurisdiction, which is the design point of the suite.
- Air gapped deployment is supported for environments with restricted outbound connectivity.
- The platform is FIPS 140-2 compliant, per UiPath, with sovereign cloud support on AWS and Azure.
- Data, agents, audit trails, and, when you choose, model execution stay inside your perimeter.

## Catches

- Self hosted means you operate it: cluster, upgrades, and the three month cumulative updates are yours.
- Automation Cloud remains the broadest path and gets new capabilities first. Some reach Automation Suite later, and some may not, per UiPath's own comparison.
- This is enterprise software: budget for platform skills, not just licenses.

## Links

- UiPath Automation Suite product page: https://www.uipath.com/product/automation-suite
- Episode: EP90 on Agentic Pod: https://youtu.be/O-nIKBlQJsc
