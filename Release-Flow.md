# Release Flow

QQQ's release process is fully automated through CircleCI, following GitFlow principles. This guide covers the end-to-end release workflow for our small team.

## Quick Links

- [Home](Home)
- [Branching & Versioning](Branching-and-Versioning)
- [Team Roles](Team-Roles)
- [Changelog & Tagging](Changelog-and-Tagging)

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
- [ ] **Integration**: Works with existing systems
- [ ] **Performance**: No regression in performance
- [ ] **Documentation**: Examples and guides updated
- [ ] **Breaking Changes**: Documented and communicated

### **Step 3: Iterate if Needed (Manual)**
If issues found, fix on release branch:

```bash
# Make fixes on release branch
git checkout release/1.5.0
# ... make changes ...
git commit -m "fix: resolve RC testing issues"
git push origin release/1.5.0
```

**What Happens:**
- CircleCI automatically creates `1.5.0-RC.2`
- New RC published to Maven Central
- Repeat testing with new RC

### **Step 4: Finalize Release (Manual)**
When RC is stable, merge to main:

```bash
# Merge release branch to main
git checkout main
git pull origin main
git merge release/1.5.0
git push origin main

# Merge back to develop
git checkout develop
git pull origin develop
git merge release/1.5.0
git push origin develop

# Clean up
git branch -d release/1.5.0
git push origin --delete release/1.5.0
```

**What Happens:**
- CircleCI detects merge to `main`
- Runs `production_release` workflow
- Creates Git tag `v1.5.0`
- Publishes `1.5.0` to Maven Central
- Creates GitHub release automatically

### **Step 5: Post-Release (Manual)**
After successful release:

```bash
# Bump develop version (if not automatic)
# CircleCI should handle this automatically
# But verify: develop should now be 1.6.0-SNAPSHOT
```

**Verification:**
- [ ] **Maven Central**: Artifacts published successfully
- [ ] **GitHub Release**: Release notes and tags created
- [ ] **Version Bump**: Develop branch incremented
- [ ] **Documentation**: Updated with new version info

## Hotfix Workflow

### **Emergency Fixes**
For urgent production issues:

```bash
# Create hotfix branch from main
git checkout main
git pull origin main
git checkout -b hotfix/1.5.1
# ... make urgent fix ...
git commit -m "fix: resolve critical production issue"
git push origin hotfix/1.5.1
```

**What Happens:**
- CircleCI detects `hotfix/*` branch
- Runs `hotfix_release` workflow
- Creates version `1.5.1` (patch increment)
- Publishes to Maven Central
- Creates GitHub release

### **Hotfix Release**
```bash
# Merge hotfix to main
git checkout main
git pull origin main
git merge hotfix/1.5.1
git push origin main

# Merge hotfix to develop
git checkout develop
git pull origin develop
git merge hotfix/1.5.1
git push origin develop

# Clean up
git branch -d hotfix/1.5.1
git push origin --delete hotfix/1.5.1
```

## Version Management

### **Automatic Version Calculation**
CircleCI uses `calculate-version.sh` to determine versions:

```bash
# Branch-specific versioning
develop        → X.Y.Z-SNAPSHOT
release/X.Y    → X.Y.0-RC.n (auto-increment)
main           → X.Y.Z (stable)
hotfix/*       → X.Y.(Z+1) (patch bump)
```

### **Version Bump Rules**
- **After Release**: `develop` bumps to `X.(Y+1).0-SNAPSHOT`
- **RC Increments**: Each push to `release/*` creates `RC.n+1`
- **Hotfix Patches**: Each hotfix increments patch version
- **Feature Branches**: Inherit version from `develop`

### **Manual Version Override**
If needed, manually set version:

```bash
# Use Maven versions plugin
mvn versions:set-property -Dproperty=revision -DnewVersion=1.5.0-RC.2

# Or edit pom.xml directly
<revision>1.5.0-RC.2</revision>
```

## Quality Gates

### **Automated Checks**
Every release must pass:

- [ ] **Build**: Maven compilation successful
- [ ] **Tests**: All tests pass with coverage thresholds
- [ ] **API Check**: Middleware API version compatibility
- [ ] **Quality**: Checkstyle and other quality tools
- [ ] **Integration**: Sample project builds successfully

### **Manual Validation**
Before finalizing release:

- [ ] **RC Testing**: Thorough testing of release candidate
- [ ] **Breaking Changes**: Documented and communicated
- [ ] **Migration Guide**: Provided for breaking changes
- [ ] **Release Notes**: Comprehensive change summary
- [ ] **Team Approval**: At least one other team member approves

## Release Communication

### **Internal Team**
- **Slack/Chat**: Quick release notifications
- **GitHub Issues**: Link to release discussions
- **Team Sync**: Brief release status updates

### **External Users**
- **GitHub Releases**: Automated release notes
- **Maven Central**: Artifacts available immediately
- **Documentation**: Wiki updated with new features
- **Breaking Changes**: Clear migration instructions

## Troubleshooting

### **Common Issues**

#### **RC Not Publishing**
```bash
# Check CircleCI workflow
# Verify branch naming: release/X.Y
# Check for build failures
# Ensure Maven credentials are configured
```

#### **Version Not Incrementing**
```bash
# Check calculate-version.sh output
# Verify branch is recognized correctly
# Check pom.xml revision property
# Look for CI/CD errors
```

#### **Maven Central Issues**
```bash
# Verify credentials in CircleCI context
# Check for network/authentication errors
# Ensure GPG signing is working
# Verify repository permissions
```

### **Rollback Procedures**
If release has issues:

```bash
# 1. Revert main branch
git checkout main
git revert <release-commit>
git push origin main

# 2. Create new hotfix
git checkout -b hotfix/1.5.2
# ... fix the issue ...
git commit -m "fix: resolve release issues"
git push origin hotfix/1.5.2

# 3. Follow hotfix workflow
```

## Best Practices

### **Release Planning**
- **Scope**: Keep releases focused and manageable
- **Timing**: Regular release cadence (monthly recommended)
- **Testing**: Thorough RC testing before final release
- **Communication**: Clear release notes and breaking change notices

### **Branch Management**
- **Cleanup**: Delete release branches after merge
- **Naming**: Use consistent branch naming conventions
- **History**: Keep clean, linear merge history
- **Tags**: Let CI create tags automatically

### **Quality Assurance**
- **Automation**: Trust but verify CI/CD processes
- **Testing**: Test RC builds in real environments
- **Documentation**: Keep release notes current
- **Monitoring**: Watch for post-release issues

---

*QQQ's release process is designed for a small team with maximum automation. The key is creating release branches when ready, then letting CI/CD handle the rest.*
