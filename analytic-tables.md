# Analytic Tables

_Reproduced from the published paper._


## Table I. Case-study evidence sources and analytic use.

| Evidence source | Description | Use in analysis |
| --- | --- | --- |
| Internal curriculum document | 68-page anonymized Agentic SDLC curriculum dated May 13, 2026 | Primary case narrative and framework reconstruction |
| Artifact inventory | Workflow files, hooks, agents, skills, plugin versions, and repository conventions named in the curriculum | Identification of architectural mechanisms |
| Pull request evidence | Anonymized PR evidence described in the curriculum | Illustration of CI review and deterministic hardening |
| Literature corpus | 31 PDFs from 2025-2026 agentic software engineering research | Background, construct alignment, and gap positioning |

## Table II. Analytic coding categories applied to the case artifact.

| Coding category | Indicators in the case artifact | Analytic construct |
| --- | --- | --- |
| Intent encoding | Skills, gateway skills, anti-rationalization tables, local context files | How desired behavior is made explicit before execution |
| Runtime enforcement | PreToolUse, PostToolUse, Stop, SubagentStop, and compaction gates | How actions are blocked, redirected, audited, or delayed |
| Delegated implementation | Specialized agents, role-specific frontmatter, agent-first enforcement | How work moves from a general assistant to domain roles |
| Adversarial review | Multiple AI reviewers and deterministic PR checks applied to the same diff | How independent review is introduced after local agent work |
| Hardening loop | Recurring review misses converted into shell, Node, or CI checks | How probabilistic misses become deterministic safeguards |
| Portability | Plugins, thin caller workflows, canonical rule generation, model/IDE substitution | How controls are reused across repositories and tools |

## Table III. Five-stage SDLC map derived from the case curriculum.

| SDLC stage | Case mechanisms | Governance objective |
| --- | --- | --- |
| Plan | Goal-focusing skills, research skills, per-directory context files, triage, /feature phases 1-6 | Clarify intent, classify work size, and determine how much orchestration is required |
| Code | Gateway skills, specialized developer agents, agent-first enforcement, architecture and implementation phases | Prevent undifferentiated main-loop editing and route work to domain agents |
| Local review | PreToolUse blocks, PostToolUse tracking, Stop audits, feedback-loop hooks, compaction gates | Stop unsafe actions early and require evidence before completion claims settle |
| CI / PR review | Multi-model AI review, drift detection, coverage comments, secrets scanning, deterministic CI lints | Challenge the local result with independent reviewers and machine-checkable gates |
| Deploy and loops | Production validation, smoke tests, autonomous test generation, documentation drift loops | Keep agentic work inside conventional release controls and feed new misses back into the harness |

## Table IV. Discipline-as-architecture layers observed in the case framework.

| Layer | Mechanism in the case | Governance function |
| --- | --- | --- |
| Behavioral intent | Skills, gateway skills, local context files, and anti-rationalization language | Make desired agent behavior explicit before work begins |
| Runtime enforcement | Lifecycle hooks across tool-use and completion events | Block, redirect, or audit unsafe actions before they proceed |
| Role routing | Specialized software-engineering agents and agent-first enforcement | Move implementation from a general assistant to domain-specific agents |
| Adversarial review | Parallel AI PR reviewers and automated review workflows | Expose defects missed by the local agent loop |
| Deterministic hardening | Shell, Node, and CI lints for recurring miss-classes | Turn repeated failures into permanent controls |

## Table V. Hook lifecycle taxonomy reconstructed from the case curriculum.

| Lifecycle point | Observed controls | Governance effect |
| --- | --- | --- |
| UserPromptSubmit | Session reminders, skill injection, time-pressure reminders | Shapes context before the next agent response |
| PreToolUse | Agent-first enforcement, TDD enforcement, code-discipline enforcement, wrapper enforcement | Blocks or redirects unsafe edits and tool calls before execution |
| PostToolUse | Modification tracking and receipt collection | Creates evidence for later completion audits |
| SubagentStop | Subagent completion checks and captured results | Prevents premature handoff from delegated agents |
| Stop | Feedback-loop stop hooks, quality gates, skill-invocation audits, escalation advisor | Challenges completion claims and can trigger review/test loops |
| PreCompact | Context handoff and compaction gates | Prevents long sessions from degrading due to context pressure |

## Table VI. Adversarial PR review and hardening pattern observed in the case.

| PR review layer | Case implementation | Risk addressed |
| --- | --- | --- |
| AI reviewer diversity | Claude, Codex, Gemini, and CodeRabbit review the same pull request | Reduces dependence on one model family or one reviewer prompt |
| Thin caller workflow | Each repository calls centralized reusable workflows pinned to a version/SHA | Prevents duplicated reviewer logic and concentrates hardening behind maintainable controls |
| Prompt-injection defense | Reusable workflow treats PR content, diffs, files, and repository instructions as untrusted input | Limits malicious or accidental instructions embedded in code review context |
| Read-only execution | Reviewer workflows run with read-only or reduced-permission strategies | Prevents reviewer agents from mutating code or reading secrets unnecessarily |
| Deterministic follow-up | Recurring review misses become shell scripts, Node checks, or CI gates | Makes repeated defect classes machine-enforceable |

## Table VII. Summary of findings and implications.

| Finding | Case evidence pattern | Implication for small teams |
| --- | --- | --- |
| Layered harness | Skills, hooks, agents, PR review, and CI operate together | Governance should be designed as a system, not as a prompt template |
| Portable process memory | Core and gateway skills route procedural knowledge just in time | Teams can standardize practice without loading every instruction into every session |
| Operational hooks | Runtime hooks block, redirect, audit, or escalate actions | Some agent mistakes can be prevented before they become code changes |
| Separation of duties | Developers, reviewers, testers, and security agents are distinct roles | Small teams can approximate review independence without large headcount |
| Hardening loop | Recurring review misses become deterministic lints and gates | Agent failures can become reusable organizational learning |
| Portable governance | Plugins, canonical config, and thin workflows reduce drift | Governance can survive tool, model, or IDE substitution |

## Table I-A. Order-of-magnitude summary of the artifact inventory (anonymized). Installable plugins: single-digit, covering distinct functional domains. Named skills (eager-loaded core skills plus gateway-routed library skills): tens. Gateway skills: single-digit, organized as domain-level routers. Specialized agents: tens, including developer, reviewer, tester, security, and design roles. Registered lifecycle hooks: tens, distributed across roughly eight to ten lifecycle event types. Continuous-integration gate definitions: single-digit to low-tens, covering lint, type-check, test, coverage, secrets, and multi-model review. SDLC stages: five (Plan, Code, Local Review, CI/PR Review, Deploy) plus autonomous loops.
