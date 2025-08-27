# Code Review Standards

QQQ enforces strict code quality standards through automated tools and manual review. This document covers what reviewers expect and what authors must deliver.

## Quick Links

- [Home](Home)
- [Developer Onboarding](Developer-Onboarding)
- [Testing](Testing)
- [Building Locally](Building-Locally)
- [Contribution Guidelines](Contribution-Guidelines)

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

## QQQ-Specific Standards

### **Metadata Producers**
When creating metadata producers:

```java
// ✅ CORRECT - Proper metadata producer
public class OrderMetaDataProducer implements MetaDataProducerInterface
{
   private static final QLogger LOG = QLogger.getLogger(OrderMetaDataProducer.class);

   @Override
   public void produce(QInstance instance) throws QException
   {
      LOG.info("Producing order metadata");
      // Implementation
   }

   @Override
   public int getSortOrder()
   {
      return 100; // Order of execution
   }
}
```

### **Record Entities**
For new data models:

```java
// ✅ CORRECT - QQQ record entity
public record OrderRecord(
   String id,
   String customerId,
   LocalDateTime orderDate,
   BigDecimal totalAmount,
   String status
) implements QRecord
{
   // Validation logic if needed
}
```

### **Logging Standards**
Use QQQ's structured logging:

```java
// ✅ CORRECT - Structured logging with QLogger
private static final QLogger LOG = QLogger.getLogger(MyClass.class);

public void processOrder(Order order)
{
   LOG.info("Processing order", "orderId", order.getId(), "customerId", order.getCustomerId());
   
   try
   {
      // Processing logic
      LOG.debug("Order processed successfully", "orderId", order.getId());
   }
   catch (Exception e)
   {
      LOG.error("Failed to process order", "orderId", order.getId(), "error", e.getMessage());
      throw new QException("Order processing failed", e);
   }
}
```

## Comment Standards

### **Javadoc Requirements**
Public methods must have Javadoc:

```java
/**
 * Processes an order and updates inventory.
 *
 * @param order The order to process
 * @param context The QQQ execution context
 * @return Processing result with status and details
 * @throws QException if processing fails
 */
public OrderProcessingResult processOrder(Order order, QContext context) throws QException
{
   // Implementation
}
```

### **Flower Box Comments**
Use flower box comments for complex logic:

```java
/*******************************************************************************
 ** Validates the order against business rules
 ** 
 ** This method performs several validation checks:
 ** 1. Customer credit limit
 ** 2. Inventory availability
 ** 3. Business rule compliance
 ** 
 ** @param order Order to validate
 ** @return Validation result with any errors
 *******************************************************************************/
private ValidationResult validateOrder(Order order)
{
   // Complex validation logic
}
```

## Testing Standards

### **Coverage Requirements**
- **Instructions**: 80% minimum
- **Classes**: 95% minimum
- **Build fails** if coverage drops below thresholds

### **Test Structure**
Follow QQQ's testing patterns:

```java
// ✅ CORRECT - Extending QQQ's BaseTest
public class OrderActionTest extends BaseTest
{
   @Test
   void testOrderProcessing()
   {
      // BaseTest provides QContext and test setup
      Order order = createTestOrder();
      OrderAction action = new OrderAction();
      
      OrderProcessingResult result = action.execute(order);
      
      assertThat(result.getStatus()).isEqualTo("SUCCESS");
   }
}
```

## Pre-PR Checklist

### **Before Submitting**
- [ ] **Code Style**: Checkstyle passes locally
- [ ] **Tests**: All tests pass with coverage
- [ ] **Build**: Full build succeeds
- [ ] **Documentation**: Javadoc on public methods
- [ ] **Copyright**: Kingsrook headers on new files

### **Self-Review**
- [ ] **Read your code** as if you're reviewing it
- [ ] **Check for obvious issues** before submitting
- [ ] **Verify naming** follows QQQ conventions
- [ ] **Test edge cases** and error conditions

## Reviewer Checklist

### **What to Look For**
- **Code Style**: Follows QQQ formatting rules
- **Naming**: Clear, descriptive names
- **Documentation**: Javadoc on public APIs
- **Testing**: Adequate test coverage
- **Performance**: No obvious inefficiencies
- **Security**: No obvious vulnerabilities

### **Common Issues to Flag**
- **Missing Javadoc** on public methods
- **Inconsistent formatting** (indentation, braces)
- **Poor naming** (abbreviations, unclear names)
- **Missing tests** for new functionality
- **Code duplication** that could be extracted
- **Complex methods** that could be simplified

## IDE Setup

### **IntelliJ Configuration**
QQQ provides IDE configuration files:

1. **Code Style**: Import `Kingsrook_Code_Style.xml`
2. **Copyright**: Import `Kingsrook_Copyright_Profile.xml`
3. **Live Templates**: Install QQQ-specific templates
4. **Plugin**: Install Kingsrook Commentator Plugin

### **Checkstyle Integration**
- **Plugin**: Checkstyle-IDEA plugin
- **Configuration**: Use `qqq/checkstyle/config.xml`
- **Real-time**: Checkstyle runs as you type

---

*QQQ's code review standards ensure consistent quality and maintainability. Follow these guidelines to make your contributions successful.*

*For development setup, see [Developer Onboarding](Developer-Onboarding). For testing requirements, see [Testing](Testing). For contribution process, see [Contribution Guidelines](Contribution-Guidelines).*
