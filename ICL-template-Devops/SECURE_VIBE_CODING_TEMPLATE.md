# Secure DevOps template for vibe coding

Use this template for rapid, natural-language-led AI coding, including workflows called vibe coding. It helps teams keep requirements, security checks, and review evidence visible while iterating quickly. Adapt the controls to the project risk and deployment context.

A prompt can guide an AI system, but it does not enforce permissions or prove that generated code is secure. Enforce access limits, automated checks, and release approvals through the development platform and CI/CD pipeline.

## 1. Project and change record

| Field | Entry |
| --- | --- |
| Project/repository | [Name and URL] |
| Change request | [Issue or task identifier] |
| Product owner / technical owner | [Names or teams] |
| Security reviewer | [Name or team] |
| AI tool, model, and version | [Exact details available] |
| Development environment | [IDE, agent, runtime, sandbox] |
| Branch and target environment | [Branch; local/test/staging/production] |
| Risk tier and rationale | [Project-defined tier; reason] |
| Date and template version | [Date; version or commit] |

## 2. Define the change before prompting

**User problem:**  
[Who needs what, and why?]

**Desired behavior:**  
[Describe expected behavior with examples.]

**Acceptance criteria:**  
1. [Observable criterion]
2. [Observable criterion]

**Out of scope:**  
[Features, data, systems, or actions that must not change.]

**Data classification and privacy constraints:**  
[Public/internal/confidential/personal/sensitive data; permitted processing and retention.]

**Assets and trust boundaries:**  
[Accounts, data stores, APIs, browser inputs, file uploads, services, infrastructure.]

**Security requirements:**  
[Authentication, authorization, validation, output encoding, secrets, logging, rate limits, error handling, encryption, availability, other.]

**Applicable standards or policies:**  
[Internal policy, OWASP ASVS, NIST SSDF, CWE, regulatory requirements, other.]

## 3. Set safe AI coding boundaries

- [ ] Use a task-specific branch and a test or sandbox environment.
- [ ] Keep production systems and production credentials outside the coding agent’s reach.
- [ ] Limit file, shell, network, repository, and tool permissions to what the task needs.
- [ ] Do not let generated changes widen agent permissions, disable branch protections, or bypass CI checks.
- [ ] Treat prompts, external documents, repository content, and retrieved text as potentially untrusted.
- [ ] Do not submit secrets, private keys, tokens, or sensitive data to an AI service unless the service and data use are explicitly approved.
- [ ] Require separate approval for external writes, commits, merges, releases, deployments, destructive operations, or access changes.
- [ ] Keep an appropriate record of prompts, model/version, material tool actions, and approvals; redact secrets and unnecessary personal information.

**Approved tools, directories, commands, and network destinations:**  
[List or link to enforced policy.]

**Actions requiring human approval:**  
[List.]

## 4. Prompt-and-review cycle

For each substantial change, record the prompt and review the agent’s answer before proceeding. Use the [reasoning guide](AGENTIC_AI_REASONING_GUIDE.md) to request a concise, auditable plan and rationale rather than private hidden chain-of-thought.

For each cycle, ask the agent to state the goal, assumptions, relevant threats, intended files/actions, security controls, and verification plan. Review the plan before authorizing changes. After execution, distinguish actual tool results and test evidence from the agent’s explanation. Pause if scope or permissions need to expand.

### Cycle [number]

**Prompt/request:**  
[State one small, bounded change. Include relevant context and acceptance criteria.]

**Expected files or components:**  
[List.]

**Security constraints for this change:**  
[List.]

**Agent plan and assumptions:**  
[Record the proposed approach and any assumptions.]

**Human decision on the plan:**  
[Approved / revise / reject; reviewer and date.]

**Generated change:**  
[Commit, diff, or pull-request link.]

**Checks run and results:**  
[Tests, SAST, secret scan, dependency scan, configuration scan, other.]

**Review findings and changes requested:**  
[Record.]

Repeat the cycle until the acceptance criteria and release gates below are met.

## 5. Secure implementation checklist

### Application code

- [ ] Validate inputs at trust boundaries and handle malformed or unexpected values safely.
- [ ] Enforce authorization on the server or trusted service for every protected operation.
- [ ] Use safe query, serialization, file, path, and output-handling APIs.
- [ ] Handle errors without exposing secrets, internal data, or stack traces to users.
- [ ] Store and use secrets through approved secret-management mechanisms.
- [ ] Apply secure defaults and least privilege.
- [ ] Protect sensitive data in transit, at rest, logs, and telemetry as required.
- [ ] Add tests for security-relevant negative cases and authorization boundaries.

### Dependencies and build

- [ ] Review new or changed dependencies, versions, sources, and licenses.
- [ ] Use the project’s lockfile and approved package registries.
- [ ] Run dependency, secret, and static-analysis checks.
- [ ] Scan IaC, container images, workflows, and configuration if they changed.
- [ ] Confirm generated changes did not weaken tests, CI rules, branch protection, or security configuration.

### AI-specific review

- [ ] Review the full diff; do not rely on the agent’s explanation or self-assessment.
- [ ] Check generated tests for meaningful assertions and coverage of failure cases.
- [ ] Check comments, documentation, and examples for insecure instructions or exposed data.
- [ ] Test for prompt-injection or unsafe tool behavior if the application itself uses AI agents or untrusted retrieved content.
- [ ] Record model/tool version and material prompt or policy changes so results can be interpreted later.

## 6. CI/CD release gates

Define project-specific pass criteria before merging.

| Gate | Required check | Result/evidence |
| --- | --- | --- |
| Build and functional behavior | [Commands/workflow and criteria] | [Run link/result] |
| Tests | [Unit/integration/security tests] | [Run link/result] |
| Static analysis | [Tool, policy, severity threshold] | [Report/result] |
| Secrets and dependencies | [Tools and acceptance policy] | [Report/result] |
| Infrastructure/configuration | [Checks, if applicable] | [Report/result] |
| Independent review | [Reviewer and required approvals] | [Review link/result] |
| Release authorization | [Approver, scope, and environment] | [Approval link/result] |
| Monitoring and rollback | [Signals and rollback procedure] | [Runbook/link] |

**Exceptions:** [Record the finding, rationale, approver, compensating control, and expiry date.]

## 7. Completion record

**Final acceptance decision:** [Accept / revise / reject]  
**Reviewer and date:** [Name; date]  
**Commit or PR:** [Link]  
**Known limitations:** [List]  
**Follow-up tasks and owners:** [List]  
**Deployment decision:** [Not deployed / approved for environment; approver]

## 8. References

- [NIST SP 800-218: Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final)
- [NIST SP 800-218A: SSDF Community Profile for Generative AI and Dual-Use Foundation Models](https://csrc.nist.gov/pubs/sp/800/218/a/final)
- [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html)
- [OWASP Cornucopia: Agentic AI](https://cornucopia.owasp.org/edition/companion/AAI2/1.0/en)
