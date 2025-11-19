---
description: Perform a non-destructive cross-artifact consistency and quality analysis across spec.md, plan.md, and tasks.md after task generation.
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Goal

Identify inconsistencies, duplications, ambiguities, and underspecified items across the three core artifacts (`spec.md`, `plan.md`, `tasks.md`) before implementation. This command MUST run only after `/speckit.tasks` has successfully produced a complete `tasks.md`.

## Operating Constraints

**STRICTLY READ-ONLY**: Do **not** modify any files. Output a structured analysis report. Offer an optional remediation plan (user must explicitly approve before any follow-up editing commands would be invoked manually).

**Constitution Authority**: The project constitution (`.specify/memory/constitution.md`) is **non-negotiable** within this analysis scope. Constitution conflicts are automatically CRITICAL and require adjustment of the spec, plan, or tasks—not dilution, reinterpretation, or silent ignoring of the principle. If a principle itself needs to change, that must occur in a separate, explicit constitution update outside `/speckit.analyze`.

## Execution Steps

### 1. Initialize Analysis Context

Run `.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks` once from repo root and parse JSON for FEATURE_DIR and AVAILABLE_DOCS. Derive absolute paths:

- SPEC = FEATURE_DIR/spec.md
- PLAN = FEATURE_DIR/plan.md
- TASKS = FEATURE_DIR/tasks.md

Abort with an error message if any required file is missing (instruct the user to run missing prerequisite command).
For single quotes in args like "I'm Groot", use escape syntax: e.g 'I'\''m Groot' (or double-quote if possible: "I'm Groot").

### 2. Load Artifacts (Progressive Disclosure)

Load only the minimal necessary context from each artifact:

**From spec.md:**

- Overview/Context
- Functional Requirements
- Non-Functional Requirements
- User Stories
- Edge Cases (if present)

**From plan.md:**

- Architecture/stack choices
- Data Model references
- Phases
- Technical constraints

**From tasks.md:**

- Task IDs
- Descriptions
- Phase grouping
- Parallel markers [P]
- Referenced file paths

**From constitution:**

- Load `.specify/memory/constitution.md` for principle validation

### 3. Build Semantic Models

Create internal representations (do not include raw artifacts in output):

- **Requirements inventory**: Each functional + non-functional requirement with a stable key (derive slug based on imperative phrase; e.g., "User can upload file" → `user-can-upload-file`)
- **User story/action inventory**: Discrete user actions with acceptance criteria
- **Task coverage mapping**: Map each task to one or more requirements or stories (inference by keyword / explicit reference patterns like IDs or key phrases)
- **Constitution rule set**: Extract principle names and MUST/SHOULD normative statements

### 4. Detection Passes (Token-Efficient Analysis)

Focus on high-signal findings. Limit to 50 findings total; aggregate remainder in overflow summary.

#### A. Duplication Detection

- Identify near-duplicate requirements
- Mark lower-quality phrasing for consolidation

#### B. Ambiguity Detection

- Flag vague adjectives (fast, scalable, secure, intuitive, robust) lacking measurable criteria
- Flag unresolved placeholders (TODO, TKTK, ???, `<placeholder>`, etc.)

#### C. Underspecification

- Requirements with verbs but missing object or measurable outcome
- User stories missing acceptance criteria alignment
- Tasks referencing files or components not defined in spec/plan

#### D. Constitution Alignment

- Any requirement or plan element conflicting with a MUST principle
- Missing mandated sections or quality gates from constitution

#### E. Coverage Gaps

- Requirements with zero associated tasks
- Tasks with no mapped requirement/story
- Non-functional requirements not reflected in tasks (e.g., performance, security)

#### F. Inconsistency

- Terminology drift (same concept named differently across files)
- Data entities referenced in plan but absent in spec (or vice versa)
- Task ordering contradictions (e.g., integration tasks before foundational setup tasks without dependency note)
- Conflicting requirements (e.g., one requires Next.js while other specifies Vue)

### 5. Severity Assignment

Use this heuristic to prioritize findings:

- **CRITICAL**: Violates constitution MUST, missing core spec artifact, or requirement with zero coverage that blocks baseline functionality
- **HIGH**: Duplicate or conflicting requirement, ambiguous security/performance attribute, untestable acceptance criterion
- **MEDIUM**: Terminology drift, missing non-functional task coverage, underspecified edge case
- **LOW**: Style/wording improvements, minor redundancy not affecting execution order

### 6. Produce Compact Analysis Report

Output a Markdown report (no file writes) with the following structure:

## Specification Analysis Report

| ID | Category | Severity | Location(s) | Summary | Recommendation |
|----|----------|----------|-------------|---------|----------------|
| A1 | Duplication | HIGH | spec.md:L120-134 | Two similar requirements ... | Merge phrasing; keep clearer version |

(Add one row per finding; generate stable IDs prefixed by category initial.)

**Coverage Summary Table:**

| Requirement Key | Has Task? | Task IDs | Notes |
|-----------------|-----------|----------|-------|

**Constitution Alignment Issues:** (if any)

**Unmapped Tasks:** (if any)

**Metrics:**

- Total Requirements
- Total Tasks
- Coverage % (requirements with >=1 task)
- Ambiguity Count
- Duplication Count
- Critical Issues Count

### 7. **Infrastructure Compliance Check (if infrastructure project)**

After completing the analysis, detect if this is an infrastructure project by checking for keywords in spec/plan: "Terraform", "Proxmox", "Docker", "Kubernetes", "cloud-init", "infrastructure", "VM", "container", "deployment", "networking", "storage"

**If infrastructure project detected, you MUST delegate to Claire (homelab-infrastructure-operator agent)** using the Task tool:

```
Task tool parameters:
- subagent_type: "homelab-infrastructure-operator"
- description: "Infrastructure compliance review"
- prompt: "Perform an infrastructure compliance review for the feature at [FEATURE_DIR]:

1. Verify all infrastructure changes comply with the project constitution at .specify/memory/constitution.md
2. Check resource allocation against current homelab capacity (Proxmox nodes, storage, network)
3. Validate secret management approach (all credentials in Vault, no hardcoded secrets)
4. Review network configuration for conflicts with existing VLANs, IPs, firewall rules
5. Assess deployment risk and recommend staging/rollback strategies
6. Identify any infrastructure changes that require user approval before implementation

Generate a compliance report at [FEATURE_DIR]/attachments/infrastructure-compliance.md with findings categorized as: APPROVED, NEEDS_APPROVAL, BLOCKED"
```

**IMPORTANT**: Do NOT attempt infrastructure verification yourself. Claire has exclusive access to:
- SSH to all homelab systems (Proxmox, TrueNAS, VMs)
- HashiCorp Vault (via Aegis sub-agent)
- Cloudflare API (via Nimbus sub-agent)
- Current infrastructure state verification

Wait for Claire's completion and include compliance summary in the analysis report.

### 7b. **Specialized Agent Task Assignment (if infrastructure project)**

**After infrastructure compliance check completes**, delegate task analysis and agent assignment to Claire:

```
Task tool parameters:
- subagent_type: "homelab-infrastructure-operator"
- description: "Task list audit and agent assignment"
- prompt: "Audit the task list at [FEATURE_DIR]/tasks.md and assign specialized agents to each task:

## Available Specialized Agents

1. **@agent-claire (homelab-infrastructure-operator)**:
   - SSH access to all VMs and infrastructure
   - VM management, configuration changes
   - Service deployment and orchestration
   - Infrastructure state verification

2. **@agent-aegis (HashiCorp Vault manager)**:
   - Vault secret retrieval and storage
   - Vault policy management
   - Token management within Vault
   - Secret rotation and lifecycle

3. **@agent-nimbus (Cloudflare infrastructure manager)**:
   - Cloudflare API operations
   - DNS record management
   - SSL/TLS configuration
   - API token creation and validation
   - Zone configuration

4. **@agent-merlin (GitHub and SpecKit workflow manager)**:
   - Git operations
   - Documentation updates
   - Branch management
   - SpecKit workflow coordination

## Your Task

For each task in tasks.md:

1. Analyze what operations are required
2. Assign appropriate agent(s) using tag format: [@agent-name]
3. For tasks requiring multiple agents, list all with coordination notes
4. Provide brief rationale for each assignment
5. Identify dependencies between tasks

## Output

Create a comprehensive agent assignment document at:
[FEATURE_DIR]/attachments/agent-task-assignments.md

Include:
- Task ID and description
- Assigned agent(s) with tags
- Rationale for assignment
- Task dependencies
- Coordination notes for multi-agent tasks
- Summary metrics (tasks per agent, critical path, etc.)

Format for easy reference during implementation."
```

Wait for Claire's completion. The agent assignment document will be used during `/speckit.implement` to route tasks to the correct specialized agents.

### 8. Provide Next Actions

At end of report, output a concise Next Actions block:

- If infrastructure compliance check was performed: Include compliance status (APPROVED/NEEDS_APPROVAL/BLOCKED)
- If agent task assignments were generated: Reference the agent-task-assignments.md document location
- If CRITICAL issues exist OR compliance BLOCKED: Recommend resolving before `/speckit.implement`
- If only LOW/MEDIUM AND compliance APPROVED: User may proceed, but provide improvement suggestions
- If compliance NEEDS_APPROVAL: List specific items requiring user sign-off
- Provide explicit command suggestions: e.g., "Run /speckit.specify with refinement", "Run /speckit.plan to adjust architecture", "Manually edit tasks.md to add coverage for 'performance-metrics'"
- If agent assignments complete: Note that `/speckit.implement` can now route tasks to specialized agents automatically

### 9. Offer Remediation

Ask the user: "Would you like me to suggest concrete remediation edits for the top N issues?" (Do NOT apply them automatically.)

## Operating Principles

### Context Efficiency

- **Minimal high-signal tokens**: Focus on actionable findings, not exhaustive documentation
- **Progressive disclosure**: Load artifacts incrementally; don't dump all content into analysis
- **Token-efficient output**: Limit findings table to 50 rows; summarize overflow
- **Deterministic results**: Rerunning without changes should produce consistent IDs and counts

### Analysis Guidelines

- **NEVER modify files** (this is read-only analysis)
- **NEVER hallucinate missing sections** (if absent, report them accurately)
- **Prioritize constitution violations** (these are always CRITICAL)
- **Use examples over exhaustive rules** (cite specific instances, not generic patterns)
- **Report zero issues gracefully** (emit success report with coverage statistics)

## Context

$ARGUMENTS
