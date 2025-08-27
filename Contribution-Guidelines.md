# Contribution Guidelines

QQQ welcomes contributions from the community! This guide covers the complete process for contributing code, documentation, and improvements to the QQQ framework.

## Quick Links

- [Home](Home)
- [Developer Onboarding](Developer-Onboarding)
- [Code Review Standards](Code-Review-Standards)
- [Branching and Versioning](Branching-and-Versioning)
- [Testing](Testing)

## Contribution Types

QQQ accepts various types of contributions:

- **Code Contributions**: New features, bug fixes, improvements
- **Documentation**: Wiki updates, code comments, examples
- **Bug Reports**: Issues and problems you've encountered
- **Feature Requests**: Ideas for new capabilities
- **Testing**: Test improvements and coverage enhancements

## Getting Started

### **Prerequisites**
Before contributing, ensure you have:

- **Development Environment**: See [Developer Onboarding](Developer-Onboarding)
- **GitHub Account**: For issues and pull requests
- **Understanding**: Read QQQ's [High-Level Architecture](High-Level-Architecture)
- **Code Standards**: Review [Code Review Standards](Code-Review-Standards)

### **First Steps**
1. **Fork the Repository**: Create your own fork of the QQQ project
2. **Clone Locally**: Set up your development environment
3. **Choose an Issue**: Pick something from the issue tracker or create your own
4. **Follow the Workflow**: Use the contribution process outlined below

## Contribution Workflow

### **1. Issue Creation**
Start by creating or finding an issue:

```bash
# Search existing issues first
# Check if your idea is already being worked on
# Look for issues labeled "good first issue" or "help wanted"
```

**Issue Types:**
- **Bug Report**: Something isn't working as expected
- **Feature Request**: New capability you'd like to see
- **Documentation**: Missing or unclear documentation
- **Enhancement**: Improvement to existing functionality

**Good Issue Template:**
```markdown
## Summary
Brief description of the issue or feature request

## Current Behavior
What currently happens (for bugs) or what's missing (for features)

## Expected Behavior
What should happen or what you'd like to see

## Steps to Reproduce
For bugs: numbered steps to reproduce the issue
For features: use case or scenario

## Environment
- QQQ Version: [e.g., 0.26.1-SNAPSHOT]
- Java Version: [e.g., 17]
- OS: [e.g., macOS 14.0]

## Additional Context
Any other information that might be helpful
```

### **2. Development Setup**
Follow the complete setup process:

```bash
# Clone your fork
git clone git@github.com:YOUR_USERNAME/qqq.git
cd qqq

# Add upstream remote
git remote add upstream git@github.com:Kingsrook/qqq.git

# Install QQQ development tools
./qqq-dev-tools/install.sh

# Set up development environment
setup-environments.sh --qqq

# Verify setup
mvn clean install
```

**Required Setup:**
- **Java 17+**: Required JDK version
- **Maven 3.8+**: Build system
- **QQQ Dev Tools**: Custom development utilities
- **IDE Configuration**: IntelliJ settings and plugins

### **3. Branch Creation**
Create a feature branch following QQQ's GitFlow:

```bash
# Ensure you're on develop
git checkout develop
git pull upstream develop

# Create feature branch
git checkout -b feature/your-feature-name

# For bug fixes
git checkout -b fix/bug-description

# For documentation
git checkout -b docs/documentation-update
```

**Branch Naming Conventions:**
- **Features**: `feature/descriptive-name`
- **Bug Fixes**: `fix/bug-description`
- **Documentation**: `docs/documentation-update`
- **Refactoring**: `refactor/component-name`

### **4. Development Process**
Follow QQQ's development practices:

```bash
# Make your changes following QQQ patterns
# See [Feature Development](Feature-Development) for guidance

# Run quality checks frequently
mvn checkstyle:check
mvn test
mvn clean install

# Commit your changes
git add .
git commit -m "feat(core): add streaming action support

- Implements new StreamingAction class
- Adds streaming metadata to QInstance
- Includes comprehensive test coverage
- Follows QQQ naming conventions"
```

**Development Standards:**
- **Code Style**: Follow [Code Review Standards](Code-Review-Standards)
- **Testing**: Meet 80% instruction, 95% class coverage
- **Documentation**: Add Javadoc and update relevant wiki pages
- **Patterns**: Use established QQQ patterns and interfaces

### **5. Testing Requirements**
Ensure your contribution meets QQQ's testing standards:

```bash
# Run tests for your module
mvn test -pl qqq-backend-core

# Check coverage
mvn jacoco:report

# Run integration tests
mvn test -pl qqq-sample-project

# Verify build
mvn clean install
```

**Testing Checklist:**
- [ ] **Unit Tests**: All new functionality covered
- [ ] **Integration Tests**: Cross-module functionality works
- [ ] **Coverage Thresholds**: 80% instruction, 95% class
- [ ] **Test Output**: Captured in files, not console

### **6. Pre-Submission Checklist**
Before submitting your PR, verify:

```bash
# Quality gates
mvn checkstyle:check          # Code style passes
mvn test                     # All tests pass
mvn clean install            # Full build succeeds
mvn jacoco:report           # Coverage meets thresholds

# Git status
git status                   # Clean working directory
git log --oneline -5         # Review recent commits
```

**Pre-Submission Requirements:**
- [ ] **Code Style**: Checkstyle passes with Kingsrook rules
- [ ] **Tests**: All tests pass with adequate coverage
- [ ] **Build**: Complete build succeeds without errors
- [ ] **Documentation**: Javadoc and comments complete
- [ ] **Copyright**: Kingsrook headers on all new files

### **7. Pull Request Submission**
Create a comprehensive PR:

```bash
# Push your branch
git push origin feature/your-feature-name

# Create PR on GitHub
# Target: develop branch
# Base: Kingsrook/qqq:develop
```

**PR Template:**
```markdown
## Summary
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Refactoring
- [ ] Performance improvement

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] Coverage meets thresholds (80%/95%)
- [ ] Manual testing completed

## Related Issues
Closes #[issue-number]
Related to #[issue-number]

## Checklist
- [ ] Code follows QQQ style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No breaking changes (or documented)
```

## Code Review Process

### **Review Requirements**
Every PR requires:

- **Automated Checks**: All CI checks must pass
- **Code Review**: At least one team member approval
- **Quality Gates**: Checkstyle, tests, coverage, build
- **No Conflicts**: Must merge cleanly

### **Review Process**
1. **Initial Review**: Team member reviews code quality and standards
2. **Feedback**: Address any issues or suggestions
3. **Updates**: Make requested changes and push updates
4. **Final Review**: Final approval for merge
5. **Merge**: PR merged to develop branch

### **Common Review Feedback**
Be prepared to address:

- **Code Style**: Indentation, brace placement, naming
- **Testing**: Coverage gaps, missing test cases
- **Documentation**: Incomplete Javadoc or comments
- **Patterns**: Not following QQQ conventions
- **Performance**: Inefficient implementations

## Issue Management

### **Bug Reports**
When reporting bugs:

**Before Submitting:**
- Verify you're using the latest version
- Check if the issue is already reported
- Search documentation and existing issues
- Try to reproduce the issue consistently

**Good Bug Report:**
- **Clear Title**: Descriptive issue summary
- **Reproduction Steps**: Numbered steps to reproduce
- **Expected vs Actual**: What should happen vs what does
- **Environment**: OS, Java version, QQQ version
- **Error Details**: Stack traces, logs, screenshots

### **Feature Requests**
When requesting features:

**Before Submitting:**
- Check if functionality already exists
- Search existing issues for similar requests
- Understand QQQ's scope and architecture
- Consider if it benefits the broader community

**Good Feature Request:**
- **Use Case**: Clear description of the problem solved
- **Proposed Solution**: How you envision it working
- **Benefits**: Why this would be valuable
- **Alternatives**: What you've already tried
- **Scope**: Estimate of complexity and effort

## Documentation Contributions

### **Wiki Updates**
Contribute to QQQ's documentation:

- **Accuracy**: Ensure information is current and correct
- **Clarity**: Write in clear, technical language
- **Examples**: Include practical code examples
- **Links**: Connect related documentation pages

### **Code Documentation**
Improve code documentation:

- **Javadoc**: Add comprehensive method and class documentation
- **Comments**: Use flower-box comments for complex logic
- **Examples**: Include usage examples in comments
- **API Docs**: Update OpenAPI specifications

## Community Guidelines

### **Code of Conduct**
QQQ follows the Golden Rule:
- **Be Respectful**: Treat others as you want to be treated
- **Be Helpful**: Support other contributors
- **Be Professional**: Maintain professional communication
- **Be Inclusive**: Welcome diverse perspectives

### **Communication**
Effective communication practices:

- **Issues**: Use clear, descriptive language
- **PRs**: Provide comprehensive descriptions and context
- **Reviews**: Give constructive, specific feedback
- **Discussions**: Engage respectfully in issue discussions

### **Getting Help**
When you need assistance:

- **Documentation**: Start with the wiki and code comments
- **Issues**: Search existing issues for similar problems
- **Team**: Ask questions in issue discussions
- **Code Examples**: Study existing implementations

## Release Process

### **Contribution Lifecycle**
Your contribution follows this path:

1. **Development**: Work on feature branch
2. **Review**: PR review and approval
3. **Merge**: Merged to develop branch
4. **Testing**: CI/CD testing and validation
5. **Release**: Included in next release cycle
6. **Distribution**: Published to Maven Central

### **Version Management**
QQQ uses semantic versioning:

- **Patch (X.Y.Z+1)**: Bug fixes and minor improvements
- **Minor (X.Y+1.0)**: New features, backward compatible
- **Major (X+1.0.0)**: Breaking changes

### **Release Timeline**
- **SNAPSHOT**: Continuous development on develop branch
- **Release Candidate**: Stabilization on release branches
- **Production**: Stable releases on main branch

## Recognition and Attribution

### **Contributor Recognition**
Your contributions are valued:

- **Commit History**: Your commits are preserved in Git
- **Release Notes**: Contributions acknowledged in releases
- **Contributor List**: Recognition in project documentation
- **Community**: Build reputation in the QQQ community

### **License Agreement**
By contributing to QQQ:

- **Ownership**: You retain copyright to your contributions
- **License**: Contributions licensed under AGPL-3.0
- **Warranty**: No warranty provided for contributions
- **Compatibility**: Ensure compatibility with existing license

## Getting Involved

### **Ways to Contribute**
Start with what interests you:

- **Beginner**: Documentation, testing, bug fixes
- **Intermediate**: Feature implementations, improvements
- **Advanced**: Architecture changes, new modules
- **Expert**: Core framework enhancements, performance

### **Community Building**
Help grow the QQQ community:

- **Share Knowledge**: Help other contributors
- **Documentation**: Improve guides and examples
- **Testing**: Report bugs and test fixes
- **Advocacy**: Promote QQQ in your networks

### **Long-term Involvement**
Consider deeper involvement:

- **Regular Contributions**: Maintain ongoing participation
- **Review Process**: Help review other contributions
- **Architecture**: Participate in design discussions
- **Leadership**: Take on maintainer responsibilities

## Troubleshooting

### **Common Issues**

#### **Build Failures**
```bash
# Check Java version
java -version  # Should be 17+

# Verify Maven
mvn -version   # Should be 3.8+

# Clean and rebuild
mvn clean install

# Check specific module
mvn clean install -pl qqq-backend-core
```

#### **Test Failures**
```bash
# Run tests with output
mvn test -DtestOutputToFile=false

# Check coverage
mvn jacoco:report

# Run specific test
mvn test -Dtest=ClassName#methodName
```

#### **Style Issues**
```bash
# Check code style
mvn checkstyle:check

# Import IDE settings
# Use Kingsrook_Code_Style.xml and Kingsrook_Copyright_Profile.xml
```

### **Getting Help**
When you're stuck:

1. **Search Issues**: Look for similar problems
2. **Check Documentation**: Review relevant wiki pages
3. **Ask Questions**: Create an issue for help
4. **Team Support**: Reach out to maintainers

---

*QQQ thrives on community contributions. Follow these guidelines to make your contributions successful and help improve the framework for everyone.*
