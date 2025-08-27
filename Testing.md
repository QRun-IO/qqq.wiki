# Testing

QQQ enforces strict testing standards to ensure framework quality and reliability. This guide covers testing strategies, tools, and requirements for QQQ framework development.

## Testing Philosophy

### **Quality-First Approach**
QQQ treats testing as a quality gate, not an afterthought:

```bash
# Testing is integrated into the build process
mvn clean install  # Runs tests + coverage + validation
mvn test          # Just tests
mvn verify        # Tests + coverage checks
```

**Core Principles:**
- **Test-Driven Development**: Write tests before or alongside code
- **Comprehensive Coverage**: 80% instruction, 95% class coverage required
- **Real Testing**: Use actual QQQ components, not mocks
- **Integration Focus**: Test how components work together

### **Testing Pyramid**
QQQ follows a balanced testing approach:

```
    /\
   /  \     E2E Tests (Sample Project)
  /____\    
 /      \   Integration Tests (Cross-module)
/________\  
Unit Tests (Individual components)
```

## Testing Tools and Infrastructure

### **Testing Framework Stack**
QQQ uses modern Java testing tools:

```xml
<!-- Core testing dependencies -->
<dependency>
   <groupId>org.junit.jupiter</groupId>
   <artifactId>junit-jupiter</artifactId>
   <version>5.8.1</version>
   <scope>test</scope>
</dependency>
<dependency>
   <groupId>org.assertj</groupId>
   <artifactId>assertj-core</artifactId>
   <version>3.23.1</version>
   <scope>test</scope>
</dependency>
```

**Key Tools:**
- **JUnit 5**: Modern testing framework with lifecycle hooks
- **AssertJ**: Fluent assertions for readable test code
- **JaCoCo**: Code coverage analysis and enforcement
- **Maven Surefire**: Test execution and reporting

### **Test Infrastructure**
QQQ provides comprehensive testing infrastructure:

```java
// ✅ CORRECT - Extending QQQ's BaseTest
public class MyModuleTest extends BaseTest
{
   @Test
   void testMyFeature()
   {
      // BaseTest provides:
      // - QContext with test QInstance
      // - Memory backend for isolated testing
      // - Test session and user setup
      // - Automatic cleanup after each test
      
      // Your test logic here
   }
}

// ❌ WRONG - Not using QQQ's test infrastructure
public class MyModuleTest
{
   @Test
   void testMyFeature()
   {
      // Missing QContext setup
      // No test isolation
      // Manual cleanup required
   }
}
```

## Coverage Requirements

### **Strict Coverage Thresholds**
QQQ enforces coverage requirements that **must be met**:

```xml
<!-- Coverage thresholds in pom.xml -->
<properties>
   <coverage.instructionCoveredRatioMinimum>0.80</coverage.instructionCoveredRatioMinimum>
   <coverage.classCoveredRatioMinimum>0.95</coverage.classCoveredRatioMinimum>
</properties>
```

**Coverage Rules:**
- **80% instruction coverage**: Minimum line execution coverage
- **95% class coverage**: Almost all classes must have tests
- **Build fails**: If thresholds not met, build stops
- **CI enforcement**: Coverage checked in all builds

### **Coverage Analysis**
QQQ provides detailed coverage reporting:

```bash
# Generate coverage report
mvn jacoco:report

# View coverage in browser
open target/site/jacoco/index.html

# Coverage summary in build output
mvn verify
```

**Coverage Reports Include:**
- **Instruction Coverage**: Line-by-line execution analysis
- **Branch Coverage**: Conditional logic coverage
- **Class Coverage**: Class-level coverage statistics
- **Untested Classes**: List of classes with 0% coverage

## Testing Patterns

### **Unit Testing**
Test individual components in isolation:

```java
// ✅ CORRECT - Testing QQQ components
@Test
void testStreamingActionExecution()
{
   // Arrange
   StreamingInput input = new StreamingInput()
      .withDataStream(createTestStream());
   StreamingAction action = new StreamingAction();

   // Act
   StreamingOutput output = action.execute(input);

   // Assert
   assertThat(output.getStatus()).isEqualTo("SUCCESS");
   assertThat(output.getProcessedRecords()).isGreaterThan(0);
}

// Test error conditions
@Test
void testStreamingActionWithInvalidInput()
{
   StreamingInput input = new StreamingInput()
      .withDataStream(null);
   StreamingAction action = new StreamingAction();

   assertThatThrownBy(() -> action.execute(input))
      .isInstanceOf(QException.class)
      .hasMessageContaining("Data stream is required");
}
```

### **Integration Testing**
Test how QQQ components work together:

```java
// ✅ CORRECT - Testing component integration
@Test
void testStreamingWithBackendIntegration()
{
   // Create test QInstance with streaming config
   QInstance qInstance = new QInstance();
   qInstance.addStreamingConfig(new QStreamingMetaData()
      .withName("testStream")
      .withStreamType("kafka"));
   
   // Initialize context with test instance
   QContext.init(qInstance, newSession());
   
   // Test that streaming actions work with backend
   StreamingAction action = new StreamingAction();
   StreamingOutput output = action.execute(createTestInput());
   
   assertThat(output.getStatus()).isEqualTo("SUCCESS");
   assertThat(output.getBackendStatus()).isEqualTo("CONNECTED");
}
```

### **Framework Testing**
Test QQQ's core functionality:

```java
// ✅ CORRECT - Testing QQQ framework features
@Test
void testQInstanceValidation()
{
   QInstance qInstance = new QInstance();
   qInstance.addTable(new QTableMetaData().withName("testTable"));
   
   // Test that validation works
   QInstanceValidator validator = new QInstanceValidator();
   assertDoesNotThrow(() -> validator.validate(qInstance));
}

@Test
void testQContextManagement()
{
   QInstance qInstance = TestUtils.defineInstance();
   QSession session = newSession();
   
   QContext.init(qInstance, session);
   
   assertThat(QContext.getQInstance()).isEqualTo(qInstance);
   assertThat(QContext.getQSession()).isEqualTo(session);
   
   QContext.clear();
   
   assertThat(QContext.getQInstance()).isNull();
}
```

## Test Data Management

### **Test Utilities**
QQQ provides comprehensive test utilities:

```java
// Use QQQ's TestUtils for common test data
@Test
void testWithTestData()
{
   // Create test QInstance
   QInstance qInstance = TestUtils.defineInstance();
   
   // Create test records
   QRecord testRecord = TestUtils.createTestRecord("person", Map.of(
      "firstName", "John",
      "lastName", "Doe"
   ));
   
   // Create test session
   QSession session = newSession("testUser");
   
   // Initialize context
   QContext.init(qInstance, session);
   
   // Your test logic here
}
```

### **Memory Backend for Testing**
QQQ uses in-memory storage for isolated testing:

```java
// ✅ CORRECT - Using memory backend for tests
@Test
void testDataPersistence()
{
   // Memory backend is automatically reset between tests
   InsertAction insertAction = new InsertAction();
   InsertInput input = new InsertInput()
      .withTableName("person")
      .withRecord(createTestPerson());
   
   InsertOutput output = insertAction.execute(input);
   
   assertThat(output.getRecordId()).isNotNull();
   
   // Verify data was stored
   GetAction getAction = new GetAction();
   GetInput getInput = new GetInput()
      .withTableName("person")
      .withRecordId(output.getRecordId());
   
   GetOutput getOutput = getAction.execute(getInput);
   assertThat(getOutput.getRecord()).isNotNull();
}

// ❌ WRONG - Using external resources in tests
@Test
void testDataPersistence()
{
   // Don't use real databases in unit tests
   // This makes tests slow and unreliable
   DatabaseConnection db = new DatabaseConnection("localhost:3306");
   // ... test logic
}
```

## Test Organization

### **Package Structure**
Follow QQQ's test organization patterns:

```bash
# Test package structure
src/test/java/com/kingsrook/qqq/backend/core/
├── BaseTest.java                    # Common test base class
├── utils/
│   └── TestUtils.java              # Test utilities
├── actions/
│   ├── ActionTest.java             # Action testing
│   └── processes/
│       └── ProcessTest.java        # Process testing
├── model/
│   └── metadata/
│       └── MetadataTest.java       # Metadata testing
└── modules/
    └── backend/
        └── BackendModuleTest.java   # Module testing
```

### **Test Naming Conventions**
Use descriptive test names following QQQ patterns:

```java
// ✅ CORRECT - Descriptive test names
@Test
void testStreamingAction_WithValidInput_ReturnsSuccess()
@Test
void testStreamingAction_WithNullStream_ThrowsException()
@Test
void testStreamingAction_WithLargeData_ProcessesCorrectly()

// ❌ WRONG - Generic test names
@Test
void testStreamingAction()
@Test
void test1()
@Test
void test()
```

## Testing Framework Extensions

### **Testing New Action Types**
When adding new actions to QQQ:

```java
// ✅ CORRECT - Testing new QQQ actions
public class StreamingActionTest extends BaseTest
{
   @Test
   void testStreamingActionExecution()
   {
      // Test the action in QQQ context
      StreamingAction action = new StreamingAction();
      StreamingInput input = createTestInput();
      
      StreamingOutput output = action.execute(input);
      
      assertThat(output.getStatus()).isEqualTo("SUCCESS");
   }
   
   @Test
   void testStreamingActionValidation()
   {
      // Test input validation
      StreamingAction action = new StreamingAction();
      
      assertThatThrownBy(() -> action.execute(null))
         .isInstanceOf(QException.class)
         .hasMessageContaining("Input is required");
   }
   
   @Test
   void testStreamingActionIntegration()
   {
      // Test with QQQ's memory backend
      QInstance qInstance = TestUtils.defineInstance();
      QContext.init(qInstance, newSession());
      
      StreamingAction action = new StreamingAction();
      StreamingOutput output = action.execute(createTestInput());
      
      assertThat(output.getStatus()).isEqualTo("SUCCESS");
   }
}
```

### **Testing New Backend Modules**
When adding new storage backends:

```java
// ✅ CORRECT - Testing new backend modules
public class RedisBackendModuleTest extends BaseTest
{
   @Test
   void testBackendModuleRegistration()
   {
      RedisBackendModule module = new RedisBackendModule();
      
      assertThat(module.getBackendType()).isEqualTo("redis");
      assertThat(module.getQueryInterface()).isNotNull();
      assertThat(module.getInsertInterface()).isNotNull();
   }
   
   @Test
   void testBackendModuleIntegration()
   {
      // Test that the module integrates with QQQ
      QInstance qInstance = new QInstance();
      qInstance.addBackend(new RedisBackendMetaData()
         .withName("testRedis")
         .withHost("localhost")
         .withPort(6379));
      
      QContext.init(qInstance, newSession());
      
      // Test that actions work with the new backend
      QueryAction queryAction = new QueryAction();
      QueryInput input = new QueryInput()
         .withTableName("testTable")
         .withBackendName("testRedis");
      
      QueryOutput output = queryAction.execute(input);
      assertThat(output.getRecords()).isNotNull();
   }
}
```

## Performance Testing

### **Framework Performance Tests**
Test QQQ's performance characteristics:

```java
// ✅ CORRECT - Performance testing for QQQ
@Test
void testLargeDataSetPerformance()
{
   // Create large test dataset
   List<QRecord> largeDataset = createLargeDataset(10000);
   
   // Measure performance
   long startTime = System.currentTimeMillis();
   
   StreamingAction action = new StreamingAction();
   StreamingInput input = new StreamingInput()
      .withDataStream(createStreamFromRecords(largeDataset));
   
   StreamingOutput output = action.execute(input);
   
   long endTime = System.currentTimeMillis();
   long duration = endTime - startTime;
   
   // Assert performance requirements
   assertThat(duration).isLessThan(5000); // 5 seconds max
   assertThat(output.getProcessedRecords()).isEqualTo(10000);
}

// ❌ WRONG - Not measuring actual performance
@Test
void testPerformance()
{
   // Just running the code doesn't measure performance
   StreamingAction action = new StreamingAction();
   action.execute(createTestInput());
   // No timing or assertions
}
```

## Test Execution

### **Running Tests Locally**
Execute tests during development:

```bash
# Run all tests
mvn test

# Run specific module tests
mvn test -pl qqq-backend-core

# Run specific test class
mvn test -Dtest=StreamingActionTest

# Run specific test method
mvn test -Dtest=StreamingActionTest#testStreamingActionExecution

# Run with coverage
mvn test jacoco:report

# Run integration tests
mvn verify
```

### **Test Output Management**
QQQ captures test output for analysis:

```bash
# Test output goes to files by default
ls target/surefire-reports/
# StreamingActionTest.txt
# RedisBackendModuleTest.txt

# Console output (for debugging)
mvn test -DtestOutputToFile=false

# Coverage reports
open target/site/jacoco/index.html
```

## CI/CD Testing

### **CircleCI Integration**
QQQ's CI pipeline enforces testing:

```yaml
# .circleci/config.yml testing steps
- run:
    name: Run Tests
    command: mvn test
    
- run:
    name: Check Coverage
    command: mvn verify
    
- run:
    name: Upload Coverage Reports
    command: |
      mkdir -p test-results
      cp -r */target/site/jacoco test-results/
```

**CI Requirements:**
- **All tests must pass** before merge
- **Coverage thresholds enforced** in CI
- **Test artifacts preserved** for analysis
- **Build fails** if testing requirements not met

## Troubleshooting Tests

### **Common Test Issues**

#### **Coverage Threshold Failures**
```bash
# Check coverage for specific module
mvn jacoco:report -pl qqq-backend-core

# View detailed coverage
open target/site/jacoco/index.html

# Find untested classes
grep -r "missed=\"0\"" target/site/jacoco/
```

#### **Test Isolation Problems**
```java
// ✅ CORRECT - Proper test isolation
@BeforeEach
void setUp()
{
   // BaseTest handles most setup
   super.setUp();
   
   // Additional setup specific to this test
   additionalSetup();
}

@AfterEach
void tearDown()
{
   // BaseTest handles cleanup
   super.tearDown();
   
   // Additional cleanup if needed
   additionalCleanup();
}
```

#### **Context Management Issues**
```java
// ✅ CORRECT - Proper QContext management
@Test
void testWithCustomContext()
{
   QInstance customInstance = createCustomInstance();
   QSession customSession = createCustomSession();
   
   QContext.init(customInstance, customSession);
   
   try
   {
      // Your test logic here
      testLogic();
   }
   finally
   {
      // Always clean up context
      QContext.clear();
   }
}
```

### **Getting Help with Tests**
- **Review existing tests**: Study how similar functionality is tested
- **Check BaseTest**: Understand common testing patterns
- **Use TestUtils**: Leverage existing test utilities
- **Team review**: Submit PRs for testing feedback

## Testing Best Practices

### **Test Design Principles**
Follow these principles for effective QQQ testing:

1. **Test Real Behavior**: Test actual QQQ functionality, not implementation details
2. **Use QQQ Infrastructure**: Leverage BaseTest, TestUtils, and memory backend
3. **Test Integration**: Verify components work together, not just in isolation
4. **Cover Edge Cases**: Test error conditions and boundary scenarios
5. **Maintain Performance**: Ensure tests run quickly and reliably

### **Test Maintenance**
Keep tests maintainable and reliable:

```java
// ✅ CORRECT - Maintainable test structure
public class StreamingActionTest extends BaseTest
{
   private StreamingAction action;
   private StreamingInput validInput;
   
   @BeforeEach
   void setUp()
   {
      super.setUp();
      action = new StreamingAction();
      validInput = createValidTestInput();
   }
   
   @Test
   void testValidExecution()
   {
      StreamingOutput output = action.execute(validInput);
      assertThat(output.getStatus()).isEqualTo("SUCCESS");
   }
   
   @Test
   void testInvalidInput()
   {
      assertThatThrownBy(() -> action.execute(null))
         .isInstanceOf(QException.class);
   }
   
   private StreamingInput createValidTestInput()
   {
      return new StreamingInput()
         .withDataStream(createTestStream())
         .withConfig(createTestConfig());
   }
}
```

---

*QQQ's testing approach ensures framework quality and reliability. Write comprehensive tests, meet coverage requirements, and use QQQ's testing infrastructure for effective framework development.*
