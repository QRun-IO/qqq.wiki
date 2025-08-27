# Developer Onboarding

Welcome to QQQ framework development. This guide gets you from zero to contributing in one session.

## Prerequisites

### **System Requirements**
- **macOS** (QQQ dev tools are macOS-optimized)
- **Java 17+** JDK
- **Maven 3.8+**
- **Git** with SSH access to Kingsrook repositories
- **Homebrew** for package management

### **Accounts & Access**
- **GitHub**: Access to Kingsrook repositories
- **1Password**: For development environment secrets
- **CircleCI**: For CI/CD pipeline access

## First-Time Setup

### **1. Clone QQQ Repository**
```bash
git clone git@github.com:Kingsrook/qqq.git
cd qqq
```

### **2. Install QQQ Development Tools**
QQQ provides custom development tools that streamline framework development:

```bash
# Run the installer (requires Homebrew)
./qqq-dev-tools/install.sh
```

**What this installs:**
- **Required packages**: coreutils, gnu-sed, jq, gum, 1password-cli
- **Shell integration**: Custom functions and PATH setup
- **Development scripts**: Dependency management, environment setup

**After installation:**
```bash
# Reload shell or source profile
source ~/.zshrc  # or ~/.bashrc

# Verify installation
qqqLogo  # Should display QQQ ASCII art
```

### **3. Configure Development Environment**
QQQ uses 1Password for environment configuration:

```bash
# Set up development environments (requires 1Password CLI)
setup-environments.sh --qqq

# This creates .env files for:
# - qqq-backend-core
# - qqq-backend-module-rdbms  
# - qqq-backend-module-api
# - qqq-dev-tools
```

### **4. Import IDE Configuration**
QQQ provides IntelliJ configuration files:

1. **Code Style**: `qqq-dev-tools/intellij/Kingsrook_Code_Style.xml`
2. **Copyright Profile**: `qqq-dev-tools/intellij/Kingsrook_Copyright_Profile.xml`
3. **Live Templates**: `qqq-dev-tools/intellij/live-templates/`

**Install Kingsrook Commentator Plugin:**
- IntelliJ → Preferences → Plugins
- Search for "Kingsrook Commentator"
- Install and restart IDE

## First Build

### **Verify Prerequisites**
```bash
# Check Java version
java -version  # Should be 17+

# Check Maven version  
mvn -version   # Should be 3.8+

# Check QQQ dev tools
echo $QQQ_DEV_TOOLS_DIR  # Should show path
```

### **Build QQQ Framework**
```bash
# Clean build from root
mvn clean install

# This builds all modules:
# - qqq-backend-core
# - qqq-backend-module-api
# - qqq-backend-module-rdbms
# - qqq-middleware-javalin
# - qqq-frontend-material-dashboard
# - qqq-bom
```

**Expected Output:**
- **Checkstyle**: Passes with Kingsrook rules
- **Tests**: All pass with coverage thresholds (80% instructions, 95% classes)
- **Build**: Successful compilation and packaging

### **Verify Build Artifacts**
```bash
# Check generated artifacts
ls -la target/
# Should see: qqq-parent-project-0.26.1-SNAPSHOT.pom

# Check module builds
ls -la qqq-backend-core/target/
ls -la qqq-middleware-javalin/target/
```

## Development Workflow

### **Understanding QQQ Structure**
QQQ is a multi-module Maven project:

```bash
# View all modules
cat qqq-dev-tools/MODULE_LIST

# Current snapshot version
cat qqq-dev-tools/CURRENT-SNAPSHOT-VERSION
```

**Module Categories:**
- **Backend**: Core framework, modules (RDBMS, MongoDB, Filesystem)
- **Middleware**: Javalin (HTTP), PicoCLI (CLI), Lambda, Slack
- **Frontend**: React + TypeScript dashboard
- **Support**: Language support, utilities, dev tools

### **Working with Dependencies**
QQQ modules depend on each other. When developing:

```bash
# Update all QQQ dependencies to latest snapshots
update-all-qqq-deps.sh

# Update specific module dependency
update-dep.sh qqq-backend-core 0.26.1-SNAPSHOT

# Quick dependency management
quick-deps.sh
```

**Dependency Flow:**
1. **Core changes** → Update core module version
2. **Module changes** → Update module version  
3. **Dependent modules** → Update to use new versions
4. **Commit** version changes together

### **Development Commands**
```bash
# Build specific module
mvn clean install -pl qqq-backend-core

# Run tests with coverage
mvn test jacoco:report

# Check code style
mvn checkstyle:check

# Build with sample project
mvn clean install -PwithSample
```

## Code Quality Standards

### **Automated Checks**
QQQ enforces strict quality standards:

```bash
# Pre-commit checklist
mvn checkstyle:check    # Code style
mvn test               # Tests + coverage
mvn clean install      # Full build
```

**Quality Gates:**
- **Checkstyle**: Kingsrook-specific rules (3-space indentation, naming conventions)
- **Coverage**: 80% instruction, 95% class coverage minimum
- **Build**: All tests pass, no compilation errors

### **Code Style**
QQQ uses strict formatting enforced by Checkstyle:

```java
// ✅ CORRECT - QQQ style
public class ExampleClass
{
   private static final QLogger LOG = QLogger.getLogger(ExampleClass.class);

   /*******************************************************************************
    ** Performs the required operation
    *******************************************************************************/
   public void doSomething()
   {
      if (condition)
      {
         // implementation
      }
   }
}
```

**Key Rules:**
- **Indentation**: 3 spaces (never tabs)
- **Braces**: Opening brace on next line
- **Comments**: Javadoc on public methods, flower-box for complex logic
- **Naming**: camelCase for Java, specific QQQ patterns

## Making Your First Contribution

### **1. Create Feature Branch**
```bash
# From develop branch
git checkout develop
git pull origin develop

# Create feature branch
git checkout -b feature/your-feature-name
```

### **2. Make Changes**
Follow QQQ patterns:
- **New functionality**: Create new classes following naming conventions
- **Metadata**: Use `MetaDataProducerInterface` for new objects
- **Entities**: Create `RecordEntity` classes for new tables
- **Logging**: Use `QLogger` with structured logging

### **3. Test Your Changes**
```bash
# Run tests for your module
mvn test -pl qqq-backend-core

# Run integration tests
mvn test -pl qqq-sample-project

# Check coverage
mvn jacoco:report
```

### **4. Submit Pull Request**
```bash
# Push your branch
git push origin feature/your-feature-name

# Create PR to develop branch
# Include:
# - Clear description of changes
# - Link to related issues
# - Screenshots for UI changes
```

## Common Development Tasks

### **Adding New Backend Module**
```bash
# 1. Create module directory structure
mkdir qqq-backend-module-newmodule
cd qqq-backend-module-newmodule

# 2. Create pom.xml with QQQ parent
# 3. Implement QBackendModuleInterface
# 4. Add to MODULE_LIST
# 5. Update parent pom.xml
```

### **Updating Framework Version**
```bash
# 1. Update CURRENT-SNAPSHOT-VERSION
# 2. Update all module versions
update-all-qqq-deps.sh
# 3. Commit version changes
git commit -m "Bump version to 0.27.0-SNAPSHOT"
```

### **Environment Troubleshooting**
```bash
# Check environment setup
setup-environments.sh --qqq

# Verify 1Password access
op whoami

# Check .env files exist
ls -la .env*
```

## Getting Help

### **Documentation**
- **This Wiki**: Start here for development guides
- **Code Comments**: QQQ code is heavily documented
- **Sample Project**: `qqq-sample-project` shows usage patterns

### **Team Resources**
- **Code Reviews**: Submit PRs for feedback
- **Team Chat**: Ask questions in development channels
- **Issues**: Report bugs or request features

### **Development Tools**
```bash
# Available QQQ dev tools
ls -la $QQQ_DEV_TOOLS_DIR/bin/

# Help for specific tools
setup-environments.sh --help
update-all-qqq-deps.sh --help
```

## Next Steps

### **Immediate Actions**
1. **Complete setup** and verify first build
2. **Explore codebase** using IntelliJ navigation
3. **Run sample project** to see QQQ in action
4. **Pick small issue** for first contribution

### **Learning Path**
1. **Core Concepts**: Understand QInstance, QContext, Actions
2. **Module System**: Learn how backend modules integrate
3. **Middleware**: Explore Javalin and PicoCLI implementations
4. **Frontend**: Understand React dashboard architecture

### **Advanced Topics**
- **Custom Backend Modules**: Implementing new storage backends
- **Action Development**: Creating new business logic functions
- **UI Components**: Building new dashboard widgets
- **Performance Optimization**: Profiling and tuning

---

*You're now ready to contribute to QQQ framework development. Start small, ask questions, and follow the established patterns. Welcome to the team!*
