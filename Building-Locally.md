# Building Locally

QQQ has a unique build system designed around metadata-driven development. This guide covers the QQQ-specific build process for framework developers working on QQQ itself.

## QQQ Build Prerequisites

### **Java 17+ Required**
QQQ uses Java 17 features and won't build with older versions:
```bash
java -version  # Must show Java 17+
```

### **Maven 3.8+**
QQQ uses advanced Maven plugins that require recent versions:
```bash
mvn -version  # Must show Maven 3.8+
```

### **Git (Required)**
QQQ's build system integrates with Git for version management and branch detection.

## QQQ Build System Overview

### **Version Management**
QQQ uses a custom versioning approach:
```xml
<properties>
    <revision>0.27.0-SNAPSHOT</revision>
</properties>
```

**Key Points:**
- Uses `revision` property instead of standard `version`
- Version is managed by `versions-maven-plugin` in CI
- GitFlow integration automatically handles version bumps
- No manual version management needed

### **Build Profiles**
QQQ has three distinct build modes:

#### **Default Profile** - Core Framework Only
```bash
mvn clean install
```
**What it builds:**
- `qqq-backend-core` - Framework foundation
- All backend modules (RDBMS, filesystem, MongoDB, SQLite)
- All middleware modules (Javalin, PicoCLI, Lambda, Slack)
- Frontend dashboard framework

#### **Sample Profile** - Include Sample Project
```bash
mvn clean install -P withSample
```
**Additional components:**
- `qqq-sample-project` - For testing QQQ functionality
- Database setup scripts for integration testing
- Working examples to verify QQQ features

#### **Release Profile** - Maven Central Publishing
```bash
mvn clean install -P release
```
**Features:**
- GPG signing for artifacts
- Source and Javadoc attachment
- Maven Central deployment preparation

## QQQ Build System Features

### **Strict Code Quality**
QQQ enforces high standards:
```xml
<coverage.haltOnFailure>true</coverage.haltOnFailure>
<coverage.instructionCoveredRatioMinimum>0.80</coverage.instructionCoveredRatioMinimum>
<coverage.classCoveredRatioMinimum>0.95</coverage.classCoveredRatioMinimum>
```

**Coverage Requirements:**
- **Instructions**: 80% minimum
- **Classes**: 95% minimum
- **Build fails** if coverage drops below thresholds

### **Custom Checkstyle Rules**
QQQ uses Kingsrook-specific code style:
```xml
<configLocation>checkstyle/config.xml</configLocation>
<headerLocation>checkstyle/license.txt</headerLocation>
```

**Enforced standards:**
- Kingsrook copyright headers
- Consistent code formatting
- Naming conventions
- Documentation requirements

### **Test Output Management**
QQQ redirects test output by default:
```xml
<redirectTestOutputToFile>${testOutputToFile}</redirectTestOutputToFile>
```

**Behavior:**
- **Default**: Test output goes to files in `target/surefire-reports/`
- **Override**: Use `-DtestOutputToFile=false` for console output
- **CI**: CircleCI concatenates all test outputs

### **Conditional Shading**
QQQ can build shaded JARs for Lambda:
```xml
<plugin.shade.phase>${plugin.shade.phase}</plugin.shade.phase>
```

**Usage:**
- **Default**: No shading (standard JARs)
- **Lambda**: Use `-P buildShadedJar` for AWS Lambda deployment

## QQQ Development Workflow

### **1. Core Framework Development**
```bash
# Make changes to QQQ core
cd qqq-backend-core
# Edit source files

# Run tests with coverage
mvn test

# Build and install to local repository
mvn clean install
```

### **2. Module Development**
```bash
# Work on specific modules
cd qqq-backend-module-rdbms
# Make changes

# Test the module
mvn test

# Build and install
mvn clean install
```

### **3. Integration Testing**
```bash
# Build everything to test integration
mvn clean install

# Run integration tests
mvn verify

# Test with sample project
mvn clean install -P withSample
```

### **4. Frontend Development**
```bash
# Work on dashboard framework
cd qqq-frontend-material-dashboard

# Install dependencies
npm install

# Start development server
npm start

# Build for testing
npm run build

# Export to backend for integration
npm run export
```

## QQQ Build Commands

### **Core Development Commands**
```bash
# Build all modules
mvn clean install

# Build specific module
mvn clean install -pl qqq-backend-core

# Build multiple modules
mvn clean install -pl qqq-backend-core,qqq-backend-module-rdbms

# Skip tests for fast iteration
mvn clean install -DskipTests

# Run only tests
mvn test

# Run integration tests
mvn verify
```

### **Quality Assurance Commands**
```bash
# Check code style
mvn checkstyle:check

# Generate coverage report
mvn jacoco:report

# View coverage in browser
open target/site/jacoco/index.html

# Generate Javadoc
mvn javadoc:javadoc
```

### **Performance Commands**
```bash
# Parallel builds
mvn clean install -T 4

# Build with debug info
mvn clean install -X

# Show dependency tree
mvn dependency:tree
```

## QQQ Build Troubleshooting

### **Coverage Failures**
```bash
# Error: "Coverage check failed"
# Solution: Improve test coverage or temporarily disable
mvn clean install -Dcoverage.haltOnFailure=false
```

### **Checkstyle Violations**
```bash
# Error: "Checkstyle violations found"
# Solution: Fix code style or use IDE integration
# Checkstyle config: qqq/checkstyle/config.xml
```

### **Version Issues**
```bash
# Error: "revision property not found"
# Solution: Use Maven wrapper or update Maven version
./mvnw clean install
```

### **Test Failures**
```bash
# Error: "Tests failed"
# Solution: Check test output files
ls target/surefire-reports/
cat target/surefire-reports/*.txt

# Or run with console output
mvn test -DtestOutputToFile=false
```

### **Build Dependencies**
```bash
# Error: "Could not resolve dependencies"
# Solution: Clean and rebuild
mvn clean
rm -rf ~/.m2/repository/com/kingsrook/qqq
mvn clean install
```

## QQQ Development Environment

### **IDE Integration**
QQQ provides IntelliJ configuration files:
```
qqq-dev-tools/intellij/
├── Kingsrook_Code_Style.xml
├── Kingsrook_Copyright_Profile.xml
└── README.md
```

### **Code Style Enforcement**
QQQ enforces strict coding standards:
- **Checkstyle**: Automated code style checking
- **Coverage**: Minimum test coverage requirements
- **Headers**: Kingsrook copyright headers required
- **Formatting**: Consistent code formatting

### **Testing Strategy**
QQQ uses comprehensive testing:
- **Unit Tests**: JUnit 5 with AssertJ assertions
- **Integration Tests**: Module integration testing
- **Coverage**: JaCoCo coverage reporting
- **Output**: Test output captured for CI analysis

## QQQ Build Performance

### **Parallel Builds**
```bash
# Use multiple threads
mvn clean install -T 4
```

### **Incremental Builds**
```bash
# Build only changed modules
mvn clean install -pl qqq-backend-core

# Skip tests for faster iteration
mvn clean install -DskipTests
```

### **Dependency Management**
```bash
# Analyze dependencies
mvn dependency:analyze

# Check for conflicts
mvn dependency:tree -Dverbose
```

---

*QQQ's build system is designed for framework development with strict quality standards.
