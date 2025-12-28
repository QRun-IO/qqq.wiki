# Bug Process

This page documents the complete bug lifecycle for QQQ - from initial report through resolution and release.

## Quick Links

- [Home](Home)
- [Contribution Guidelines](Contribution-Guidelines)
- [Release Flow](Release-Flow)
- [GitHub Project](https://github.com/orgs/QRun-IO/projects/12)

## Bug Lifecycle

```
┌──────────┐    ┌──────────┐    ┌─────────────┐    ┌───────────┐    ┌──────────┐
│  Report  │───▶│  Triage  │───▶│ In Progress │───▶│ In Review │───▶│ Resolved │
└──────────┘    └──────────┘    └─────────────┘    └───────────┘    └──────────┘
     │               │                                                    │
     │               ▼                                                    ▼
     │         ┌──────────┐                                        ┌──────────┐
     │         │ Declined │                                        │ Released │
     │         └──────────┘                                        └──────────┘
     ▼
┌──────────┐
│Duplicate │
└──────────┘
```

## Severity Levels

| Severity | Definition | Examples |
|----------|------------|----------|
| **Critical** | System unusable, data loss, security vulnerability | Production crashes, data corruption, auth bypass |
| **High** | Major functionality broken, no workaround | Core feature unavailable, API returns wrong data |
| **Medium** | Functionality impaired, workaround exists | UI element not rendering, slow performance |
| **Low** | Minor issue, cosmetic, edge case | Typo in message, alignment issue, rare edge case |

## Priority Levels

Priority indicates scheduling urgency and may differ from severity based on business impact:

| Priority | Target Response | Target Resolution |
|----------|-----------------|-------------------|
| **P1** | Same day | 1-2 business days |
| **P2** | 1 business day | 1 week |
| **P3** | 3 business days | Next minor release |
| **P4** | Best effort | Future release |

**Note:** Critical severity bugs are automatically P1. Other priorities are assigned during triage based on impact, affected users, and available resources.

## Bug Reporting

### Required Information

When reporting a bug, include:

```markdown
## Summary
Brief description of the bug

## Environment
- QQQ Version: [e.g., 0.27.9]
- Java Version: [e.g., 17]
- OS: [e.g., macOS 14.0]
- Database: [e.g., PostgreSQL 15]

## Steps to Reproduce
1. Step one
2. Step two
3. ...

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Additional Context
- Stack traces
- Screenshots
- Relevant configuration
```

### Labels

Bugs should be labeled with:
- `bug` - All bug reports
- `severity:critical|high|medium|low` - Severity level
- `priority:p1|p2|p3|p4` - Priority (assigned during triage)
- `module:backend-core|rdbms|javalin|frontend` - Affected module
- `needs-triage` - Awaiting triage (auto-applied)

## Triage Process

### Daily Triage

New bugs are triaged daily:

1. **Verify** - Confirm the bug is reproducible
2. **Classify** - Assign severity based on impact
3. **Prioritize** - Set priority based on urgency and resources
4. **Assign** - Assign to appropriate team member
5. **Label** - Apply module and component labels
6. **Link** - Connect to Project #12 and relevant milestone

### Triage Outcomes

| Outcome | Action |
|---------|--------|
| **Accepted** | Assigned, prioritized, added to backlog |
| **Needs Info** | Request additional details from reporter |
| **Duplicate** | Link to existing issue, close |
| **Not a Bug** | Explain expected behavior, close |
| **Won't Fix** | Document reasoning, close |

## Bug Resolution

### Fix Workflow

1. **Branch** - Create `fix/issue-description` branch from `develop`
2. **Reproduce** - Write a failing test that demonstrates the bug
3. **Fix** - Implement the fix
4. **Verify** - Ensure the test passes and no regressions
5. **PR** - Submit pull request following [Code Review Standards](Code-Review-Standards)
6. **Merge** - Merge to `develop` after approval

### Hotfix Workflow

For Critical/P1 bugs in production:

1. **Branch** - Create `hotfix/X.Y.Z` from `main`
2. **Fix** - Implement minimal fix
3. **Test** - Verify fix and run full test suite
4. **Release** - Fast-track release process
5. **Merge** - Merge to both `main` and `develop`

See [Release Flow](Release-Flow) for hotfix release details.

## Tracking

### GitHub Project

All bugs are tracked in [GitHub Project #12](https://github.com/orgs/QRun-IO/projects/12):

- **Backlog** - Triaged bugs awaiting assignment
- **In Progress** - Actively being worked on
- **In Review** - PR submitted, awaiting review
- **Done** - Merged to develop
- **Released** - Included in a release

### Milestones

Bugs are assigned to milestones:

- **Current Release** - Bugs targeted for the in-progress release
- **Next Release** - Bugs targeted for the following release
- **Backlog** - Lower priority bugs for future consideration

## Metrics

Key metrics tracked for bug management:

| Metric | Target |
|--------|--------|
| Time to Triage | < 1 business day |
| P1 Resolution Time | < 2 business days |
| Bug Escape Rate | < 5% of releases |
| Regression Rate | < 2% of fixes |

## See Also

- [Contribution Guidelines](Contribution-Guidelines) - How to contribute fixes
- [Release Flow](Release-Flow) - Release process including hotfixes
- [Testing](Testing) - Writing tests for bug fixes
- [Code Review Standards](Code-Review-Standards) - PR review process
