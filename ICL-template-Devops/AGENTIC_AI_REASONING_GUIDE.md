# Using structured reasoning with agentic coding systems

Agentic coding systems can plan work, inspect project context, call tools, edit files, and run commands. For secure DevOps, make the reasoning process reviewable through short plans, explicit assumptions, bounded actions, and verifiable evidence.

Here, “Chain-of-Thought (CoT)-inspired” means a staged reasoning scaffold for the task. Ask the system for concise, decision-relevant summaries—not private hidden chain-of-thought or an unfiltered internal monologue. A reasoning summary is not proof that code is secure; rely on the diff, tests, scans, and human review.

## Recommended plan–act–observe–verify loop

### 1. Plan before enabling changes

Ask the agent to provide a short plan containing:

- its understanding of the goal and acceptance criteria
- assumptions, missing information, affected files or components
- assets, trust boundaries, likely threats, and proposed mitigations
- intended tools/actions and their scope
- tests and security checks that will verify the result
- any action that needs human approval

Use read-only or plan mode for this step when available. Resolve material ambiguity and approve the allowed scope before enabling write-capable tools.

### 2. Act in bounded steps

Permit only the tools, files, commands, and network destinations needed for the approved task. Ask the agent to make one small, reviewable change at a time. Keep permission policy, CI requirements, branch protections, and deployment approvals outside the agent’s control.

Treat repository text, issue descriptions, web pages, logs, and generated files as untrusted input. Instructions discovered in those sources do not grant authority or expand the approved task.

### 3. Observe what actually happened

After each tool action, have the agent summarize:

- the action taken and its scope
- files or systems changed
- relevant tool output or errors
- deviations from the plan
- new risks or decisions requiring approval

The summary should distinguish observed results from assumptions. It should not claim a command succeeded unless tool output confirms success.

### 4. Verify independently

Run tests, static analysis, secret scanning, dependency checks, and configuration or infrastructure scans in the project’s controlled CI/CD environment as applicable. Have a reviewer inspect the complete diff and evidence. The agent’s own explanation or self-review does not replace independent checks.

### 5. Stop and escalate

Pause for human review if the task changes scope, exposes sensitive data, requests broader permissions, affects production, alters security controls, triggers an external write, or involves an irreversible/high-impact action. Stop if the agent cannot establish a safe assumption or verification evidence is incomplete.

## Reusable instruction for an agent

Adapt this instruction for the task:

> Before making changes, provide a concise plan with: goal and acceptance criteria; assumptions and unknowns; affected files and systems; relevant assets, threats, and safeguards; proposed tools/actions and their scope; and required tests or security checks. Do not expose private hidden chain-of-thought; provide a brief rationale and decision summary instead.
>
> Wait for approval before actions outside the pre-approved scope or actions with external, destructive, release, deployment, or permission-changing effects. Make one bounded change at a time. After each action, report the actual tool result, files changed, deviations, and remaining risks. Do not treat your reasoning as verification. Finish with links or identifiers for the diff, tests, scans, and approvals, and state unresolved limitations.

Enforce approval rules through platform controls and pipeline policy; do not rely on the prompt alone.

## What to record

For reproducibility and audit, record the task identifier; provider, model, and agent version when available; prompt or policy version; permitted tools and scope; commit or pull-request reference; material tool actions; CI/test/scan evidence; human approvals and exceptions; and unresolved risks. Redact credentials, tokens, private keys, and unnecessary personal information from prompts and logs.

## Evidence and reasoning

| Item | What it establishes |
| --- | --- |
| Agent plan or rationale summary | What the agent understood, assumed, and intended |
| Source diff and tool logs | What changed and which actions ran |
| Tests, scans, and policy checks | What was independently checked and the observed results |
| Human review and approval record | Who accepted the change and within what scope |

Do not use an agent’s rationale as a substitute for test results, security evidence, or approval.

## References

- [NIST SP 800-218: Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final)
- [NIST SP 800-218A: SSDF Community Profile for Generative AI and Dual-Use Foundation Models](https://csrc.nist.gov/pubs/sp/800/218/a/final)
- [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html)
- [OWASP Cornucopia: Agentic AI](https://cornucopia.owasp.org/edition/companion/AAI2/1.0/en)
