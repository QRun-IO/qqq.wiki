# Decision Logs

QQQ uses Architecture Decision Records (ADRs) to document important technical decisions. This keeps our small team aligned and provides a searchable history of why we made certain choices.

## Quick Links

- [Home](Home)
- [Team Roles](Team-Roles)
- [Contribution Guidelines](Contribution-Guidelines)
- [Feature Development](Feature-Development)

## What Are ADRs?

**Architecture Decision Records** are short documents that capture:
- **What** we decided
- **Why** we made that choice
- **What** the consequences are
- **When** we made the decision

**Purpose**: Help us remember why we chose certain approaches and avoid repeating past mistakes.

## When to Create an ADR

### **Create ADR For:**
- **Breaking changes** that affect users
- **New architectural patterns** we're introducing
- **Technology choices** (new frameworks, libraries)
- **Performance optimizations** that change behavior
- **API design decisions** that affect external users
- **Database schema changes** that impact data structure

### **Don't Create ADR For:**
- **Bug fixes** and small improvements
- **Code refactoring** that doesn't change behavior
- **Documentation updates**
- **Test improvements**
- **Minor dependency updates**

## ADR Process

### **Simple Workflow**
1. **Identify need** - Something important needs deciding
2. **Create ADR** - Use the template below
3. **Discuss** - Team reviews and gives feedback
4. **Update** - Incorporate feedback and finalize
5. **Implement** - Execute the decision
6. **Review** - Update status as we learn more

### **Team Involvement**
- **Proposer**: Creates the ADR and drives discussion
- **Team**: Reviews, asks questions, suggests alternatives
- **Decision**: Whoever cares most makes the final call
- **Documentation**: Update status and add lessons learned

## ADR Template

### **File Naming**
```
docs/decisions/ADR-XXX-short-title.md
```

**Examples:**
- `ADR-001-maven-module-structure.md`
- `ADR-002-javalin-http-server.md`
- `ADR-003-rdbms-backend-interface.md`

### **Template Content**
```markdown
# ADR-XXX: [Short, Clear Title]

**Status**: Proposed | Accepted | Superseded | Deprecated  
**Date**: YYYY-MM-DD  
**Deciders**: [Names of team members involved]  
**Tags**: [architecture, performance, breaking-change, etc.]

## Context

[What problem are we solving? What constraints exist? What forces are at play?]

## Decision

[What did we decide? Be specific and clear.]

## Rationale

[Why did we choose this option? What alternatives did we consider?]

## Consequences

### Positive
- [What good things will happen?]

### Negative  
- [What problems might this cause?]

### Neutral
- [What won't change?]

## Implementation

[How will we implement this? Any specific steps or considerations?]

## Alternatives Considered

- **Alternative 1**: [Description and why we didn't choose it]
- **Alternative 2**: [Description and why we didn't choose it]

## References

- [Related issues, discussions, or documentation]
- [External resources or research]

## Notes

[Any additional context, lessons learned, or follow-up items]
```

## Example ADR

### **ADR-001: Maven Module Structure**

```markdown
# ADR-001: Maven Module Structure

**Status**: Accepted  
**Date**: 2024-01-15  
**Deciders**: James, Alex, Sarah, Mike  
**Tags**: architecture, build-system, maven

## Context

QQQ needs a clear module structure that allows users to include only what they need. We need to balance flexibility with maintainability.

## Decision

We will use a flat Maven module structure where each major component is a separate module with clear dependencies. Users can include individual modules or use the BOM for version management.

## Rationale

- **Flexibility**: Users only include what they need
- **Maintainability**: Clear separation of concerns
- **Testing**: Each module can be tested independently
- **Dependencies**: Clear dependency management through BOM

## Consequences

### Positive
- Users can minimize their dependencies
- Clear module boundaries
- Independent versioning possible
- Easier to test individual components

### Negative
- More complex dependency management
- Need to maintain BOM for version consistency
- Potential for version conflicts

### Neutral
- Build process remains the same
- Existing CI/CD pipeline works

## Implementation

1. Create separate Maven modules for each major component
2. Use BOM to manage versions centrally
3. Document module dependencies clearly
4. Provide examples of common module combinations

## Alternatives Considered

- **Monolithic JAR**: Too large, forces users to include everything
- **Hierarchical modules**: More complex, harder to understand
- **Plugin system**: Overkill for our current needs

## References

- Issue #123: Module structure discussion
- Maven BOM documentation
- Spring Boot module structure analysis

## Notes

- Monitor dependency conflicts in user projects
- Consider automated dependency analysis
- Review this decision in 6 months
```

## Managing ADRs

### **File Organization**
```
docs/decisions/
├── ADR-001-maven-module-structure.md
├── ADR-002-javalin-http-server.md
├── ADR-003-rdbms-backend-interface.md
├── README.md
└── index.md
```

### **Status Tracking**
- **Proposed**: Under discussion, not yet decided
- **Accepted**: Decision made, ready for implementation
- **Superseded**: Replaced by a newer decision
- **Deprecated**: Decision is no longer relevant

### **Index File**
Create an `index.md` to make ADRs searchable:

```markdown
# Architecture Decision Records

## Active Decisions
- [ADR-001: Maven Module Structure](ADR-001-maven-module-structure.md) - Accepted
- [ADR-002: Javalin HTTP Server](ADR-002-javalin-http-server.md) - Accepted

## Superseded Decisions
- [ADR-003: Old Approach](ADR-003-old-approach.md) - Superseded by ADR-004

## By Category
- **Architecture**: ADR-001, ADR-002
- **Performance**: ADR-005
- **Breaking Changes**: ADR-006
```

## Best Practices

### **Writing Good ADRs**
- **Be specific**: Clear, actionable decisions
- **Explain why**: Rationale is more important than what
- **Consider alternatives**: Show you thought through options
- **Think long-term**: How will this affect future development?

### **Keeping ADRs Current**
- **Update status** when decisions change
- **Add notes** as you learn more during implementation
- **Link related** ADRs together
- **Review periodically** to ensure relevance

### **Team Process**
- **Create ADR** when proposing significant changes
- **Discuss in team** before finalizing
- **Update during implementation** with lessons learned
- **Archive** when decisions are superseded

## Integration with Workflow

### **Feature Development**
1. **Big feature** → Create ADR first
2. **Small feature** → Just implement, no ADR needed
3. **Breaking change** → Always create ADR

### **Code Review**
- **Reference ADRs** in PRs when implementing decisions
- **Update ADRs** with implementation lessons learned
- **Flag changes** that don't follow documented decisions

### **Release Planning**
- **Review ADRs** for breaking changes
- **Update documentation** based on ADR status
- **Communicate changes** to users based on ADR rationale

---

*ADRs help our small team stay aligned on important decisions. Keep them simple, focused, and current. They're living documents that evolve with our understanding.*
