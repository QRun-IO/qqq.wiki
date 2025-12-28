# Developer Onboarding

Welcome to QQQ framework development. This guide gets you from zero to contributing in one session.

## Onboarding Checklist

Use this checklist to track your setup progress:

- [ ] **Prerequisites**: Java 17+, Maven 3.8+, Git with SSH access, Homebrew
- [ ] **Accounts**: GitHub (QRun-IO access), 1Password, CircleCI
- [ ] **Clone repo**: `git clone git@github.com:QRun-IO/qqq.git`
- [ ] **Install dev tools**: `./qqq-dev-tools/install.sh`
- [ ] **Configure environment**: `setup-environments.sh --qqq`
- [ ] **Import IDE settings**: Code style, copyright profile, live templates
- [ ] **Install plugin**: Kingsrook Commentator (IntelliJ)
- [ ] **First build**: `mvn clean install` passes
- [ ] **Explore**: Run sample project, review codebase structure

## Prerequisites

### **System Requirements**
- **macOS** (QQQ dev tools are macOS-optimized)
- **Java 17+** JDK
- **Maven 3.8+**
- **Git** with SSH access to QRun-IO repositories
- **Homebrew** for package management

### **Accounts & Access**
- **GitHub**: Access to QRun-IO repositories
- **1Password**: For development environment secrets
- **CircleCI**: For CI/CD pipeline access

## First-Time Setup

### **1. Clone QQQ Repository**
```bash
git clone git@github.com:QRun-IO/qqq.git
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

### **Verify Build Success**
```bash
# Check for successful build
echo $?  # Should be 0

# Verify artifacts created
ls -la target/qqq-*.jar

# Check test results
ls -la target/surefire-reports/
```

## Development Workflow

### **Understanding QQQ Structure**
QQQ is organized as a multi-module Maven project:

- **`qqq-backend-core`**: Core framework (actions, models, processes)
- **`qqq-backend-module-*`**: Specialized backend modules
- **`qqq-middleware-*`**: Integration and server modules
- **`qqq-frontend-*`**: React dashboard framework

### **Working with Dependencies**
QQQ modules have interdependencies managed by Maven:

```bash
# Build specific module
mvn clean install -pl qqq-backend-core

# Build module and dependencies
mvn clean install -pl qqq-backend-module-rdbms -am

# Update all QQQ dependencies
update-all-qqq-deps.sh
```

### **Common Development Commands**
```bash
# Run tests for specific module
mvn test -pl qqq-backend-core

# Check code style
mvn checkstyle:check

# Generate coverage report
mvn jacoco:report

# Build with sample project
mvn clean install -P withSample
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
# Commit your changes
git add .
git commit -m "feat(core): add new streaming action capability

- Implements StreamingAction for data stream processing
- Adds QStreamingMetaData for configuration
- Includes comprehensive test coverage
- Updates documentation with usage examples"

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
3. **Development Workflow**: Master the contribution process
4. **Advanced Topics**: Explore custom modules and extensions

## See Also

- [Building Locally](Building-Locally) - Build commands and profiles
- [Code Review Standards](Code-Review-Standards) - Code quality requirements
- [Contribution Guidelines](Contribution-Guidelines) - PR process
