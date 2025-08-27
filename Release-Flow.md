# Release Flow

QQQ's release process is fully automated through CircleCI, following GitFlow principles. This guide covers the end-to-end release workflow for our small team.

## Quick Links

- [Home](Home)
- [Branching & Versioning](Branching-and-Versioning)
- [Team Roles](Team-Roles)
- [Changelog & Tagging](Changelog-and-Tagging)
- [Semantic Versioning Policy](Semantic-Versioning-Policy)

## Release Overview

QQQ uses **automated CI/CD** with **manual release branch creation**. The process is:

```mermaid
graph LR
    A[Develop Branch<br/>Continuous SNAPSHOT] --> B[Release Branch<br/>Manual Creation]
    B --> C[Release Candidate<br/>Automated RC.n]
    C --> D[Main Branch<br/>Production Release]
    D --> E[Maven Central<br/>Public Distribution]
    
    F[Hotfix Branch<br/>Urgent Fixes] --> G[Patch Release<br/>Automated]
    G --> E
    
    style A fill:#e1f5fe
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style D fill:#e8f5e8
    style E fill:#fce4ec
    style F fill:#fff8e1
    style G fill:#f1f8e9
```

## Release Types

### **1. Development Snapshots (develop branch)**
- **Trigger**: Every push to `develop`
- **Version**: `X.Y.Z-SNAPSHOT`
- **Purpose**: Nightly builds for developers
- **Publishing**: Maven Central snapshots repository
- **Automation**: Fully automated via CircleCI

### **2. Release Candidates (release/* branches)**
- **Trigger**: Manual creation of `release/X.Y` branch
- **Version**: `X.Y.0-RC.n` (increments automatically)
- **Purpose**: QA testing and stakeholder review
- **Publishing**: Maven Central releases repository
- **Automation**: Fully automated via CircleCI

### **3. Production Releases (main branch)**
- **Trigger**: Merge `release/X.Y` into `main`
- **Version**: `X.Y.0` (stable)
- **Purpose**: Production deployment
- **Publishing**: Maven Central releases repository
- **Automation**: Fully automated via CircleCI

### **4. Hotfix Releases (hotfix/* branches)**
- **Trigger**: Manual creation of `hotfix/X.Y.Z` branch
- **Version**: `X.Y.(Z+1)` (patch increment)
- **Purpose**: Critical bug fixes and security patches
- **Publishing**: Maven Central releases repository
- **Automation**: Fully automated via CircleCI

## Release Workflow

### **Step 1: Prepare Release (Manual)**
When ready to release, create a release branch:

```bash
# Ensure develop is stable
git checkout develop
git pull origin develop

# Create release branch
git checkout -b release/1.5.0
git push origin release/1.5.0
```

**What Happens Next:**
- CircleCI automatically detects the `release/*` branch
- Runs `release_candidate` workflow
- Calculates version: `1.5.0-RC.1`
- Publishes to Maven Central releases repository
- Creates RC artifacts for testing

### **Step 2: Test Release Candidate (Manual)**
Test the RC build:

```bash
# Use RC version in your project
<dependency>
    <groupId>com.kingsrook.qqq</groupId>
    <artifactId>qqq-backend-core</artifactId>
    <version>1.5.0-RC.1</version>
</dependency>
```

**Testing Checklist:**
- [ ] **Functionality**: All features work as expected
- [ ] **Integration**: Modules work together properly
- [ ] **Performance**: No regression in performance
- [ ] **Documentation**: Release notes are accurate

### **Step 3: Iterate if Needed (Manual)**
If issues found, fix and push updates:

```bash
# Make fixes on release branch
git add .
git commit -m "fix: resolve RC testing issues"
git push origin release/1.5.0

# CircleCI automatically creates RC.2
# Version becomes 1.5.0-RC.2
```

**Iteration Process:**
- Fix issues on release branch
- Push changes to trigger new RC
- Test each RC version
- Repeat until stable

### **Step 4: Finalize Release (Manual)**
When RC is stable, merge to main:

```bash
# Merge release branch to main
git checkout main
git merge release/1.5.0
git push origin main

# Delete release branch
git branch -d release/1.5.0
git push origin --delete release/1.5.0
```

**What Happens Next:**
- CircleCI runs `production_release` workflow
- Creates final version `1.5.0`
- Publishes to Maven Central releases
- Creates GitHub release with changelog
- Tags the release in Git

### **Step 5: Post-Release (Automatic)**
CircleCI handles post-release tasks:

- **Maven Central**: Artifacts published and indexed
- **GitHub Release**: Release notes and downloads created
- **Git Tags**: Version tags created and pushed
- **Changelog**: Updated with release information

## Hotfix Workflow

### **Emergency Fixes**
For critical issues in production:

```bash
# Create hotfix branch from main
git checkout main
git pull origin main
git checkout -b hotfix/1.5.1
git push origin hotfix/1.5.1
```

**Hotfix Process:**
- Fix critical issue on hotfix branch
- CircleCI automatically creates patch version
- Test the hotfix thoroughly
- Merge to main and develop branches
- Delete hotfix branch

## Version Management

### **Automatic Version Calculation**
CircleCI uses `calculate-version.sh` to determine versions:

```bash
# Branch-based versioning
develop → X.Y.Z-SNAPSHOT
release/X.Y → X.Y.0-RC.n
main → X.Y.0
hotfix/X.Y.Z → X.Y.(Z+1)
```

### **Version Bump Rules**
- **SNAPSHOT**: Every push to develop
- **RC**: Every push to release branch
- **Production**: Merge to main
- **Hotfix**: Every push to hotfix branch

### **Manual Version Override**
Override automatic versioning if needed:

```bash
# Set specific version in CircleCI
# Environment variable: VERSION_OVERRIDE=1.5.0
```

## Quality Gates

### **Automated Checks**
CircleCI enforces quality standards:

- **Build**: Maven compilation and packaging
- **Tests**: All tests must pass
- **Coverage**: 80% instruction, 95% class coverage
- **Style**: Checkstyle validation
- **Security**: Dependency vulnerability scanning

### **Manual Validation**
Team members validate releases:

- **Functionality**: Core features work correctly
- **Integration**: Modules integrate properly
- **Documentation**: Release notes are complete
- **User Impact**: Breaking changes documented

## Release Communication

### **Release Notes**
Automatically generated from commits:

- **Conventional Commits**: Parse commit messages
- **Breaking Changes**: Highlight user impact
- **New Features**: Document additions
- **Bug Fixes**: List resolved issues

### **User Notification**
Communicate releases to users:

- **GitHub Releases**: Primary release information
- **Maven Central**: Artifact availability
- **Documentation**: Update relevant wiki pages
- **Community**: Announce in appropriate channels

## Troubleshooting

### **Common Issues**
- **Build Failures**: Check CI logs for errors
- **Version Conflicts**: Verify version calculation
- **Publishing Failures**: Check Maven Central credentials
- **Test Failures**: Review test output and coverage

### **Rollback Procedures**
If release has critical issues:

```bash
# Revert to previous version
git revert <release-commit>
git push origin main

# Create emergency hotfix
git checkout -b hotfix/1.5.2
# Fix the issue
git push origin hotfix/1.5.2
```

## Best Practices

### **Release Planning**
- **Schedule releases** based on feature readiness
- **Test thoroughly** before creating release branches
- **Communicate changes** to users in advance
- **Plan rollbacks** for critical issues

### **Branch Management**
- **Keep branches short-lived** (days, not weeks)
- **Clean up branches** after merge
- **Use descriptive names** for release branches
- **Coordinate with team** on release timing

---

*QQQ's release process balances automation with team control. Let CI/CD handle the mechanics while the team focuses on quality and user experience.*

*For versioning details, see [Branching & Versioning](Branching-and-Versioning). For team process, see [Team Roles](Team-Roles). For versioning policy, see [Semantic Versioning Policy](Semantic-Versioning-Policy).*
