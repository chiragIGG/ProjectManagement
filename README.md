# ProjectManagement

Central hub for managing **projects**, **incidents**, and **decisions** across the team.

---

## Structure

| Folder | Purpose | Naming |
|--------|---------|--------|
| `projects/` | Feature projects & initiatives | `projects/<kebab-case-name>/` |
| `incidents/` | Production incident reports | `incidents/YYYY-MM-DD-<short-description>.md` |
| `decisions/` | Architectural & business decision records (ADR) | `decisions/NNN-<short-description>.md` |

---

## Branching Strategy

We use **branch-per-change with PR review**.

### Rules

1. **`main` is protected** — no direct pushes
2. Every change goes through a **pull request**
3. PRs require **at least 1 approval** from another manager before merge
4. Delete branch after merge

### Branch Naming

```
<type>/<short-name>
```

| Type | Example | Use When |
|------|---------|----------|
| `project/` | `project/powerapi-pricing` | Adding or updating a project |
| `incident/` | `incident/api-outage-mar12` | Documenting an incident |
| `decision/` | `decision/credit-expiry-policy` | Proposing or recording a decision |

### Workflow

```
1. git checkout -b project/my-feature
2. Make your changes
3. git push -u origin project/my-feature
4. Open PR → assign a reviewer
5. Reviewer approves → merge to main
```

---

## How to Add Things

### New Project
```bash
mkdir projects/my-project
# Add README.md (use projects template as guide)
# Add supporting docs
```

### New Incident
```bash
cp incidents/TEMPLATE.md incidents/YYYY-MM-DD-short-description.md
# Fill in the template
```

### New Decision
```bash
# Find the next number: ls decisions/
cp decisions/TEMPLATE.md decisions/NNN-short-description.md
# Fill in the template
```

---

## Managers

Changes to this repo are managed collaboratively. All PRs need review from at least one other manager before merging.
