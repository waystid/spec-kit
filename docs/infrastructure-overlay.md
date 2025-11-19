# Infrastructure Overlay Documentation

## Purpose

This document describes the infrastructure-specific enhancements layered on top of GitHub's SpecKit framework for homelab infrastructure-as-code workflows.

## Homelab Architecture Context

### Infrastructure Components

**Network Equipment**:
- Unifi Dream Machine (UDM) - 192.168.1.1
- VLANs: 1, 4, 40, 1000-1002, 1010
- 10Gb networking on eth10

**Compute Nodes**:
- Proxmox Asgard (192.168.1.140) - Production VMs
- Proxmox Valhalla (192.168.1.150) - Development/staging VMs

**Storage Servers**:
- TrueNAS Stratus (192.168.1.18 / 10.10.0.135) - Production
- TrueNAS Lakitu (192.168.1.129) - Testing

**Docker VMs** (TMNT Theme):
- Production: splinter, leonardo, raphael, shredder, oracle, etc.
- Development: splinter-dev, shredder-dev, leonardo-dev

**Key Services**:
- HashiCorp Vault on Splinter (192.168.4.10:8300)
- Gitea on Splinter (192.168.4.10:3000)
- PostgreSQL, Redis, Grafana, Prometheus

### Specialized Agents

**@agent-claire (homelab-infrastructure-operator)**:
- Model: Opus (complex reasoning)
- Scope: All infrastructure operations
- Access: SSH to all hosts, Vault via Aegis, Cloudflare via Nimbus
- Authority: Full operational authority with escalation for destructive ops

**@agent-aegis (HashiCorp Vault manager)**:
- Model: Sonnet
- Scope: Secret lifecycle, policy management
- Access: Vault CLI via docker exec on Splinter

**@agent-nimbus (Cloudflare infrastructure manager)**:
- Model: Sonnet
- Scope: DNS, SSL/TLS, WAF, API tokens
- Access: Cloudflare API

**@agent-merlin (GitHub and SpecKit workflow manager)**:
- Model: Sonnet
- Scope: Git operations, documentation, context handoff
- Access: GitHub CLI, git operations

## Infrastructure Enhancements to SpecKit

### 1. Compliance Checking (analyze.md)

**Problem**: SpecKit baseline doesn't validate infrastructure changes against capacity, network conflicts, or security policies.

**Solution**: Added Step 7 infrastructure compliance check:
- Detects infrastructure projects (keywords: Terraform, Proxmox, Docker, etc.)
- Delegates to Claire for:
  - Resource capacity validation (CPU, RAM, storage)
  - Secret management verification (Vault-only)
  - Network conflict detection (VLAN, IP, firewall rules)
  - Risk assessment and rollback planning
- Generates: `attachments/infrastructure-compliance.md`
- Outputs: APPROVED, NEEDS_APPROVAL, BLOCKED

**Impact**: Prevents overprovisioning, network collisions, and insecure secret handling.

### 2. Agent Task Assignment (analyze.md)

**Problem**: SpecKit doesn't route tasks to specialized agents with infrastructure access.

**Solution**: Added Step 7b agent task audit:
- Analyzes each task in tasks.md
- Assigns appropriate agent(s): Claire, Aegis, Nimbus, Merlin
- Tags tasks with `[@agent-name]`
- Documents coordination for multi-agent tasks
- Generates: `attachments/agent-task-assignments.md`

**Impact**:
- Automates task routing during `/speckit.implement`
- Ensures SSH/Vault/API tasks go to agents with access
- Reduces manual planning overhead

### 3. Constitution Enforcement (analyze.md)

**Problem**: SpecKit baseline constitution support is generic.

**Solution**: Enhanced constitution alignment with infrastructure rules:
- Loads `.specify/memory/constitution.md`
- Validates MUST principles (Agent-Delegated Operations, Vault secrets, etc.)
- CRITICAL severity for violations
- Blocks implementation until resolved

**Examples**:
- ❌ SSH commands in tasks → CRITICAL (must delegate to Claire)
- ❌ Hardcoded secrets → CRITICAL (must use Vault)
- ❌ Production VM changes without staging → CRITICAL (violates migration strategy)

**Impact**: Enforces project governance automatically.

### 4. Evidence Requirements

**Problem**: SpecKit doesn't mandate proof of infrastructure changes.

**Solution**:
- Compliance report: `attachments/infrastructure-compliance.md`
- Agent assignments: `attachments/agent-task-assignments.md`
- Future: Before/after state captures, screenshot requirements

**Impact**: Audit trail for all infrastructure operations.

## Future Enhancements

### specify.md
- Infrastructure template sections (network, VLANs, resource allocation)
- Evidence collection plan
- Staging environment specification

### plan.md
- Deployment risk assessment template
- Rollback procedure requirements
- Resource allocation tables (Proxmox, TrueNAS)

### implement.md
- Auto-delegate SSH/API tasks to Claire
- Enforce attachment uploads
- State capture requirements

### tasks.md
- Agent assignment hints
- Infrastructure dependency tracking
- Evidence artifact checklist per task

## Testing Strategy

**Staging Environment**:
- Valhalla node (splinter-dev, shredder-dev, leonardo-dev VMs)
- Lakitu TrueNAS
- Non-production VLANs

**Validation**:
1. Deploy customized commands to infrastructure-as-code
2. Run `/speckit.analyze` on test feature
3. Verify compliance report generated
4. Verify agent assignments accurate
5. Test agent delegation workflow
6. Validate constitution enforcement

**Rollback**:
- Git tags for stable versions
- Revert to baseline commands if needed
- Document issues in sync-log.md

## Maintenance

**Review Cadence**: Quarterly
**Update Triggers**:
- New infrastructure components added
- Agent capabilities change
- Constitution amendments
- SpecKit upstream improvements

**Documentation Updates**:
- This file when enhancements added
- customizations.md when commands modified
- sync-log.md when upstream merged
- infrastructure-as-code/CLAUDE.md for user-facing changes
