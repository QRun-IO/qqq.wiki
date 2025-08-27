# Code Review Standards

QQQ enforces strict code quality standards through automated tools and manual review. This document covers what reviewers expect and what authors must deliver.

## Quality Gates

### **Automated Enforcement**
QQQ uses several tools that **must pass** before code review:

- **Checkstyle**: Kingsrook-specific code style rules
- **Coverage**: 80% instruction coverage, 95% class coverage minimum
- **Build**: All tests must pass, no compilation errors
- **Copyright**: Kingsrook headers required on all Java files

### **Manual Review Requirements**
Every PR requires:
- **At least one reviewer approval**
- **All CI checks passing**
- **No merge conflicts**
- **Clear commit messages**

## Code Style Standards

### **Formatting Rules**
QQQ uses strict formatting enforced by Checkstyle:

```java
// ❌ WRONG - Wrong indentation, brace placement
public class BadExample {
private String name;
public void doSomething() {
    if (condition) {
        // code
    }
}
}

// ✅ CORRECT - 3-space indentation, next-line braces
public class GoodExample
{
   private String name;

   /*******************************************************************************
    ** Performs the required operation
    *******************************************************************************/
   public void doSomething()
   {
      if (condition)
      {
         // code
      }
   }
}
```

**Key Rules:**
- **Indentation**: Always 3 spaces (never tabs)
- **Braces**: Opening brace on next line, under keyword
- **Blank Lines**: 3 lines between methods, 1 line between logical sections
- **Line Length**: No hard limit, but keep readable

### **Naming Conventions**

#### **Java Naming**
```java
// ✅ CORRECT - camelCase for Java
private String firstName;
private Integer orderCount;
private List<Order> orderList;
private Map<String, Order> orderMap;

// ❌ WRONG - Hungarian notation, abbreviations
private String strFirstName;
private Integer orderCnt;
private List<Order> orders;
private Map<String, Order> orderM;
```

#### **QQQ-Specific Naming**
```java
// ✅ CORRECT - QQQ metadata naming
public static final String TABLE_NAME_ORDER = "order";
public static final String PROCESS_NAME_CANCEL_ORDER = "cancelOrder";
public static final String WIDGET_NAME_ORDER_SUMMARY = "orderSummary";

// ❌ WRONG - Generic names
public static final String TABLE_NAME = "order";
public static final String PROCESS_NAME = "cancel";
public static final String WIDGET_NAME = "summary";
```

### **Import Standards**
```java
// ✅ CORRECT - Specific imports, no wildcards
import java.util.List;
import java.util.Map;
import com.kingsrook.qqq.backend.core.logging.QLogger;
import static com.kingsrook.qqq.backend.core.logging.LogUtils.logPair;

// ❌ WRONG - Wildcard imports
import java.util.*;
import com.kingsrook.qqq.backend.core.*;
```

**Import Rules:**
- **No wildcard imports** (`import java.util.*`)
- **Static imports** for common utilities (logPair, assert methods)
- **Qualified references** for specialized utilities
- **Custom import order**: javax → java → third-party → static

## QQQ-Specific Standards

### **Metadata Producers**
QQQ requires metadata objects to be defined in dedicated producer classes:

```java
// ✅ CORRECT - Single responsibility metadata producer
public class OrderTableMetaDataProducer implements MetaDataProducerInterface
{
   public static final String NAME = "order";

   @Override
   public QTableMetaData produce(QInstance qInstance) throws QException
   {
      return QTableMetaData.newForEntity(OrderRecordEntity.class)
         .withBackendDetails(new RDBMSTableBackendDetails()
            .withTableName("orders"));
   }
}

// ❌ WRONG - Mixed metadata in one class
public class CoreMetaDataProducer
{
   public QTableMetaData defineOrderTable() { /* ... */ }
   public QTableMetaData defineCustomerTable() { /* ... */ }
   public QProcessMetaData defineOrderProcess() { /* ... */ }
}
```

**Metadata Rules:**
- **One class per metadata object**
- **Implement MetaDataProducerInterface**
- **Use annotation-based approach when possible**
- **Follow naming convention**: `{ObjectName}{Type}MetaDataProducer`

### **Record Entities**
QQQ requires entity classes for database tables:

```java
// ✅ CORRECT - Complete record entity
@Entity
@Table(name = "orders")
public class OrderRecordEntity extends AbstractRecordEntity
{
   public static final String TABLE_NAME = "orders";

   @Column(name = "order_id")
   private Integer orderId;

   @Column(name = "customer_id")
   private Integer customerId;

   @Column(name = "order_date")
   private LocalDateTime orderDate;

   // Getters, setters, equals, hashCode, toString
}

// ❌ WRONG - Missing entity class
// Table defined only in metadata, no compile-time validation
```

**Entity Rules:**
- **Create for all tables** in QQQ core, apps, and qbits
- **Use @QMetaDataProducingEntity** annotation when possible
- **Include TABLE_NAME constant**
- **Proper JPA annotations and validation**

### **Logging Standards**
QQQ uses structured logging with QLogger:

```java
// ✅ CORRECT - Structured logging with LogPair
private static final QLogger LOG = QLogger.getLogger(OrderService.class);

public void processOrder(Order order)
{
   LOG.info("Processing order", logPair("orderId", order.getOrderId()));
   
   try
   {
      // process order
      LOG.info("Order processed successfully", 
         logPair("orderId", order.getOrderId()),
         logPair("status", "completed"));
   }
   catch (Exception e)
   {
      LOG.error("Failed to process order", 
         logPair("orderId", order.getOrderId()),
         logPair("error", e.getMessage()), e);
   }
}

// ❌ WRONG - Poor logging practices
public void processOrder(Order order)
{
   System.out.println("Processing order: " + order.getOrderId());
   // process order
   System.out.println("Order processed");
}
```

**Logging Rules:**
- **Use QLogger** (not System.out/err)
- **Structured logging** with LogPair objects
- **Appropriate log levels** (debug, info, warn, error)
- **Include context** (IDs, status, error details)
- **Exception logging** with stack traces

## Comment Standards

### **Javadoc Comments**
QQQ requires comprehensive Javadoc:

```java
// ✅ CORRECT - Complete Javadoc
/*******************************************************************************
 ** Service for processing customer orders
 ** 
 ** Handles order validation, processing, and status updates.
 ** Supports both synchronous and asynchronous processing modes.
 *******************************************************************************/
public class OrderService
{
   /*******************************************************************************
    ** Processes a customer order
    ** 
    ** @param order The order to process
    ** @return Processing result with status and details
    ** @throws QException if processing fails
    *******************************************************************************/
   public OrderResult processOrder(Order order) throws QException
   {
      // implementation
   }
}

// ❌ WRONG - Missing or incomplete Javadoc
public class OrderService
{
   public OrderResult processOrder(Order order) throws QException
   {
      // implementation
   }
}
```

### **Inline Comments**
QQQ uses "flower box" comments for complex logic:

```java
// ✅ CORRECT - Flower box comment
///////////////////////////////////////////////////////////////////////////////
// preload all data that will be needed for optimizations. note - if we ever //
// "optimize" this to only load the ones needed ("on this page"), we'd then  //
// need to re-fetch/update/clear/etc something                               //
///////////////////////////////////////////////////////////////////////////////
preloadOrderData(runBackendStepInput);

// ❌ WRONG - Poor comment style
// preload data for optimizations
preloadOrderData(runBackendStepInput);
```

**Comment Rules:**
- **Javadoc on all public methods and classes**
- **Flower box comments** for complex logic sections
- **Use Kingsrook Commentator plugin** for consistent formatting
- **Explain why, not what** (unless what isn't clear)
- **No zombie code** (commented-out code)

## Testing Standards

### **Coverage Requirements**
QQQ enforces strict test coverage:

```bash
# Coverage thresholds (build fails if not met)
coverage.instructionCoveredRatioMinimum=0.80  # 80% minimum
coverage.classCoveredRatioMinimum=0.95        # 95% minimum
```

**Testing Rules:**
- **Unit tests** for all new functionality
- **Integration tests** for complex workflows
- **Test output** captured in files (not console)
- **Mock external dependencies**
- **Test both success and failure cases

### **Test Structure**
```java
// ✅ CORRECT - Well-structured test
@Test
void testProcessOrder_Success()
{
   // Arrange
   Order order = createTestOrder();
   OrderService service = new OrderService();

   // Act
   OrderResult result = service.processOrder(order);

   // Assert
   assertThat(result.getStatus()).isEqualTo("PROCESSED");
   assertThat(result.getOrderId()).isEqualTo(order.getOrderId());
}

// ❌ WRONG - Poor test structure
@Test
void testProcessOrder()
{
   Order order = createTestOrder();
   OrderService service = new OrderService();
   OrderResult result = service.processOrder(order);
   assertThat(result.getStatus()).isEqualTo("PROCESSED");
}
```

## Code Review Checklist

### **Before Submitting PR**
- [ ] **Checkstyle passes** (`mvn checkstyle:check`)
- [ ] **Tests pass** with coverage (`mvn test`)
- [ ] **Build succeeds** (`mvn clean install`)
- [ ] **Copyright headers** present on all Java files
- [ ] **Javadoc complete** on public methods/classes
- [ ] **No zombie code** (commented-out code)
- [ ] **Appropriate logging** (no System.out/err)
- **Commit message** follows conventional commits

### **Reviewer Checklist**
- [ ] **Code style** follows QQQ standards
- [ ] **Naming conventions** properly applied
- [ ] **QQQ patterns** used correctly (metadata producers, entities)
- [ ] **Error handling** appropriate and logged
- [ ] **Tests adequate** for new functionality
- [ ] **Documentation** clear and complete
- [ ] **Performance** considerations addressed
- [ ] **Security** implications considered

### **Common Issues to Flag**
```java
// ❌ FLAG THESE - Common problems
public class BadExample
{
   private String name;  // Missing Javadoc
   
   public void doSomething()  // Wrong brace style
   {
      if (condition) {  // Wrong indentation
         // code
      }
   }
   
   // System.out.println("debug");  // Wrong logging
   
   // old code that might be useful later  // Zombie code
}
```

## IDE Setup

### **IntelliJ Configuration**
QQQ provides IDE configuration files:

1. **Import Code Style**: `qqq-dev-tools/intellij/Kingsrook_Code_Style.xml`
2. **Import Copyright**: `qqq-dev-tools/intellij/Kingsrook_Copyright_Profile.xml`
3. **Install Plugin**: [Kingsrook Commentator](https://plugins.jetbrains.com/plugin/19325-kingsrook-commentator)

### **Auto-Formatting**
Enable automatic formatting:
- **Actions on Save** → **Reformat Code** (for Java files)
- **Checkstyle integration** for real-time feedback
- **Copyright header** auto-insertion

---

*QQQ's code review standards ensure consistent, maintainable code. Follow these standards to make your PRs merge quickly and your code last.*
