# SpecKit Infrastructure Customizations

**Repository**: waystid/spec-kit (fork of github/spec-kit)
**Branch**: custom-prompts
**Baseline Version**: github/spec-kit @ main (forked 2025-11-18)
**Purpose**: Infrastructure-aware prompts for homelab IaC workflows

## Overview

This branch contains customized SpecKit slash command prompts tailored for infrastructure-as-code development in a homelab environment. The customizations add:

- **Agent delegation** for infrastructure operations (Claire, Aegis, Nimbus, Merlin)
- **Infrastructure compliance checks** (Vault, Proxmox, TrueNAS validation)
- **Evidence collection requirements** for all infrastructure changes
- **Constitution enforcement** (project-specific governance rules)

## Directory Structure

```
spec-kit/
├── custom-commands/          # Infrastructure-aware slash commands
│   ├── analyze.md           # ✅ CUSTOMIZED - Agent delegation & compliance
│   ├── checklist.md         # Baseline (future enhancement planned)
│   ├── clarify.md           # Baseline
│   ├── constitution.md      # Baseline
│   ├── implement.md         # Baseline (future enhancement planned)
│   ├── plan.md              # Baseline (future enhancement planned)
│   ├── specify.md           # Baseline (future enhancement planned)
│   ├── tasks.md             # Baseline (future enhancement planned)
│   └── taskstoissues.md     # Baseline
├── custom-templates/         # Future: Modified spec/plan/task templates
├── docs/
│   ├── customizations.md    # This file - customization documentation
│   ├── sync-log.md          # Upstream merge history
│   └── infrastructure-overlay.md  # Homelab-specific enhancements
└── templates/               # Original SpecKit templates (preserved)
```

## Customized Commands

### analyze.md (speckit.analyze)

**Status**: ✅ Fully customized for infrastructure workflows

**Key enhancements**:

1. **Infrastructure Project Detection** (Step 7):
   - Detects Terraform, Proxmox, Docker, Kubernetes keywords
   - Auto-delegates to Claire (homelab-infrastructure-operator) agent
   - Generates compliance report: `attachments/infrastructure-compliance.md`

2. **Specialized Agent Task Assignment** (Step 7b):
   - Audits task list and assigns agents:
     - `@agent-claire` - SSH, VM management, service deployment
     - `@agent-aegis` - Vault secret operations
     - `@agent-nimbus` - Cloudflare DNS/SSL
     - `@agent-merlin` - Git operations, documentation
   - Generates: `attachments/agent-task-assignments.md`

3. **Compliance Checks**:
   - Resource allocation vs. homelab capacity
   - Secret management (all credentials in Vault)
   - Network configuration conflicts (VLANs, IPs, firewall)
   - Deployment risk assessment
   - Staging/rollback strategy validation

4. **Constitution Enforcement**:
   - Validates against `.specify/memory/constitution.md`
   - CRITICAL severity for MUST principle violations
   - User approval requirements for prohibited actions

**Usage impact**:
- Infrastructure projects MUST pass compliance before `/speckit.implement`
- Task routing automated via agent assignments
- Evidence requirements enforced upfront

**Diff from baseline**: +120 lines of infrastructure logic

## Planned Future Customizations

### specify.md (speckit.specify)
- Add infrastructure-specific sections (network, VLANs, storage)
- Require evidence collection plan upfront
- Mandate staging environment specification

### plan.md (speckit.plan)
- Include deployment risk assessment template
- Require rollback procedures section
- Specify Proxmox/TrueNAS resource allocation

### implement.md (speckit.implement)
- Auto-delegate SSH/API tasks to Claire
- Enforce attachment uploads for infrastructure changes
- Require before/after state captures

### tasks.md (speckit.tasks)
- Add agent assignment hints
- Include dependency tracking for infrastructure order
- Mandate evidence artifacts per task

## Integration with infrastructure-as-code

The customized commands are deployed to the infrastructure-as-code repository via:

**Method**: Periodic sync script
**Script**: `infrastructure-as-code/.specify/scripts/bash/sync-speckit-commands.sh`
**Target**: `infrastructure-as-code/.claude/commands/speckit.*.md`

**Sync workflow**:
1. Edit prompts in `spec-kit/custom-commands/`
2. Commit to `custom-prompts` branch
3. Run sync script from infrastructure-as-code repo
4. Test slash commands in Claude Code
5. Tag stable versions: `git tag custom-v1.1`

## Upstream Sync Strategy

**Frequency**: Monthly or on major SpecKit releases

**Process**:
1. Fetch upstream: `git fetch upstream`
2. Review changes: `git log custom-prompts..upstream/main -- templates/commands/`
3. Create sync branch: `git checkout -b sync-YYYY-MM-DD`
4. Merge: `git merge upstream/main` (prefer custom on conflicts)
5. Test thoroughly
6. Merge to custom-prompts
7. Document in `docs/sync-log.md`
8. Tag: `git tag custom-v1.x`

**Conflict resolution priority**:
1. Keep infrastructure-specific enhancements
2. Merge upstream bug fixes and improvements
3. Update documentation for merged changes
4. Retest agent delegation workflows

## Version History

| Version | Date | Changes |
|---------|------|---------|
| custom-baseline-v1.0 | 2025-11-18 | Initial fork with analyze.md customizations |

## Maintenance

**Owner**: waystid (infrastructure-as-code maintainer)
**Review cadence**: Quarterly
**Upstream monitoring**: Watch github/spec-kit releases
**Testing**: All changes validated in staging before production deployment

## References

- **Upstream**: https://github.com/github/spec-kit
- **Fork**: https://github.com/waystid/spec-kit
- **Constitution**: `infrastructure-as-code/.specify/memory/constitution.md`
- **Agent docs**: `infrastructure-as-code/.claude/agents/*.md`
