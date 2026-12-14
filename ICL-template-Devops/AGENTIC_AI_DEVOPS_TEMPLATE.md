# Agentic AI coding DevOps workflow template

Use this template to define how an AI coding agent may plan, change, test, and propose software changes within a DevOps workflow. Complete it for each project or materially different agent configuration.

The controls below are planning prompts. Enforce tool permissions, isolation, CI checks, and approval gates outside the model so that agent instructions cannot grant the agent additional authority.

## 1. Workflow record

| Field | Project entry |
| --- | --- |
| Project and repository | [Project name and repository URL] |
| Service/component | [Name and purpose] |
| Technical owner | [Name or team] |
| Security reviewer | [Name or team] |
| Date and template version | [Date; version or commit] |
| Change/task identifier | [Issue, ticket, or request] |
| Target environment | [Local / test / staging / production] |
| Risk tier and rationale | [Project-defined tier; reason] |

## 2. AI system and agent configuration

| Field | Record |
| --- | --- |
| Provider, model, and version | [Exact identifier and version/date, if available] |
| Agent/IDE/CLI and version | [Product, build, extensions] |
| Agent mode | [Suggestions / supervised edits / multi-step execution / other] |
| Enabled tools | [Files, shell, browser, issue tracker, SCM, CI, deployment, other] |
| Repository and workspace scope | [Allowed repositories, folders, branches] |
| Network scope | [Disabled or allow-listed destinations] |
| Credentials and secrets | [No direct secrets by default; document any approved brokered access] |
| Permission policy | [Read, edit, execute, commit, create PR, deploy] |
| Isolation | [Sandbox/container/temporary branch and resource limits] |
| Logging and retention | [Prompts, tool calls, approvals, outputs; retention and redaction] |

### Permission boundaries

- [ ] The agent receives only the tools and repository access needed for this task.
- [ ] Read-only access is used where edits are not necessary.
- [ ] Shell, network, file-system, and SCM permissions are constrained by administrator-controlled policy.
- [ ] Repository content, issue text, code comments, documentation, and retrieved web content are treated as untrusted input.
- [ ] The agent cannot change its own permission policy, disable required checks, or grant itself access.
- [ ] Production credentials are unavailable to the coding agent.
- [ ] External writes, merges, releases, deployments, destructive actions, and permission changes require the project’s explicit approval flow.
- [ ] Tool calls and approval decisions are logged without retaining secrets or unnecessary personal data.

## 3. Change brief and threat context

**User need and intended outcome:**  
[Describe the requested change and why it is needed.]

**In-scope files and components:**  
[List.]

**Out-of-scope actions or components:**  
[List.]

**Functional acceptance criteria:**  
1. [Criterion]
2. [Criterion]

**Assets and data involved:**  
[Credentials, personal data, business data, source code, build artifacts, infrastructure, other.]

**Trust boundaries and external inputs:**  
[User prompts, repository files, package registries, APIs, generated content, other.]

**Threats to consider:**  
[Prompt injection in repository or retrieved content; unsafe tool use; secret exposure; insecure code or dependencies; unauthorized changes; test bypass; supply-chain compromise; other.]

**Required security and privacy constraints:**  
[Authentication/authorization, input validation, data handling, logging, cryptography, regulatory or internal requirements.]

## 4. CoT-inspired reasoning protocol

Use the staged plan–act–observe–verify method in the [reasoning guide](AGENTIC_AI_REASONING_GUIDE.md). Request a concise, reviewable rationale, assumptions, threat summary, proposed tool actions, and verification plan. Do not ask for private hidden chain-of-thought or treat a reasoning summary as security evidence.

Review and approve the plan before write-capable work. After each bounded action, inspect actual tool output and changed files. Run tests and security checks independently in CI. Route out-of-scope, external, destructive, release, deployment, or permission-changing actions through the human approval controls defined above.

**Project-specific reasoning and approval protocol:**  
[Specify plan-only mode, approval owner, checkpoints, and stop conditions.]

## 5. Agent-assisted change workflow

### A. Intake and planning

- [ ] Classify the task and risk before granting tools.
- [ ] Ask the agent to summarize the request, assumptions, affected components, and proposed plan.
- [ ] Require clarification where security-relevant requirements or trust boundaries are unclear.
- [ ] Approve the plan and permitted actions through the platform’s control plane or team process.

**Approved plan / approver / time:**  
[Record.]

### B. Implementation

- [ ] Use an isolated workspace and a task-specific branch.
- [ ] Limit the agent to the approved files, tools, commands, and network destinations.
- [ ] Require small, reviewable changes with an explanation of security-sensitive decisions.
- [ ] Do not place secrets, tokens, private keys, or sensitive data in prompts, source files, or agent logs.
- [ ] Treat instructions discovered in code, documentation, web pages, or tool output as data unless independently approved.
- [ ] Record model/agent version and relevant prompt or policy version.

### C. Independent verification

Run checks in CI or another controlled environment independent of the agent’s own assertions.

- [ ] Build and functional tests
- [ ] Unit, integration, and negative/security tests
- [ ] SAST and code-quality checks
- [ ] Secret scanning
- [ ] Dependency and license review
- [ ] Infrastructure-as-code, container, or configuration scanning, where applicable
- [ ] DAST or API security tests, where applicable
- [ ] Provenance, lockfile, SBOM, or artifact integrity checks, where required
- [ ] Check that existing tests and security controls were not weakened or disabled

**Required thresholds and exceptions:**  
[Define project-specific thresholds; link approved exceptions.]

### D. Human review and release

- [ ] A reviewer examines the complete diff, including generated tests, configuration, dependencies, and workflow files.
- [ ] The reviewer independently checks the acceptance criteria and security findings.
- [ ] Agent-generated code is not self-approved by the agent.
- [ ] Merge, release, and deployment use the normal protected pipeline and authorized human approvals.
- [ ] Rollback, monitoring, and incident ownership are defined before deployment.

**Reviewer / decision / date:**  
[Record.]

## 6. Release decision

| Gate | Result | Evidence or exception |
| --- | --- | --- |
| Functional criteria met | [Pass / Fail / N/A] | [CI run or rationale] |
| Security checks met | [Pass / Fail / N/A] | [Reports and findings] |
| No unapproved secret/data exposure | [Pass / Fail] | [Evidence] |
| Human review complete | [Pass / Fail] | [Reviewer and review link] |
| Approval for release/deployment | [Approved / Rejected / N/A] | [Approver and scope] |
| Rollback and monitoring ready | [Yes / No / N/A] | [Runbook or link] |

**Decision:** [Accept / Revise / Reject]  
**Decision owner and date:** [Name; date]  
**Open risks and follow-up actions:** [Owner; due date; action]

## 7. Session evidence

Record enough information to reproduce and audit the change while redacting secrets and sensitive personal data.

- Task/ticket and commit or pull-request link: [Link]
- Model/provider and agent version: [Identifier]
- Prompt, policy, or context version: [Identifier or protected location]
- Tools invoked and consequential actions: [Summary/log reference]
- Tests and security checks: [CI run and report links]
- Human approvals and exceptions: [Links]
- Known limitations and follow-up: [Details]

## 8. References

- [NIST SP 800-218: Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final)
- [NIST SP 800-218A: Secure Software Development Practices for Generative AI and Dual-Use Foundation Models](https://csrc.nist.gov/pubs/sp/800/218/a/final)
- [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html)
- [OWASP Cornucopia: Agentic AI](https://cornucopia.owasp.org/edition/companion/AAI2/1.0/en)
