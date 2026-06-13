# Appendix B — Analytic Codebook

_Final codebook produced after Pass 3. Reproduced from the published paper._

The codebook below is the final version produced after Pass 3. Codes are organized in three layers matching the analytic strategy: Pass 1 component codes identify individual artifacts named in the curriculum; Pass 2 mechanism codes group components by what they govern in the SDLC; Pass 3 construct codes interpret the mechanisms against the recent coding-agent literature. Each code lists its operational definition, the indicators that trigger it, exclusions that distinguish it from adjacent codes, and a representative anonymized evidence example. Pass 1 and Pass 2 codes also record their cross-pass mapping; Pass 3 codes record the literature streams against which the construct was interpreted. Provisional codes that lacked support across both documentary sources were dropped during constant-comparison revision and are not reproduced here.

## B.1 Pass 1 codes — component level

**P1.PLUGIN.** A named, installable orchestration bundle that groups skills, agents, hooks, and templates for a functional domain. Indicators: Curriculum sentence asserts the existence of an installable plugin; artifact inventory lists the plugin manifest; plugin name appears in repository conventions. Exclusions: Loose collections of files not packaged as a versioned installable artifact are coded P1.RAW_CONFIG, not P1.PLUGIN. Example evidence: Curriculum §3 names a domain-specific plugin and the artifact inventory lists its installable manifest entry. Maps to Pass 2: P2.PORTABILITY.

**P1.SKILL_CORE.** An eager-loaded behavioral skill statically provisioned into the agent's working context at session start. Indicators: Skill is marked as eager-loaded in front-matter; skill is referenced in session-start hook injection; skill is invoked without prior gateway routing. Exclusions: Skills loaded only after gateway routing are coded P1.SKILL_LIBRARY. Example evidence: Curriculum lists core discipline skills that load on every session and the inventory shows the corresponding session-start hook injection. Maps to Pass 2: P2.INTENT.

**P1.SKILL_GATEWAY.** A routing skill that, on first invocation in a session, decides which specialized library skills should subsequently be loaded. Indicators: Skill name appears as the entry point for a domain; skill front-matter declares routed library skills; intent matchers determine which library skill loads. Exclusions: Skills that perform task work directly rather than routing to other skills are coded P1.SKILL_LIBRARY or P1.SKILL_CORE. Example evidence: Curriculum describes intent-based router skills that load specialized library skills on demand. Maps to Pass 2: P2.INTENT.

**P1.SKILL_LIBRARY.** A specialized skill loaded by a gateway skill in response to a matched intent. Indicators: Skill is declared as routable from a gateway; skill is not eager-loaded; skill encodes domain-specific procedural memory. Exclusions: Skills that route to further skills are coded P1.SKILL_GATEWAY. Example evidence: Curriculum names library skills loaded on demand by domain gateways. Maps to Pass 2: P2.INTENT.

**P1.AGENT.** A named, role-specific agent definition with declared front-matter, allowed tools, and calling protocol. Indicators: Agent has named role and front-matter; orchestrator routes work to the agent by intent; agent's allowed-tool list is constrained. Exclusions: Generic conversational sessions without role-specific front-matter are coded P1.MAIN_LOOP, not P1.AGENT. Example evidence: Curriculum names developer, reviewer, tester, security, and design agents with bounded roles. Maps to Pass 2: P2.ROLE_ROUTING.

**P1.HOOK.** A registered lifecycle handler that fires at a defined event boundary and can block, redirect, audit, escalate, or annotate. Indicators: Hook event type is named; hook matcher pattern is defined; hook action is one of block / redirect / audit / escalate / annotate. Exclusions: Natural-language guidance embedded in skill front-matter without a registered handler is coded P1.SKILL_CORE. Example evidence: Curriculum lists PreToolUse, PostToolUse, Stop, SubagentStop, and PreCompact handlers across the agent loop. Maps to Pass 2: P2.RUNTIME.

**P1.ANTI_RAT_RULE.** A deterministic rule that converts a recurring agent rationalization pattern into a refuse-and-log action. Indicators: Rule names a recurring agent-message pattern; rule action is refuse-and-log; rule documents a prior incident as rationale. Exclusions: Generic 'best practice' guidance without a refuse-and-log action is coded P1.SKILL_CORE. Example evidence: Curriculum names anti-rationalization rules that block agent claims of test-skipping. Maps to Pass 2: P2.RUNTIME.

**P1.CI_GATE.** A continuous-integration check defined as part of the merge gate that runs after a candidate change is produced. Indicators: Gate is wired into the CI workflow; gate has a pass/fail criterion; gate fires before merge approval. Exclusions: Local pre-tool-use checks that fire before the agent edits code are coded P1.HOOK. Example evidence: Curriculum names lint, type-check, test coverage, secrets, and multi-model review gates. Maps to Pass 2: P2.HARDENING.

**P1.AUTONOMOUS_LOOP.** A scheduled or event-triggered agent invocation that runs outside the five SDLC stages and feeds learned controls back into the harness. Indicators: Loop is scheduled or event-triggered; loop scans for recurring miss classes; loop proposes new skills, hooks, or CI gates. Exclusions: One-off agent sessions that close after completing a task are not coded P1.AUTONOMOUS_LOOP. Example evidence: Curriculum describes periodic agents that scan CI failures and propose deterministic checks. Maps to Pass 2: P2.HARDENING.

**P1.LOCAL_CONTEXT.** A per-directory file that injects context into the agent's working set when work is conducted under that directory. Indicators: File is named in a directory-scoped convention; file is auto-loaded when the agent reads or edits under that directory; file encodes directory-local rules. Exclusions: Repository-wide context files are coded P1.SKILL_CORE. Example evidence: Curriculum names per-directory CLAUDE.md-style context files used to inject local rules. Maps to Pass 2: P2.INTENT.

## B.2 Pass 2 codes — architectural mechanism level

**P2.INTENT.** Behavioral intent is encoded before the agent acts, via named, reusable, allowed-tool-scoped bundles loaded into the working context. Component codes included: P1.SKILL_CORE, P1.SKILL_GATEWAY, P1.SKILL_LIBRARY, P1.LOCAL_CONTEXT. Example evidence: Curriculum describes a hierarchy of eager-loaded core skills and gateway-routed library skills. Maps to Pass 3: P3.LAYER1_INTENT.

**P2.RUNTIME.** Actions are blocked, redirected, audited, or delayed at lifecycle event boundaries through deterministic handlers external to the model. Component codes included: P1.HOOK, P1.ANTI_RAT_RULE. Example evidence: Curriculum lists hook registrations distributed across the tool-use, completion, and compaction events. Maps to Pass 3: P3.LAYER2_RUNTIME.

**P2.ROLE_ROUTING.** Work moves from a general assistant to domain-specific agents through orchestrator routing and agent-first enforcement. Component codes included: P1.AGENT. Example evidence: Curriculum routes implementation work to specialized developer / reviewer / tester / security / design agents. Maps to Pass 3: P3.LAYER3_ROLES.

**P2.ADVERSARIAL.** Independent review is introduced after local agent work, using multiple AI reviewers and deterministic PR checks applied to the same diff. Component codes included: P1.AGENT (reviewer roles), P1.CI_GATE (review workflows). Example evidence: Curriculum applies multiple commercial AI reviewers plus deterministic PR checks to each pull request. Maps to Pass 3: P3.LAYER4_ADVERSARIAL.

**P2.HARDENING.** Recurring review misses are converted into shell, Node, or CI checks that machine-enforce the corresponding rule on subsequent diffs. Component codes included: P1.CI_GATE, P1.AUTONOMOUS_LOOP, P1.ANTI_RAT_RULE. Example evidence: Curriculum describes a workflow in which classes of miss surfaced by reviewers become committed deterministic checks. Maps to Pass 3: P3.LAYER5_HARDENING.

**P2.PORTABILITY.** Controls are reused across repositories and tools via installable plugins, thin caller workflows, canonical rule generation, and model / IDE substitution. Component codes included: P1.PLUGIN. Example evidence: Curriculum describes installable plugins that bundle skills, hooks, and agents and are pinned by version or SHA in each repository. Maps to Pass 3: P3.LAYER6_PORTABILITY.

## B.3 Pass 3 codes — construct level

**P3.LAYER1_INTENT.** Behavioral intent layer of the discipline-as-architecture construct. Literature streams interpreted: Configuration and adoption studies of coding agents [3], [23], [20], [21], [22]; agent-framework engineering [24], [32], [25]. Case evidence: Eager core skills and gateway-routed library skills make desired agent behavior explicit before execution.

**P3.LAYER2_RUNTIME.** Runtime enforcement layer of the discipline-as-architecture construct. Literature streams interpreted: Setup, security, repair, and traceability studies that motivate moving constraints out of the model [14], [18], [19], [30]; policy-as-code traditions [27]. Case evidence: Lifecycle hooks block, redirect, audit, or escalate before unsafe tool calls execute.

**P3.LAYER3_ROLES.** Role routing layer of the discipline-as-architecture construct. Literature streams interpreted: Agentic framework architecture and multi-agent collaboration [24], [32]; SE 3.0 framing [31], [20]. Case evidence: Specialized agents create an internal separation of duties analogous to conventional SDLC governance.

**P3.LAYER4_ADVERSARIAL.** Adversarial review layer of the discipline-as-architecture construct. Literature streams interpreted: Adoption and interaction studies of pull-request review by coding agents [3], [21], [22]; self-evolving agents [33], [34], [35]. Case evidence: Multiple AI reviewers and deterministic PR checks expose defects missed by the local agent loop.

**P3.LAYER5_HARDENING.** Deterministic hardening layer of the discipline-as-architecture construct. Literature streams interpreted: Continuous delivery and CI governance [26]; secure SDLC frameworks [28]; agility-versus-discipline balance [29]. Case evidence: Recurring review misses become reusable shell, Node, and CI checks that prevent recurrence.

**P3.LAYER6_PORTABILITY.** Portability layer of the discipline-as-architecture construct. Literature streams interpreted: Configuration discipline in coding-agent projects [23]; agent-skills evaluation [25]. Case evidence: Installable plugins, thin caller workflows, and canonical rule generation enable governance reuse across repositories without dedicated platform staff.
