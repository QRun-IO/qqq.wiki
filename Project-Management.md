# Project Management

All QQQ ecosystem work is tracked in [GitHub Project #12](https://github.com/orgs/QRun-IO/projects/12). This page documents the project structure, workflow, and conventions.

## Quick Links

- [GitHub Project #12](https://github.com/orgs/QRun-IO/projects/12)
- [QQQ Issues](https://github.com/QRun-IO/qqq/issues)
- [Multi-Repo Workflow](Multi-Repo-Workflow)
- [Bug Process](Bug-Process)

## Project Structure

### Columns

| Column | Purpose | Entry Criteria | Exit Criteria |
|--------|---------|----------------|---------------|
| **Backlog** | Triaged, ready for work | Issue triaged and prioritized | Assigned and started |
| **In Progress** | Actively being worked | Developer assigned | PR submitted |
| **In Review** | PR awaiting review | PR opened | PR approved |
| **Done** | Merged to develop | PR merged | Included in release |
| **Released** | Shipped to production | Release tagged | N/A |

### Views

- **All Issues** - Complete view of all tracked work
- **By Milestone** - Grouped by quarterly milestone
- **By Repository** - Grouped by source repository
- **My Issues** - Filtered to current user

## Milestones

Quarterly milestones track release planning:

| Milestone | Period | Theme | Planning Epic |
|-----------|--------|-------|---------------|
| Q1 2026 | Jan-Mar 2026 | Foundation | [#284](https://github.com/QRun-IO/qqq/issues/284) |
| Q2 2026 | Apr-Jun 2026 | QBit Ecosystem | [#285](https://github.com/QRun-IO/qqq/issues/285) |
| Q3 2026 | Jul-Sep 2026 | Developer Experience | [#286](https://github.com/QRun-IO/qqq/issues/286) |
| Q4 2026 | Oct-Dec 2026 | Enterprise Ready | [#287](https://github.com/QRun-IO/qqq/issues/287) |

### Milestone Workflow

1. **Planning** - Create epic issue with goals and deliverables
2. **Scoping** - Break epic into trackable issues
3. **Execution** - Work issues through the board
4. **Review** - End-of-quarter retrospective
5. **Release** - Tag releases, close milestone

## Labels

### Standard Labels

| Label | Color | Purpose |
|-------|-------|---------|
| `bug` | red | Bug reports |
| `enhancement` | blue | Feature requests |
| `documentation` | purple | Documentation updates |
| `security` | orange | Security issues |
| `question` | pink | Questions/discussions |

### Priority Labels

| Label | Response Time | Resolution Target |
|-------|---------------|-------------------|
| `priority:p1` | Same day | 1-2 business days |
| `priority:p2` | 1 business day | 1 week |
| `priority:p3` | 3 business days | Next release |
| `priority:p4` | Best effort | Future release |

### Severity Labels (Bugs)

| Label | Definition |
|-------|------------|
| `severity:critical` | System unusable, data loss |
| `severity:high` | Major functionality broken |
| `severity:medium` | Functionality impaired |
| `severity:low` | Minor/cosmetic issue |

### Workflow Labels

| Label | Purpose |
|-------|---------|
| `needs-triage` | Awaiting initial review |
| `needs-info` | Waiting for more details |
| `multi-repo` | Spans multiple repositories |
| `breaking-change` | API breaking change |
| `good first issue` | Suitable for new contributors |

## Issue Templates

### Bug Report

```markdown
## Summary
Brief description of the bug

## Environment
- QQQ Version:
- Java Version:
- OS:

## Steps to Reproduce
1.
2.
3.

## Expected vs Actual
- Expected:
- Actual:
```

### Feature Request

```markdown
## Summary
Brief description of the feature

## Use Case
Why is this feature needed?

## Proposed Solution
How should this work?

## Alternatives Considered
What other approaches were considered?
```

### Epic

```markdown
## Theme
One-line description of the epic theme

## Goals
- [ ] Goal 1
- [ ] Goal 2

## Key Deliverables
| Component | Version | Features |
|-----------|---------|----------|

## Timeline
- Start:
- End:

## Sub-Issues
<!-- Link issues here -->
```

## Workflow

### Issue Lifecycle

```
Created → Triaged → Backlog → In Progress → In Review → Done → Released
```

### Triage Process

Daily triage of new issues:

1. **Validate** - Confirm issue is actionable
2. **Classify** - Apply appropriate labels
3. **Prioritize** - Set priority level
4. **Assign** - Assign to milestone (if known)
5. **Add to Project** - Add to Project #12

### PR Workflow

1. **Create PR** - Reference issue number
2. **Request Review** - Assign reviewers
3. **Address Feedback** - Respond to comments
4. **Merge** - Squash and merge to develop
5. **Close Issue** - Auto-closes linked issues

## Automation

### Auto-labeling

Issues are auto-labeled based on:
- File paths changed (module labels)
- Keywords in title (bug, feature, docs)
- Author association (first-time contributor)

### Project Automation

- Issues added to Project #12 on creation
- PRs move to "In Review" when opened
- Issues move to "Done" when PR merged
- Issues move to "Released" on tag

## Reporting

### Weekly Status

- Open issues by priority
- PRs awaiting review
- Blockers and risks

### Quarterly Review

- Issues completed vs planned
- Release notes summary
- Retrospective action items

## See Also

- [Multi-Repo Workflow](Multi-Repo-Workflow) - Cross-repo coordination
- [Bug Process](Bug-Process) - Bug lifecycle
- [Feature Development](Feature-Development) - Feature workflow
- [Release Flow](Release-Flow) - Release process
