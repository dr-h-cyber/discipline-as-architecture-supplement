# Appendix A — Sanitized Illustrative Configuration

_Reproduced from the published paper. All identifiers are illustrative; none are the case organization's actual configurations._

To support readers who cannot inspect the case organization's private repositories, this appendix presents a sanitized illustrative configuration that mirrors the structure of the discipline-as-architecture harness without reproducing the case organization's actual code, plugin names, or proprietary policies. All identifiers below are illustrative.

A.1 Skill Front-Matter Template. Each skill is a Markdown file with front-matter declaring its activation trigger, allowed tools, and calling agents:

--- name: enforcing-evidence-before-completion description: Use before any "done" claim. Forces tool-result quote. allowed-tools: [Read, Grep, Bash] called-by: [reviewer-agent, tester-agent] --- When invoked, the agent MUST quote the exact tool output that evidences the completion claim. If no such output exists, the agent MUST run the verifying tool now and capture its result.

A.2 PreToolUse Hook Template. A hook intercepts a tool call before execution and can block, redirect, or annotate it. The illustrative JSON below corresponds to the structure described in the case curriculum:

{ "event": "PreToolUse", "matcher": { "tool": "Bash", "command_regex": "^(rm -rf|sudo)" }, "action": "block", "message": "Destructive shell call requires explicit human approval. Re-route through approved deletion skill." }

A.3 Anti-Rationalization Rule. The harness defines a small library of anti-rationalization rules that turn recurring agent mistakes into deterministic checks:

rule: no-skip-failing-tests; trigger: agent_message contains "skip this test for now"; action: refuse + log; rationale: prior incidents showed transient-fail rationalizations preceded merged regressions in two pull requests.

A.4 CI Gate Excerpt. The CI workflow is a thin caller that runs deterministic checks once an agent claims completion: lint --fail-on-warnings; type-check; tests --coverage=80; security-scan --severity high; adversarial-pr-review --models 3.

These four artifacts illustrate the four control surfaces that recur throughout the case framework: skill front-matter for intent, hooks for runtime enforcement, anti-rationalization rules for miss-class hardening, and CI gates for adversarial review. None of the snippets above are the case organization's actual configurations; they are presented at the structural level required for readers to evaluate replicability.
