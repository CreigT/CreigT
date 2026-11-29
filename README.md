# Terrence Creig | Cybersecurity & Secure AI Systems

**SNHU cybersecurity student | Defensive security learner | AI security builder | Founder, Creignificent LLC**

I am building hands-on skills in cybersecurity while developing AI applications and security-focused software. My current direction is **trusted execution, secure autonomy, zero-trust authorization, and verifiable systems**.

I document what I am learning, what I have implemented, and what has actually been tested. **A repository or prototype is not proof of production readiness.**

## Governance

Master catalog and rulebook: [Creignificent-ai-agents-](https://github.com/CreigT/Creignificent-ai-agents-). Operational card: [docs/OPERATIONAL_CARD.md](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/docs/OPERATIONAL_CARD.md). Unified security layer card: [docs/SECURITY_LAYER_CARD.md](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/docs/SECURITY_LAYER_CARD.md).

Every security and agent repo is required to follow the [card-as-gate rule](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/docs/CARD_GATE.md); compliance is tracked in the [registry](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/AGENTS.md) and enforced at promotion. At [`829839c`](https://github.com/CreigT/Creignificent-ai-agents-/commit/829839c94fa04755cc45351ad4446e0e701a8ad1), 3 of 51 entries have a card on file (`CARD_PRESENT: yes`): NetSentinel's card matches its code, and ScamShield's and WardenAi's cards are present but not yet matched to code. The other 48 have no card recorded. Two entries (Medi-Claim Checker, #43, and SNHU Python Labs, #50) are `OUT_OF_SCOPE`.

## Cybersecurity journey
- **Studying:** Python scripting, network fundamentals, defensive security, security testing, and cybersecurity ethics at SNHU.
- **Practicing:** Authorized labs with Wireshark, Nmap, virtual machines, Linux, and local AI tools.
- **Exploring:** Prompt-injection defense, human-in-the-loop approvals, least privilege, secure agent tooling, and audit evidence.
- **Career direction:** Entry-level IT/cybersecurity opportunities and continued development in secure AI engineering.

[Cybersecurity Journey](https://github.com/CreigT/Cybersecurity-journey) · [My security engineering standards](https://github.com/CreigT/Cybersecurity-journey/blob/main/docs/BUILD_STANDARDS.md) · [Python course labs](https://github.com/CreigT/SNHU-IT140-Python-Labs)

## Featured security-focused repositories
| Project | What it explores | Governance status |
| --- | --- | --- |
| [NetSentinel](https://github.com/Creignificent/netsentinel) ([live](https://netsentinel-five.vercel.app)) | Free, read-only home network device inventory. | PRODUCTION · [CARD VERIFIED] at [`ff7ad98`](https://github.com/Creignificent/netsentinel/commit/ff7ad98fd03bb61839e8b01c2e4fa5fdadda1a25) |
| [CyberGuard AI](https://github.com/CreigT/cyberguard-ai) | Local-first defensive source/log review, deterministic checks, optional local AI, human review, audit metadata. | [NOT IN REGISTRY] · [PRIVATE] |
| [WardenAI](https://github.com/CreigT/WardenAi) | AI workflow authorization and policy decisions; implementation and validation must be checked in its own repository. | [NOT IN REGISTRY] |
| [God's Eye CyberOps](https://github.com/CreigT/gods-eye-view-cyberops) | Cybersecurity operations and understandable threat information. | [NOT IN REGISTRY] · [PRIVATE] |
| [Secure Stack AI](https://github.com/CreigT/secure-stack-ai-v1) | AI-assisted security event explanation. | [NOT IN REGISTRY] · [PRIVATE] |
| [AgentPassport](https://github.com/CreigT/agentpassport) | Local browser-based spending policy demonstration; **not** a real payment authorization service. | [NOT IN REGISTRY] · [PRIVATE] |
| [SNHU Python Labs](https://github.com/CreigT/SNHU-IT140-Python-Labs) | Coursework exercises and foundational Python programming. | [NOT IN REGISTRY] · [PRIVATE] |

**Verification:** Visitors can verify any claim by opening the linked [operational card](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/docs/OPERATIONAL_CARD.md) and running the walkthrough in the [VERIFY](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/README.md#verify) section.

Rows marked [PRIVATE] require access; those links return 404 without it. To request access, email [Creignificent@gmail.com](mailto:Creignificent@gmail.com).

## My engineering standards

The required standard is the seven zero-trust principles in the [unified security layer card](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/docs/SECURITY_LAYER_CARD.md). They are requirements, not a claim that every repository already enforces them. The card itself records each principle as currently partial.

1. **Least-privilege access:** Agents get only the access a single action needs, never standing production credentials.
2. **Role-based authorization:** Every privileged endpoint checks the caller's role, not just whether they're authenticated.
3. **Input validation:** Every external input is validated, and anything unrecognized is denied.
4. **Credential protection:** Secrets come only from environment or secret stores. They're never hardcoded, never returned to agents, and missing secrets fail closed.
5. **Audit logging:** Every admit, review, credential access, execution and kill is logged durably and can't be tampered with.
6. **Tenant data isolation:** One tenant's data, credentials and audit trail can never reach another tenant.
7. **Human approval for sensitive actions:** Every ACT-level action needs explicit, per-action human approval (see [section 3](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/docs/SECURITY_LAYER_CARD.md#3-approval-flow)).

## Tools and technologies
**Learning and labs:** Python, Linux, Wireshark, Nmap, virtual machines, VS Code, Ollama.  
**Application development:** JavaScript, TypeScript, APIs, Next.js, GitHub, Vercel.  
**Focus areas:** defensive security, AI-agent authorization, security automation, auditing, and secure system design.

## Why I build
I operate Creignificent LLC and bring real operational problems into my software projects. My long-term goal is to connect practical engineering, cybersecurity, and responsible AI to build useful and trustworthy systems.

**Learn → Build → Test → Verify → Improve**

Descriptions reflect tested state as of the linked commit, not marketing.

*Sponsored by CREIGNIFICENT LLC.*

## Truth Test

Re-checked on 29 November 2026 at 3:15 PM, America/Los_Angeles. Status markers come only from [`AGENTS.md` at `829839c94fa04755cc45351ad4446e0e701a8ad1`](https://github.com/CreigT/Creignificent-ai-agents-/blob/829839c94fa04755cc45351ad4446e0e701a8ad1/AGENTS.md), the current governance `main` HEAD. The six new entries were added in [`ba615ca193a274e59b7088d15d50d5c9e010dd3f`](https://github.com/CreigT/Creignificent-ai-agents-/commit/ba615ca193a274e59b7088d15d50d5c9e010dd3f); this HEAD only updates the operational-card counts to match.

**Verified**
- The registry has 51 numbered entries (47 CONCEPT, 1 WORKING, 1 PRODUCTION, 2 OUT_OF_SCOPE). Field lines only (not the prose mention of `CARD_PRESENT: no`) count as: `CARD_PRESENT: yes` on 3 entries, `CARD_PRESENT: no` on 48; `CARD_MATCHES_CODE: yes` on 1, `no` on 2, `n/a` on 48; `ZERO_TRUST_PROTOCOL: enforced` on 1, `partial` on 0, `unverified` on 50. NetSentinel (entry 41) is PRODUCTION, `CARD_PRESENT: yes`, `CARD_MATCHES_CODE: yes`, `ZERO_TRUST_PROTOCOL: enforced`, `CARD_VERIFIED_AT: 89031676001a6680409ba5e4f16e3ad559b90404` (the live site still serves application files from `ff7ad98fd03bb61839e8b01c2e4fa5fdadda1a25`). ScamShield (entry 27) is WORKING, `CARD_PRESENT: yes`, `CARD_MATCHES_CODE: no`, `ZERO_TRUST_PROTOCOL: unverified`, and still carries `DOWNGRADE_REVIEW`. WardenAi (entry 51) is CONCEPT, `CARD_PRESENT: yes`, `CARD_MATCHES_CODE: no`, `ZERO_TRUST_PROTOCOL: unverified`. Medi-Claim Checker (entry 43) and SNHU Python Labs (entry 50) are `OUT_OF_SCOPE`. CyberGuard AI (#46), God's Eye CyberOps (#47), Secure Stack AI (#48), and AgentPassport (#49) are CONCEPT with no card.
- Commit [`f2dd1b01df6a158e9145efd60d1d11caa375acfa`](https://github.com/CreigT/Creignificent-ai-agents-/commit/f2dd1b01df6a158e9145efd60d1d11caa375acfa) exists (HTTP 200). Commit [`89031676001a6680409ba5e4f16e3ad559b90404`](https://github.com/Creignificent/netsentinel/commit/89031676001a6680409ba5e4f16e3ad559b90404) exists (HTTP 200), and the [operational card at that commit](https://github.com/Creignificent/netsentinel/blob/89031676001a6680409ba5e4f16e3ad559b90404/docs/OPERATIONAL_CARD.md) exists (HTTP 200). Commit [`ff7ad98fd03bb61839e8b01c2e4fa5fdadda1a25`](https://github.com/Creignificent/netsentinel/commit/ff7ad98fd03bb61839e8b01c2e4fa5fdadda1a25) also exists (HTTP 200); it is the application-file commit the live site still serves. The security layer card was added in [`79f910f6e8019b55ea0c5560f70bb7b1cb6e35be`](https://github.com/CreigT/Creignificent-ai-agents-/commit/79f910f6e8019b55ea0c5560f70bb7b1cb6e35be) and last updated at [`4d6fc7049c27c2e961f9063591746af655819e50`](https://github.com/CreigT/Creignificent-ai-agents-/commit/4d6fc7049c27c2e961f9063591746af655819e50). Current governance `main` is [`829839c94fa04755cc45351ad4446e0e701a8ad1`](https://github.com/CreigT/Creignificent-ai-agents-/commit/829839c94fa04755cc45351ad4446e0e701a8ad1).
- Unauthenticated HTTP 200: [profile repo](https://github.com/CreigT/CreigT), [registry repo](https://github.com/CreigT/Creignificent-ai-agents-), [NetSentinel](https://github.com/Creignificent/netsentinel), [live site](https://netsentinel-five.vercel.app), [WardenAI](https://github.com/CreigT/WardenAi), [Cybersecurity Journey](https://github.com/CreigT/Cybersecurity-journey), and these files on `main` or the pinned commit: [OPERATIONAL_CARD.md](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/docs/OPERATIONAL_CARD.md), [CARD_GATE.md](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/docs/CARD_GATE.md), [SECURITY_LAYER_CARD.md](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/docs/SECURITY_LAYER_CARD.md) (this is the link added in Governance), [registry README](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/README.md), [AGENTS.md on main](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/AGENTS.md), [AGENTS.md at `829839c`](https://github.com/CreigT/Creignificent-ai-agents-/blob/829839c94fa04755cc45351ad4446e0e701a8ad1/AGENTS.md), [BUILD_STANDARDS.md](https://github.com/CreigT/Cybersecurity-journey/blob/main/docs/BUILD_STANDARDS.md), and the previous live profile README commit [`d996550e47962fa60b51c598163e08c1ae92bb29`](https://github.com/CreigT/CreigT/commit/d996550e47962fa60b51c598163e08c1ae92bb29). The same governance files and the NetSentinel card also returned HTTP 200 from `raw.githubusercontent.com`. The registry README heading `## VERIFY` is present, so the `#verify` anchor is valid. The security layer card heading `## 3. Approval flow` is present, so the `#3-approval-flow` anchor is valid.
- Unauthenticated HTTP 404: [CyberGuard AI](https://github.com/CreigT/cyberguard-ai), [God's Eye CyberOps](https://github.com/CreigT/gods-eye-view-cyberops), [Secure Stack AI](https://github.com/CreigT/secure-stack-ai-v1), [AgentPassport](https://github.com/CreigT/agentpassport), and [SNHU Python Labs](https://github.com/CreigT/SNHU-IT140-Python-Labs). Authenticated `gh api` confirms each of those five is a private, existing repository. WardenAI is public (`private=false`) and returned HTTP 200.
- The seven principles in this README are copied from section 2 of `docs/SECURITY_LAYER_CARD.md` at `4d6fc7049c27c2e961f9063591746af655819e50` (principle name and rule text, in that order). Existing row descriptions were carried forward from the previous live profile README (commit `d8e20a72fbfeedb5e2c46f248b3a640c88fff9de`) and were previously checked against each repository's own README. The NetSentinel description is taken from `AGENTS.md` at `829839c` (unchanged since `f2dd1b0`).
- The live profile README at [`d8e20a72fbfeedb5e2c46f248b3a640c88fff9de`](https://github.com/CreigT/CreigT/commit/d8e20a72fbfeedb5e2c46f248b3a640c88fff9de) already includes the access email Creignificent@gmail.com, supplied directly by Terrence.

**Not verified, or flagged**
- Those six repositories are now in the registry (#46–#51). This revision updates only the Governance count line and the Truth Test lines that cite the count; the featured table status column was left as [NOT IN REGISTRY] and is therefore stale. WardenAi's repository card is recorded in the registry as present but not matched to code. ScamShield remains WORKING with `CARD_MATCHES_CODE: no` and `DOWNGRADE_REVIEW`.
- The five private repository links will 404 for public visitors. They are kept and marked [PRIVATE] rather than dropped. The invitation to request access names Creignificent@gmail.com, supplied by Terrence on 29 November 2026 and present in the live README at `d8e20a7`.
- The profile README is already on `main` (previous live commit [`d996550e47962fa60b51c598163e08c1ae92bb29`](https://github.com/CreigT/CreigT/commit/d996550e47962fa60b51c598163e08c1ae92bb29)). This revision only updates the registry count line and the Truth Test lines that cite it. No tests, scanners, or VERIFY walkthroughs were re-run for the individual projects. The security layer card at `4d6fc70` still records all seven principles as currently partial; that status was not re-audited in this pass.
