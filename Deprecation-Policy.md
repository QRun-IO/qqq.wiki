# Deprecation Policy

QQQ follows a structured deprecation process to ensure smooth API evolution while maintaining backward compatibility. This policy defines how features are deprecated and removed.

## Quick Links

- [Home](Home)
- [Semantic Versioning Policy](Semantic-Versioning-Policy)
- [Release Flow](Release-Flow)
- [Changelog & Tagging](Changelog-and-Tagging)

## Deprecation Timeline

QQQ follows a **two-version deprecation policy**:

```
Version X.Y.0: Mark as deprecated
Version (X+1).0.0: Remove completely
```

**Example Timeline:**
- **Version 1.5.0**: Mark `LegacyAction` as deprecated
- **Version 2.0.0**: Remove `LegacyAction` completely

## Deprecation Process

### **Step 1: Mark as Deprecated**
Use Java's `@Deprecated` annotation with metadata:

```java
/**
 * @deprecated Use {@link NewAction} instead. This class will be removed in 2.0.0.
 * The new action provides better performance and additional features.
 */
@Deprecated(since = "1.5.0", forRemoval = true)
public class LegacyAction extends AbstractQActionFunction<Input, Output>
{
   // Implementation
}
```

### **Step 2: Provide Alternatives**
Always document what to use instead:

```java
/**
 * @deprecated Use {@link #newMethod(String, QContext)} instead.
 * This method will be removed in 2.0.0.
 */
@Deprecated(since = "1.5.0", forRemoval = true)
public void oldMethod(String input)
{
   // Delegate to new method
   newMethod(input, QContext.getCurrent());
}

/**
 * New method with improved functionality.
 */
public void newMethod(String input, QContext context)
{
   // New implementation
}
```

### **Step 3: Update Documentation**
Document the deprecation in multiple places:

- **Javadoc**: Use `@deprecated` tag with explanation
- **Changelog**: Note deprecation in release notes
- **Migration Guide**: Provide step-by-step upgrade instructions
- **Examples**: Update code examples to use new APIs

## What Gets Deprecated

### **API Changes**
- **Public methods** with better alternatives
- **Public classes** replaced by improved versions
- **Configuration options** with new syntax
- **Constants** replaced by enums or better alternatives

### **Behavior Changes**
- **Default values** that will change
- **Error handling** approaches being replaced
- **Performance characteristics** that will degrade
- **Security practices** being updated

### **What Doesn't Get Deprecated**
- **Internal implementation details** (private methods, package-private classes)
- **Bug fixes** that change behavior
- **Security patches** that break compatibility
- **Performance improvements** that change timing

## Migration Examples

### **Class Deprecation**
```java
// OLD (deprecated)
@Deprecated(since = "1.5.0", forRemoval = true)
public class LegacyUserService
{
   public User createUser(String name, String email)
   {
      // Old implementation
   }
}

// NEW (replacement)
public class UserService
{
   public User createUser(UserCreateRequest request)
   {
      // New implementation with validation
   }
}

// Migration
// Before: new LegacyUserService().createUser("John", "john@example.com")
// After: new UserService().createUser(new UserCreateRequest("John", "john@example.com"))
```

### **Method Deprecation**
```java
public class OrderService
{
   /**
    * @deprecated Use {@link #processOrder(Order, QContext)} instead.
    * This method will be removed in 2.0.0.
    */
   @Deprecated(since = "1.5.0", forRemoval = true)
   public OrderResult processOrder(Order order)
   {
      // Delegate to new method
      return processOrder(order, QContext.getCurrent());
   }

   public OrderResult processOrder(Order order, QContext context)
   {
      // New implementation with context
   }
}
```

### **Configuration Deprecation**
```yaml
# OLD (deprecated)
qqq:
  database:
    url: jdbc:postgresql://localhost:5432/mydb

# NEW (replacement)
qqq:
  database:
    connection:
      url: jdbc:postgresql://localhost:5432/mydb
      pool-size: 10
      timeout: 30s
```

## Communication Strategy

### **Release Notes**
Clearly document deprecations:

```markdown
## 🚨 Deprecations

### LegacyAction Class
The `LegacyAction` class is deprecated and will be removed in QQQ 2.0.0.

**Replacement**: Use `NewAction` class instead
**Migration**: Update imports and class references
**Timeline**: Removal in QQQ 2.0.0 (approximately 6 months)

### oldMethod() Function
The `oldMethod(String)` function is deprecated and will be removed in QQQ 2.0.0.

**Replacement**: Use `newMethod(String, QContext)` instead
**Migration**: Add QContext parameter to method calls
**Timeline**: Removal in QQQ 2.0.0
```

### **Breaking Change Notices**
Mark commits as breaking changes:

```bash
git commit -m "feat(core)!: deprecate LegacyAction class

BREAKING CHANGE: LegacyAction is deprecated and will be removed in 2.0.0.
Use NewAction instead for better performance and features.

- Mark LegacyAction as @Deprecated
- Add NewAction as replacement
- Update documentation and examples
- Migration guide provided"
```

### **User Notifications**
- **GitHub Releases**: Clear deprecation notices
- **Documentation**: Update relevant wiki pages
- **Examples**: Provide migration examples
- **Support**: Help users with migration questions

## Testing Deprecations

### **Deprecation Warnings**
Test that deprecation warnings appear:

```java
@Test
void testDeprecationWarning()
{
   // This should generate a deprecation warning
   LegacyAction action = new LegacyAction();
   action.execute(input);
   
   // Verify deprecation warning is logged
   // (Implementation depends on your logging setup)
}
```

### **Migration Testing**
Test that new APIs work correctly:

```java
@Test
void testNewApiReplacement()
{
   // Test the new API that replaces deprecated one
   NewAction action = new NewAction();
   NewOutput output = action.execute(input, context);
   
   assertThat(output).isNotNull();
   assertThat(output.getStatus()).isEqualTo("SUCCESS");
}
```

## Best Practices

### **For Maintainers**
- **Plan deprecations** well in advance
- **Provide clear alternatives** for deprecated features
- **Document migration paths** thoroughly
- **Test deprecation warnings** work correctly
- **Monitor usage** of deprecated features

### **For Users**
- **Plan migrations** before deprecation removal
- **Test new APIs** in development environments
- **Update dependencies** to latest versions
- **Report issues** with new APIs early
- **Follow migration guides** step by step

### **Timing Considerations**
- **Deprecate early** in development cycle
- **Allow sufficient time** for user migration
- **Consider user impact** when planning removal
- **Provide migration tools** when possible
- **Communicate clearly** about timelines

## Monitoring and Metrics

### **Usage Tracking**
Monitor deprecated feature usage:

```java
// Track usage of deprecated features
@Deprecated(since = "1.5.0", forRemoval = true)
public void deprecatedMethod()
{
   // Log usage for monitoring
   LOG.warn("Deprecated method called", "method", "deprecatedMethod", "version", "1.5.0");
   
   // Delegate to new method
   newMethod();
}
```

### **Migration Progress**
Track migration completion:

- **Usage metrics** of deprecated vs. new APIs
- **User feedback** on migration difficulty
- **Support requests** related to deprecations
- **Timeline adjustments** based on user needs

## Exception Handling

### **When to Break the Timeline**
Rare exceptions to the two-version policy:

- **Security vulnerabilities** requiring immediate removal
- **Critical performance issues** affecting all users
- **Legal compliance** requirements
- **Infrastructure changes** beyond our control

### **Emergency Deprecations**
For critical issues:

```java
/**
 * @deprecated CRITICAL: This method has a security vulnerability.
 * Will be removed in the next patch release (1.5.1).
 * Use {@link #secureMethod()} immediately.
 */
@Deprecated(since = "1.5.0", forRemoval = true)
public void vulnerableMethod()
{
   LOG.error("CRITICAL: Vulnerable method called - use secureMethod() instead");
   throw new SecurityException("This method is deprecated due to security vulnerability");
}
```

---

*QQQ's deprecation policy balances API evolution with user stability. Plan migrations early and communicate clearly to ensure smooth transitions.*

*For versioning details, see [Semantic Versioning Policy](Semantic-Versioning-Policy). For release process, see [Release Flow](Release-Flow).*
