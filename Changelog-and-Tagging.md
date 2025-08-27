# Changelog & Tagging

QQQ uses Conventional Commits and automated GitHub releases to maintain clear changelogs and version tags. This guide covers how to write good commit messages and manage release documentation.

## Quick Links

- [Home](Home)
- [Release Flow](Release-Flow)
- [Semantic Versioning Policy](Semantic-Versioning-Policy)
- [Branching & Versioning](Branching-and-Versioning)
- [Contribution Guidelines](Contribution-Guidelines)

## Conventional Commits

QQQ follows the [Conventional Commits](https://www.conventionalcommits.org/) standard for consistent commit messages that automatically generate changelogs.

### **Commit Message Format**
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**Examples:**
```bash
# Feature commit
git commit -m "feat(core): add streaming action support"

# Bug fix
git commit -m "fix(rdbms): resolve connection pool leak"

# Breaking change
git commit -m "feat(api)!: change endpoint response format

BREAKING CHANGE: The /api/users endpoint now returns paginated results
with a different structure. Update your clients accordingly."

# Documentation
git commit -m "docs: update API documentation with examples"
```

### **Commit Types**
- **`feat`**: New features
- **`fix`**: Bug fixes
- **`docs`**: Documentation changes
- **`style`**: Code style changes (formatting, etc.)
- **`refactor`**: Code refactoring
- **`perf`**: Performance improvements
- **`test`**: Adding or updating tests
- **`chore`**: Maintenance tasks, dependencies

### **Scopes (Optional)**
Use scopes to indicate which part of QQQ is affected:

- **`core`**: Backend core framework
- **`rdbms`**: RDBMS backend module
- **`filesystem`**: Filesystem backend module
- **`javalin`**: Javalin middleware
- **`picocli`**: PicoCLI middleware
- **`frontend`**: React dashboard
- **`api`**: API interfaces
- **`build`**: Build system changes

### **Breaking Changes**
Mark breaking changes with `!` and include `BREAKING CHANGE:` in the body:

```bash
git commit -m "feat(core)!: refactor action execution model

BREAKING CHANGE: AbstractQActionFunction.execute() now requires
QContext parameter. Update all action implementations to include
QContext in their execute method signature."
```

## Changelog Management

### **Changelog Location**
QQQ maintains changelogs in multiple places:

- **GitHub Releases**: Automated from conventional commits
- **CHANGELOG.md**: Manual summary of major changes
- **Release Notes**: Detailed documentation in wiki

### **CHANGELOG.md Structure**
Create a `CHANGELOG.md` in the root directory:

```markdown
# Changelog

All notable changes to QQQ will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- New streaming action framework
- MongoDB backend module

### Changed
- Improved error handling in RDBMS module

### Deprecated
- Legacy action interface (will be removed in 2.0.0)

### Removed
- Support for Java 8 (minimum now Java 17)

### Fixed
- Memory leak in connection pooling
- Authentication token validation issue

### Security
- Updated vulnerable dependencies

## [1.5.0] - 2024-01-15

### Added
- Initial release of QQQ framework
- Core action framework
- RDBMS backend module
- Javalin middleware
- React dashboard
```

### **Changelog Maintenance**
Keep the changelog current:

- **Update Unreleased**: Add changes as they happen
- **Move to Release**: When cutting release, move Unreleased to version
- **Add Release Date**: Include release date for each version
- **Link Issues**: Reference GitHub issues for context

## Git Tagging

### **Tag Format**
QQQ uses semantic versioning for tags:

```bash
# Version tags
git tag v1.5.0
git tag v1.5.1
git tag v2.0.0

# Release candidate tags
git tag v1.5.0-RC.1
git tag v1.5.0-RC.2
```

### **Tag Creation**
Tags are created automatically by CI/CD:

```bash
# Manual tag creation (if needed)
git tag -a v1.5.0 -m "Release version 1.5.0"
git push origin v1.5.0

# Lightweight tags
git tag v1.5.0
git push origin v1.5.0
```

### **Tag Verification**
Verify tags are properly created:

```bash
# List all tags
git tag -l

# Show tag details
git show v1.5.0

# Check tag on remote
git ls-remote --tags origin
```

## GitHub Releases

### **Automated Creation**
CircleCI automatically creates GitHub releases:

- **Trigger**: Merge to main branch
- **Content**: Generated from conventional commits
- **Assets**: Maven artifacts and source distributions
- **Tags**: Git tags created and pushed

### **Release Content**
GitHub releases include:

- **Title**: Version number and brief description
- **Description**: Changelog generated from commits
- **Assets**: JAR files, source, documentation
- **Metadata**: Release date, author, tag

### **Release Notes Template**
Structure release notes clearly:

```markdown
## What's New in QQQ 1.5.0

### ✨ New Features
- Streaming action framework for large data processing
- MongoDB backend module for document storage
- Enhanced dashboard with new widget types

### 🐛 Bug Fixes
- Fixed memory leak in connection pooling
- Resolved authentication token validation issue
- Fixed dashboard rendering on mobile devices

### 🔄 Breaking Changes
- **Action Interface**: AbstractQActionFunction.execute() now requires QContext
- **Database Schema**: Updated user table structure

### 📚 Documentation
- Complete API documentation
- Getting started guide
- Migration guide for breaking changes

### 🔧 Technical Improvements
- Upgraded to Java 17
- Improved test coverage (now 85% instructions)
- Enhanced error handling and logging
```

## Release Notes Process

### **Before Release**
- **Update CHANGELOG.md**: Move Unreleased to version
- **Review Commits**: Ensure all changes are documented
- **Test Release**: Verify release candidate works
- **Prepare Notes**: Draft release notes content

### **During Release**
- **Monitor CI/CD**: Watch for successful release
- **Verify Assets**: Check GitHub release creation
- **Update Documentation**: Link to new release
- **Communicate**: Notify users of release

### **After Release**
- **Monitor Issues**: Watch for post-release problems
- **Update Wiki**: Document new features
- **User Support**: Help with migration and adoption
- **Plan Next**: Start planning next release

## Breaking Changes

### **When to Mark Breaking Changes**
Mark commits as breaking when:

- **API Changes**: Method signatures, return types, exceptions
- **Configuration**: Required new properties, changed formats
- **Behavior**: Different output, error handling, performance
- **Dependencies**: New required dependencies, version changes

### **Documentation Requirements**
Breaking changes require:

- **Commit Message**: Use `!` and `BREAKING CHANGE:`
- **Release Notes**: Clear explanation of impact
- **Migration Guide**: Step-by-step upgrade instructions
- **User Communication**: Advance notice when possible

### **Deprecation Policy**
Follow QQQ's deprecation timeline:

```java
@Deprecated(since = "1.5.0", forRemoval = true)
public class LegacyAction {
    // Will be removed in 3.0.0
    // Use NewAction instead
}
```

## Best Practices

### **Commit Messages**
- **Be Descriptive**: Clear, concise descriptions
- **Use Imperative**: "add feature" not "added feature"
- **Include Scope**: Indicate affected component
- **Explain Why**: Body should explain motivation

### **Changelog Entries**
- **User-Focused**: Write for users, not developers
- **Group Changes**: Logical grouping by type
- **Be Specific**: Clear descriptions of what changed
- **Link Issues**: Reference related GitHub issues

### **Release Notes**
- **Highlight Important**: Emphasize breaking changes
- **Provide Context**: Explain why changes matter
- **Include Examples**: Show how to use new features
- **Migration Path**: Clear upgrade instructions

### **Tag Management**
- **Consistent Naming**: Use semantic versioning
- **Descriptive Messages**: Explain what the tag represents
- **Push Promptly**: Ensure tags are available remotely
- **Verify Creation**: Check tags are properly created

## Troubleshooting

### **Common Issues**
- **Missing Tags**: Check CI/CD logs for tag creation
- **Incomplete Releases**: Verify all assets are uploaded
- **Changelog Gaps**: Ensure all commits follow conventions
- **Breaking Change Notices**: Check for proper marking

### **Manual Fixes**
```bash
# Create missing tag
git tag -a v1.5.0 -m "Release version 1.5.0"
git push origin v1.5.0

# Update release notes
# Edit GitHub release description manually

# Fix changelog
# Update CHANGELOG.md and commit
```

---

*Good changelogs and tagging help users understand what changed and why. Follow conventions consistently and keep documentation current.*

*For release workflow, see [Release Flow](Release-Flow). For versioning policy, see [Semantic Versioning Policy](Semantic-Versioning-Policy). For contribution process, see [Contribution Guidelines](Contribution-Guidelines).*
