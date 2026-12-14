# DevOps and secure DevOps templates for AI-assisted coding
<img width="862" height="318" alt="image" src="https://github.com/user-attachments/assets/4ab235fb-a0eb-4896-b083-4f4701c384bd" />

This folder contains reusable prompt templates and workflow documentation for integrating AI-generated code leveraging ICL into software development and DevSecOps practices. The newer workflow documents cover agentic coding systems that can use tools or perform multi-step tasks, and rapid natural-language-driven coding commonly called vibe coding.

These templates are starting points. Tailor them to the system, data, threat model, and risk of each project. Enforce permissions, security checks, and release approvals through platform configuration and CI/CD policy; prompt wording alone is not an access-control mechanism.

## Contents

| File | Use |
| --- | --- |
| [ICL-prompt-template.md](ICL-prompt-template.md) | Reusable prompt for generating code with explicit security requirements |
| [ICL-prompt-template.yaml](ICL-prompt-template.yaml) | YAML form of the universal ICL security-pattern template |
| [AGENTIC_AI_DEVOPS_TEMPLATE.md](AGENTIC_AI_DEVOPS_TEMPLATE.md) | Plan, configure, verify, and govern agentic AI coding in a DevOps workflow |
| [AGENTIC_AI_REASONING_GUIDE.md](AGENTIC_AI_REASONING_GUIDE.md) | Use a reviewable plan–act–observe–verify reasoning loop without requesting private hidden chain-of-thought |
| [SECURE_VIBE_CODING_TEMPLATE.md](SECURE_VIBE_CODING_TEMPLATE.md) | Capture requirements and apply secure development checks in rapid AI-assisted coding |
| [ICL-Devops-template.png](ICL-Devops-template.png) | DevSecOps integration diagram |

## Suggested use

1. Choose the workflow document that fits the coding approach, then complete its project, system, and risk fields.
2. Use the reasoning guide to request concise plans, assumptions, security rationales, and verification evidence.
3. Use the ICL prompt template to provide task-specific functional and security context.
4. Apply the project’s security checks in CI/CD and review generated diffs independently.
5. Record the AI system/version, prompt or policy version, relevant tool actions, checks, and approvals needed to reproduce the change.
6. Review and update the controls when the model, agent permissions, tools, dependencies, or deployment context changes.

The templates do not certify a system as secure and do not replace a project threat model, secure code review, or validation in the target environment.

## Guidance referenced

- [NIST SP 800-218, Secure Software Development Framework (SSDF)](https://csrc.nist.gov/pubs/sp/800/218/final)
- [NIST SP 800-218A, SSDF Community Profile for Generative AI and Dual-Use Foundation Models](https://csrc.nist.gov/pubs/sp/800/218/a/final)
- [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html)
- [OWASP Cornucopia: Agentic AI](https://cornucopia.owasp.org/edition/companion/AAI2/1.0/en)

The templates and documentation are covered by the repository [CC BY 4.0 license](../LICENSE), subject to its stated scope and exclusions.
