# Chapter 21: Logging - System.out.println() Is Not a Strategy

> "Debugging is twice as hard as writing the code in the first place. Therefore, if you write the code as cleverly as possible, you are, by definition, not smart enough to debug it." - Brian Kernighan

Welcome to Chapter 21, where we finally admit that scattering `System.out.println()` statements throughout our code like breadcrumbs in a fairy tale is not a production-ready logging strategy. Sure, it works when you're learning Java basics, but in the real world, you need proper logging that can be:

- **Controlled**: Turn it on and off without recompiling
- **Categorized**: Different levels for different severity
- **Configurable**: Send logs to files, databases, monitoring systems
- **Contextual**: Include useful metadata automatically
- **Performant**: Not slow down your application

Think of logging as the "black box" of your application. When things go wrong (and they will), your logs are the forensic evidence that helps you understand what happened. Good logging is like having a time machine for your application's execution.

In this chapter, we'll explore:
- Why `System.out.println()` doesn't cut it in production
- SLF4J: The logging facade that rules them all
- Logback: The powerful logging implementation
- Configuration: XML that actually makes sense
- Best practices: How to log like a professional
- MDC: Adding context to your logs
- Real-world examples that you'll actually use

## 21.1 The Problem with System.out.println()

Let's start by understanding why `System.out.println()` is problematic in production code.

### The Sins of println()

```java
public class BadLoggingExample {
    public void processOrder(Order order) {
        System.out.println("Processing order: " + order.getId());

        try {
            validateOrder(order);
            System.out.println("Order validated");

            processPayment(order);
            System.out.println("Payment processed");

            shipOrder(order);
            System.out.println("Order shipped");

        } catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
            e.printStackTrace();  // Another sin!
        }
    }
}
```

What's wrong with this approach?

1. **No Levels**: Everything is at the same priority. Can't distinguish between "Info: Order validated" and "ERROR: Payment failed"
2. **Always On**: You can't turn these off without recompiling
3. **No Timestamp**: When did this happen?
4. **No Context**: Which thread? Which user? Which server?
5. **Fixed Destination**: Always goes to console. Can't send errors to a file or monitoring system
6. **Performance**: String concatenation happens even if you don't need the logs
7. **No Control**: In production with 1000 requests/second, your console will be unusable

### What We Actually Need

A proper logging solution should provide:

```java
// Different levels
logger.debug("Detailed debugging info");
logger.info("General information");
logger.warn("Something suspicious happened");
logger.error("Something broke", exception);

// Conditional execution (doesn't build the message if not needed)
logger.debug("Complex calculation: {}", () -> expensiveCalculation());

// Context
logger.info("User {} performed action {}", userId, action);

// Configuration (without changing code)
// - Turn off debug logs in production
// - Send errors to monitoring system
// - Rotate log files daily
// - Add timestamps, thread names automatically
```

## 21.2 Enter SLF4J: The Logging Facade

SLF4J (Simple Logging Facade for Java) is not a logging implementation itself. Instead, it's an abstraction layer that sits between your code and the actual logging implementation.

### Why Use a Facade?

Think of SLF4J like an electrical outlet. Your appliances (code) plug into the outlet (SLF4J), and you can change what's behind the wall (logging implementation) without rewiring your appliances.

```
Your Code → SLF4J API → [Logback | Log4j2 | JUL | etc.]
```

This means:
- You write logging code once using SLF4J
- You can switch logging implementations without changing your code
- Libraries can use SLF4J without forcing a logging implementation on you

### Maven Dependencies

First, add SLF4J and Logback to your `pom.xml`:

```xml
<dependencies>
    <!-- SLF4J API -->
    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-api</artifactId>
        <version>2.0.9</version>
    </dependency>

    <!-- Logback Classic (includes logback-core) -->
    <dependency>
        <groupId>ch.qos.logback</groupId>
        <artifactId>logback-classic</artifactId>
        <version>1.4.11</version>
    </dependency>
</dependencies>
```

### Basic Usage

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class OrderProcessor {
    // Create a logger for this class
    private static final Logger logger = LoggerFactory.getLogger(OrderProcessor.class);

    public void processOrder(Order order) {
        logger.info("Processing order: {}", order.getId());

        try {
            validateOrder(order);
            logger.debug("Order {} validated successfully", order.getId());

            processPayment(order);
            logger.info("Payment processed for order {}", order.getId());

            shipOrder(order);
            logger.info("Order {} shipped to {}", order.getId(), order.getAddress());

        } catch (ValidationException e) {
            logger.warn("Order {} validation failed: {}", order.getId(), e.getMessage());
            throw e;
        } catch (PaymentException e) {
            logger.error("Payment failed for order {}: {}", order.getId(), e.getMessage(), e);
            throw e;
        } catch (Exception e) {
            logger.error("Unexpected error processing order {}", order.getId(), e);
            throw e;
        }
    }

    private void validateOrder(Order order) throws ValidationException {
        if (order.getItems().isEmpty()) {
            throw new ValidationException("Order has no items");
        }
        // More validation...
    }
}
```

### The Five Logging Levels

SLF4J supports five levels of logging, from most to least verbose:

1. **TRACE**: Very detailed information, typically only interesting when diagnosing problems
2. **DEBUG**: Detailed information useful during development
3. **INFO**: Informational messages highlighting application progress
4. **WARN**: Potentially harmful situations that aren't errors yet
5. **ERROR**: Error events that might still allow the application to continue

```java
public class LoggingLevelsExample {
    private static final Logger logger = LoggerFactory.getLogger(LoggingLevelsExample.class);

    public void demonstrateLevels() {
        // TRACE: Method entry/exit, variable values
        logger.trace("Entering demonstrateLevels()");

        // DEBUG: Detailed flow information
        logger.debug("Cache hit ratio: {}", getCacheHitRatio());

        // INFO: Important business events
        logger.info("User {} logged in successfully", username);

        // WARN: Recoverable issues
        logger.warn("API rate limit at 80% - {} requests remaining", remainingRequests);

        // ERROR: Something broke
        logger.error("Failed to connect to database", exception);

        logger.trace("Exiting demonstrateLevels()");
    }
}
```

### Parameterized Messages

One of SLF4J's best features is parameterized messages, which avoid string concatenation:

```java
// BAD: String concatenation happens even if debug is disabled
logger.debug("User " + user.getName() + " performed action " + action);

// GOOD: Message only built if debug is enabled
logger.debug("User {} performed action {}", user.getName(), action);

// EVEN BETTER: For expensive operations
logger.debug("Calculation result: {}", () -> expensiveCalculation());
```

The `{}` placeholders are replaced with the arguments in order. This is much more efficient than string concatenation because:
1. If the log level is disabled, the message isn't built at all
2. No temporary string objects are created
3. The actual formatting happens only when needed

## 21.3 Logback Configuration

Logback is configured using an XML file named `logback.xml` in your `src/main/resources` directory.

### Basic Configuration

Here's a simple but useful configuration:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <!-- Console appender: prints to console -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- File appender: writes to a file -->
    <appender name="FILE" class="ch.qos.logback.core.FileAppender">
        <file>logs/application.log</file>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Root logger: catches all log messages -->
    <root level="INFO">
        <appender-ref ref="CONSOLE" />
        <appender-ref ref="FILE" />
    </root>

</configuration>
```

This configuration:
- Logs to both console and file
- Uses INFO level (DEBUG and TRACE won't show)
- Formats logs with timestamp, thread, level, logger name, and message

### Understanding the Pattern

The pattern string defines how log messages are formatted:

- `%d{HH:mm:ss.SSS}`: Timestamp in hours:minutes:seconds.milliseconds
- `[%thread]`: Name of the thread that generated the log
- `%-5level`: Log level (INFO, ERROR, etc.), padded to 5 characters
- `%logger{36}`: Logger name, abbreviated to 36 characters if longer
- `%msg`: The actual log message
- `%n`: Newline

Output example:
```
14:23:45.123 [main] INFO  c.e.service.OrderProcessor - Processing order: ORD-12345
14:23:45.456 [main] ERROR c.e.service.PaymentService - Payment failed: Insufficient funds
```

### Rolling File Appender

In production, you don't want a single log file that grows forever. Use a rolling appender:

```xml
<configuration>

    <!-- Rolling file appender: creates new files daily and when size limit reached -->
    <appender name="ROLLING" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/application.log</file>

        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <!-- Roll over daily -->
            <fileNamePattern>logs/application.%d{yyyy-MM-dd}.%i.log</fileNamePattern>

            <!-- Each file should be at most 10MB -->
            <maxFileSize>10MB</maxFileSize>

            <!-- Keep 30 days of history -->
            <maxHistory>30</maxHistory>

            <!-- Total size of all archived files -->
            <totalSizeCap>1GB</totalSizeCap>
        </rollingPolicy>

        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="ROLLING" />
    </root>

</configuration>
```

This creates files like:
```
application.log                    (current)
application.2025-10-20.0.log      (yesterday's first file)
application.2025-10-20.1.log      (yesterday's second file)
application.2025-10-19.0.log      (2 days ago)
...
```

### Logger-Specific Levels

You can set different log levels for different packages:

```xml
<configuration>

    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Your application: DEBUG level -->
    <logger name="com.example.myapp" level="DEBUG" />

    <!-- Third-party library: only WARN and above -->
    <logger name="org.springframework" level="WARN" />

    <!-- Database queries: TRACE (very verbose) -->
    <logger name="com.example.myapp.db" level="TRACE" />

    <!-- Root logger: INFO by default -->
    <root level="INFO">
        <appender-ref ref="CONSOLE" />
    </root>

</configuration>
```

### Separate Error File

Often you want errors in a separate file for easy monitoring:

```xml
<configuration>

    <!-- Console: all levels -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- File: all levels -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/application.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>logs/application.%d{yyyy-MM-dd}.%i.log</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Error file: only ERROR level -->
    <appender name="ERROR_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/error.log</file>
        <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
            <level>ERROR</level>
        </filter>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>logs/error.%d{yyyy-MM-dd}.%i.log</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>90</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <root level="DEBUG">
        <appender-ref ref="CONSOLE" />
        <appender-ref ref="FILE" />
        <appender-ref ref="ERROR_FILE" />
    </root>

</configuration>
```

## 21.4 Best Practices

### Choose the Right Level

```java
public class LoggingBestPractices {
    private static final Logger logger = LoggerFactory.getLogger(LoggingBestPractices.class);

    public User findUser(String userId) {
        // TRACE: Method entry/exit (usually too verbose for production)
        logger.trace("findUser() called with userId={}", userId);

        // DEBUG: Detailed diagnostic information
        logger.debug("Searching for user: {}", userId);
        logger.debug("Cache stats: hits={}, misses={}", cacheHits, cacheMisses);

        User user = userRepository.findById(userId);

        if (user == null) {
            // WARN: User not found, but this might be expected
            logger.warn("User not found: {}", userId);
            return null;
        }

        // INFO: Significant business event
        logger.info("User {} retrieved successfully", userId);

        logger.trace("findUser() returning user={}", user);
        return user;
    }

    public void updateUser(User user) {
        try {
            validateUser(user);
            userRepository.save(user);

            // INFO: Important business operation succeeded
            logger.info("User {} updated successfully", user.getId());

        } catch (ValidationException e) {
            // WARN: Expected error that we can handle
            logger.warn("Invalid user data for {}: {}", user.getId(), e.getMessage());
            throw e;

        } catch (Exception e) {
            // ERROR: Unexpected error, something is broken
            logger.error("Failed to update user {}", user.getId(), e);
            throw e;
        }
    }
}
```

**Rule of thumb:**
- **TRACE**: "I'm here" messages, variable dumps
- **DEBUG**: Information useful during development and troubleshooting
- **INFO**: Important business events that you want to see in production
- **WARN**: Something suspicious but recoverable
- **ERROR**: Something broke and needs attention

### Always Include Context

```java
// BAD: Not enough context
logger.error("Save failed");

// BETTER: Include the entity
logger.error("Save failed for user {}", userId);

// BEST: Include entity and exception
logger.error("Save failed for user {} in database {}", userId, databaseName, exception);
```

### Don't Log Sensitive Data

```java
// NEVER do this!
logger.info("User logged in: username={}, password={}", username, password);

// BAD: Credit card numbers, SSNs, etc.
logger.info("Processing payment for card {}", creditCardNumber);

// GOOD: Mask sensitive data
logger.info("Processing payment for card ending in {}",
    creditCardNumber.substring(creditCardNumber.length() - 4));
```

### Use Exceptions Properly

```java
// BAD: Loses stack trace
logger.error("Database error: " + e.getMessage());

// GOOD: Include full exception as last parameter
logger.error("Database error while saving user {}", userId, e);

// The exception should always be the LAST parameter
// This works:
logger.error("Error message with {} parameters", param1, exception);

// This doesn't work correctly:
logger.error("Error: {}", exception, param1);  // DON'T DO THIS
```

### Avoid String Concatenation

```java
// BAD: Creates strings even if debug is disabled
logger.debug("User " + user.getName() + " has " + user.getOrders().size() + " orders");

// GOOD: Uses parameterization
logger.debug("User {} has {} orders", user.getName(), user.getOrders().size());

// BETTER: For expensive operations, use lambda
logger.debug("Expensive calculation: {}", () -> {
    // This only runs if DEBUG is enabled
    return performExpensiveCalculation();
});
```

### Guard Expensive Operations

If you're doing something expensive just for logging, guard it:

```java
// BAD: Always builds the string, even if debug is off
logger.debug("Large object: " + largeObject.toDetailedString());

// GOOD: Check if level is enabled
if (logger.isDebugEnabled()) {
    logger.debug("Large object: {}", largeObject.toDetailedString());
}

// BETTER: Use lambda supplier (Java 8+)
logger.debug("Large object: {}", () -> largeObject.toDetailedString());
```

### Log at Boundaries

Log at the boundaries of your application:

```java
public class OrderController {
    private static final Logger logger = LoggerFactory.getLogger(OrderController.class);

    @PostMapping("/orders")
    public ResponseEntity<Order> createOrder(@RequestBody OrderRequest request) {
        // Log at entry point (boundary)
        logger.info("Received order request: customerId={}, itemCount={}",
            request.getCustomerId(), request.getItems().size());

        try {
            Order order = orderService.createOrder(request);

            // Log successful outcome
            logger.info("Order created successfully: orderId={}, total={}",
                order.getId(), order.getTotal());

            return ResponseEntity.ok(order);

        } catch (Exception e) {
            // Log errors at boundary
            logger.error("Order creation failed for customer {}",
                request.getCustomerId(), e);
            throw e;
        }
    }
}
```

Don't log the same event at multiple layers:

```java
// BAD: Logging at every layer
public class UserService {
    public void deleteUser(String userId) {
        logger.info("Deleting user {}", userId);  // Logged here
        userRepository.delete(userId);
    }
}

public class UserRepository {
    public void delete(String userId) {
        logger.info("Deleting user {}", userId);  // And here (duplicate!)
        database.delete(userId);
    }
}

// GOOD: Log at the service boundary only
public class UserService {
    public void deleteUser(String userId) {
        logger.info("Deleting user {}", userId);  // Logged once
        userRepository.delete(userId);
    }
}

public class UserRepository {
    public void delete(String userId) {
        // No logging here, just do the work
        database.delete(userId);
    }
}
```

## 21.5 MDC: Mapped Diagnostic Context

MDC (Mapped Diagnostic Context) lets you add contextual information to all log messages within a thread. This is incredibly useful for tracking requests through your application.

### What Problem Does MDC Solve?

Imagine you're processing 100 requests simultaneously. Your logs might look like:

```
14:23:45.123 INFO Processing order
14:23:45.125 INFO Processing order
14:23:45.127 ERROR Payment failed
14:23:45.129 INFO Processing order
14:23:45.131 INFO Order shipped
```

Which order failed? Which order shipped? You can't tell! This is where MDC comes in.

### Using MDC

```java
import org.slf4j.MDC;

public class OrderController {
    private static final Logger logger = LoggerFactory.getLogger(OrderController.class);

    public void handleOrder(OrderRequest request) {
        // Add context to MDC
        MDC.put("orderId", request.getOrderId());
        MDC.put("userId", request.getUserId());
        MDC.put("requestId", UUID.randomUUID().toString());

        try {
            logger.info("Processing order");  // Will include MDC values

            orderService.processOrder(request);

            logger.info("Order processed successfully");

        } finally {
            // ALWAYS clear MDC when done!
            MDC.clear();
        }
    }
}
```

### Configuring MDC in Logback

Update your `logback.xml` pattern to include MDC values:

```xml
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <!-- Include MDC values in square brackets -->
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} [orderId=%X{orderId}, userId=%X{userId}, requestId=%X{requestId}] - %msg%n</pattern>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLE" />
    </root>
</configuration>
```

Now your logs look like:

```
14:23:45.123 INFO OrderController [orderId=ORD-123, userId=USER-456, requestId=abc-def-ghi] - Processing order
14:23:45.127 ERROR PaymentService [orderId=ORD-123, userId=USER-456, requestId=abc-def-ghi] - Payment failed
14:23:45.131 INFO ShippingService [orderId=ORD-123, userId=USER-456, requestId=abc-def-ghi] - Order shipped
```

Much better! You can now track the entire request flow.

### MDC with Try-With-Resources

For cleaner code, create a helper class:

```java
public class MDCContext implements AutoCloseable {
    public MDCContext(String key, String value) {
        MDC.put(key, value);
    }

    public MDCContext put(String key, String value) {
        MDC.put(key, value);
        return this;
    }

    @Override
    public void close() {
        MDC.clear();
    }
}

// Usage:
public void handleOrder(OrderRequest request) {
    try (MDCContext mdc = new MDCContext("orderId", request.getOrderId())
            .put("userId", request.getUserId())
            .put("requestId", UUID.randomUUID().toString())) {

        logger.info("Processing order");
        orderService.processOrder(request);
        logger.info("Order processed successfully");

    } // MDC automatically cleared
}
```

### MDC in Web Applications

For web applications, use a filter to automatically add MDC context to all requests:

```java
public class MDCFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {

        HttpServletRequest httpRequest = (HttpServletRequest) request;

        try {
            // Add request-specific context
            MDC.put("requestId", UUID.randomUUID().toString());
            MDC.put("method", httpRequest.getMethod());
            MDC.put("path", httpRequest.getRequestURI());
            MDC.put("remoteAddr", httpRequest.getRemoteAddr());

            // Get user from session if available
            HttpSession session = httpRequest.getSession(false);
            if (session != null && session.getAttribute("userId") != null) {
                MDC.put("userId", session.getAttribute("userId").toString());
            }

            chain.doFilter(request, response);

        } finally {
            MDC.clear();
        }
    }
}
```

## 21.6 Structured Logging with JSON

For production systems, you often want logs in JSON format for easier parsing by log aggregation tools (ELK stack, Splunk, etc.).

### JSON Encoder Dependency

Add the logback JSON encoder:

```xml
<dependency>
    <groupId>ch.qos.logback.contrib</groupId>
    <artifactId>logback-json-classic</artifactId>
    <version>0.1.5</version>
</dependency>

<dependency>
    <groupId>ch.qos.logback.contrib</groupId>
    <artifactId>logback-jackson</artifactId>
    <version>0.1.5</version>
</dependency>

<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.15.2</version>
</dependency>
```

### JSON Configuration

```xml
<configuration>
    <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="ch.qos.logback.core.encoder.LayoutWrappingEncoder">
            <layout class="ch.qos.logback.contrib.json.classic.JsonLayout">
                <jsonFormatter class="ch.qos.logback.contrib.jackson.JacksonJsonFormatter">
                    <prettyPrint>false</prettyPrint>
                </jsonFormatter>
                <timestampFormat>yyyy-MM-dd'T'HH:mm:ss.SSS'Z'</timestampFormat>
                <timestampFormatTimezoneId>UTC</timestampFormatTimezoneId>
            </layout>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="JSON" />
    </root>
</configuration>
```

Output:

```json
{
  "timestamp": "2025-10-21T14:23:45.123Z",
  "level": "INFO",
  "thread": "main",
  "logger": "com.example.OrderService",
  "message": "Order processed successfully",
  "context": {
    "orderId": "ORD-123",
    "userId": "USER-456",
    "requestId": "abc-def-ghi"
  }
}
```

## 21.7 Mini-Project: Request Logging System

Let's build a comprehensive request logging system that demonstrates all the concepts we've learned.

### Project Structure

```
logging-demo/
├── src/main/java/com/example/logging/
│   ├── model/
│   │   ├── User.java
│   │   └── Order.java
│   ├── service/
│   │   ├── UserService.java
│   │   └── OrderService.java
│   ├── filter/
│   │   └── MDCFilter.java
│   ├── util/
│   │   └── MDCContext.java
│   └── Main.java
└── src/main/resources/
    └── logback.xml
```

### 1. Model Classes

```java
// User.java
package com.example.logging.model;

public class User {
    private String id;
    private String name;
    private String email;

    public User(String id, String name, String email) {
        this.id = id;
        this.name = name;
        this.email = email;
    }

    // Getters
    public String getId() { return id; }
    public String getName() { return name; }
    public String getEmail() { return email; }
}

// Order.java
package com.example.logging.model;

import java.math.BigDecimal;
import java.util.List;

public class Order {
    private String id;
    private String userId;
    private List<String> items;
    private BigDecimal total;

    public Order(String id, String userId, List<String> items, BigDecimal total) {
        this.id = id;
        this.userId = userId;
        this.items = items;
        this.total = total;
    }

    // Getters
    public String getId() { return id; }
    public String getUserId() { return userId; }
    public List<String> getItems() { return items; }
    public BigDecimal getTotal() { return total; }
}
```

### 2. MDC Context Helper

```java
// MDCContext.java
package com.example.logging.util;

import org.slf4j.MDC;

public class MDCContext implements AutoCloseable {

    public MDCContext(String key, String value) {
        MDC.put(key, value);
    }

    public MDCContext put(String key, String value) {
        if (value != null) {
            MDC.put(key, value);
        }
        return this;
    }

    @Override
    public void close() {
        MDC.clear();
    }
}
```

### 3. Service Classes

```java
// UserService.java
package com.example.logging.service;

import com.example.logging.model.User;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

public class UserService {
    private static final Logger logger = LoggerFactory.getLogger(UserService.class);
    private final Map<String, User> users = new HashMap<>();

    public UserService() {
        // Seed some users
        users.put("USER-1", new User("USER-1", "Alice", "alice@example.com"));
        users.put("USER-2", new User("USER-2", "Bob", "bob@example.com"));
        users.put("USER-3", new User("USER-3", "Charlie", "charlie@example.com"));
    }

    public Optional<User> findUser(String userId) {
        logger.debug("Searching for user: {}", userId);

        User user = users.get(userId);

        if (user == null) {
            logger.warn("User not found: {}", userId);
            return Optional.empty();
        }

        logger.debug("User found: {}", userId);
        return Optional.of(user);
    }

    public User createUser(String name, String email) {
        logger.info("Creating new user: name={}, email={}", name, email);

        String userId = "USER-" + (users.size() + 1);
        User user = new User(userId, name, email);

        users.put(userId, user);

        logger.info("User created successfully: userId={}", userId);
        return user;
    }

    public void deleteUser(String userId) {
        logger.info("Deleting user: {}", userId);

        User removed = users.remove(userId);

        if (removed == null) {
            logger.warn("Attempted to delete non-existent user: {}", userId);
            throw new IllegalArgumentException("User not found: " + userId);
        }

        logger.info("User deleted successfully: {}", userId);
    }
}
```

```java
// OrderService.java
package com.example.logging.service;

import com.example.logging.model.Order;
import com.example.logging.model.User;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.math.BigDecimal;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;

public class OrderService {
    private static final Logger logger = LoggerFactory.getLogger(OrderService.class);
    private final UserService userService;
    private final Map<String, Order> orders = new HashMap<>();

    public OrderService(UserService userService) {
        this.userService = userService;
    }

    public Order createOrder(String userId, List<String> items) {
        logger.info("Creating order: userId={}, itemCount={}", userId, items.size());

        // Validate user exists
        Optional<User> user = userService.findUser(userId);
        if (user.isEmpty()) {
            logger.error("Cannot create order for non-existent user: {}", userId);
            throw new IllegalArgumentException("User not found: " + userId);
        }

        // Validate items
        if (items.isEmpty()) {
            logger.warn("Attempted to create empty order for user: {}", userId);
            throw new IllegalArgumentException("Order must have at least one item");
        }

        // Calculate total (mock)
        BigDecimal total = BigDecimal.valueOf(items.size() * 10.0);

        String orderId = "ORD-" + (orders.size() + 1);
        Order order = new Order(orderId, userId, items, total);

        orders.put(orderId, order);

        logger.info("Order created successfully: orderId={}, total={}", orderId, total);
        return order;
    }

    public void processOrder(String orderId) {
        logger.info("Processing order: {}", orderId);

        Order order = orders.get(orderId);
        if (order == null) {
            logger.error("Cannot process non-existent order: {}", orderId);
            throw new IllegalArgumentException("Order not found: " + orderId);
        }

        try {
            // Simulate payment processing
            logger.debug("Processing payment for order: {}", orderId);
            processPayment(order);

            // Simulate shipping
            logger.debug("Arranging shipment for order: {}", orderId);
            shipOrder(order);

            logger.info("Order processed successfully: orderId={}", orderId);

        } catch (Exception e) {
            logger.error("Failed to process order: {}", orderId, e);
            throw new RuntimeException("Order processing failed", e);
        }
    }

    private void processPayment(Order order) {
        // Simulate payment processing
        logger.trace("Charging card for amount: {}", order.getTotal());

        // Randomly fail 10% of payments
        if (Math.random() < 0.1) {
            throw new RuntimeException("Payment gateway error");
        }

        logger.debug("Payment processed: orderId={}, amount={}", order.getId(), order.getTotal());
    }

    private void shipOrder(Order order) {
        // Simulate shipping
        logger.trace("Creating shipping label for order: {}", order.getId());
        logger.debug("Order shipped: orderId={}", order.getId());
    }

    public Optional<Order> findOrder(String orderId) {
        logger.debug("Searching for order: {}", orderId);
        return Optional.ofNullable(orders.get(orderId));
    }
}
```

### 4. Main Application

```java
// Main.java
package com.example.logging;

import com.example.logging.model.Order;
import com.example.logging.model.User;
import com.example.logging.service.OrderService;
import com.example.logging.service.UserService;
import com.example.logging.util.MDCContext;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.util.Arrays;
import java.util.List;
import java.util.UUID;

public class Main {
    private static final Logger logger = LoggerFactory.getLogger(Main.class);

    public static void main(String[] args) {
        logger.info("Application starting");

        UserService userService = new UserService();
        OrderService orderService = new OrderService(userService);

        // Simulate multiple requests with MDC
        simulateRequest(1, userService, orderService);
        simulateRequest(2, userService, orderService);
        simulateRequest(3, userService, orderService);

        logger.info("Application finished");
    }

    private static void simulateRequest(int requestNum, UserService userService, OrderService orderService) {
        String requestId = UUID.randomUUID().toString();

        try (MDCContext mdc = new MDCContext("requestId", requestId)
                .put("requestNum", String.valueOf(requestNum))) {

            logger.info("=== Processing Request {} ===", requestNum);

            try {
                // Create a new user
                User newUser = userService.createUser("User" + requestNum, "user" + requestNum + "@example.com");

                // Add userId to MDC
                try (MDCContext userMdc = new MDCContext("userId", newUser.getId())) {

                    // Create an order
                    List<String> items = Arrays.asList("Item1", "Item2", "Item3");
                    Order order = orderService.createOrder(newUser.getId(), items);

                    // Add orderId to MDC
                    try (MDCContext orderMdc = new MDCContext("orderId", order.getId())) {

                        // Process the order
                        orderService.processOrder(order.getId());

                        logger.info("Request completed successfully");
                    }
                }

            } catch (Exception e) {
                logger.error("Request failed", e);
            }
        }
    }
}
```

### 5. Logback Configuration

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <!-- Console appender with color coding -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %highlight(%-5level) %cyan(%logger{36}) %magenta([reqId=%X{requestId}, userId=%X{userId}, orderId=%X{orderId}]) - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Application log file -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/application.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>logs/application.%d{yyyy-MM-dd}.%i.log</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>30</maxHistory>
            <totalSizeCap>1GB</totalSizeCap>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} [reqId=%X{requestId}, userId=%X{userId}, orderId=%X{orderId}] - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Error log file (errors only) -->
    <appender name="ERROR_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/error.log</file>
        <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
            <level>ERROR</level>
        </filter>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>logs/error.%d{yyyy-MM-dd}.%i.log</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>90</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} [reqId=%X{requestId}, userId=%X{userId}, orderId=%X{orderId}] - %msg%n%ex{full}</pattern>
        </encoder>
    </appender>

    <!-- Service package: DEBUG level -->
    <logger name="com.example.logging.service" level="DEBUG" />

    <!-- Root logger -->
    <root level="INFO">
        <appender-ref ref="CONSOLE" />
        <appender-ref ref="FILE" />
        <appender-ref ref="ERROR_FILE" />
    </root>

</configuration>
```

### Running the Project

When you run this, you'll see output like:

```
14:23:45.123 [main] INFO  c.e.logging.Main [reqId=, userId=, orderId=] - Application starting
14:23:45.125 [main] INFO  c.e.logging.Main [reqId=abc-123, userId=, orderId=] - === Processing Request 1 ===
14:23:45.127 [main] INFO  c.e.l.service.UserService [reqId=abc-123, userId=, orderId=] - Creating new user: name=User1, email=user1@example.com
14:23:45.129 [main] INFO  c.e.l.service.UserService [reqId=abc-123, userId=, orderId=] - User created successfully: userId=USER-4
14:23:45.131 [main] DEBUG c.e.l.service.UserService [reqId=abc-123, userId=USER-4, orderId=] - Searching for user: USER-4
14:23:45.133 [main] DEBUG c.e.l.service.UserService [reqId=abc-123, userId=USER-4, orderId=] - User found: USER-4
14:23:45.135 [main] INFO  c.e.l.service.OrderService [reqId=abc-123, userId=USER-4, orderId=] - Creating order: userId=USER-4, itemCount=3
14:23:45.137 [main] INFO  c.e.l.service.OrderService [reqId=abc-123, userId=USER-4, orderId=] - Order created successfully: orderId=ORD-1, total=30.0
14:23:45.139 [main] INFO  c.e.l.service.OrderService [reqId=abc-123, userId=USER-4, orderId=ORD-1] - Processing order: ORD-1
14:23:45.141 [main] DEBUG c.e.l.service.OrderService [reqId=abc-123, userId=USER-4, orderId=ORD-1] - Processing payment for order: ORD-1
14:23:45.143 [main] DEBUG c.e.l.service.OrderService [reqId=abc-123, userId=USER-4, orderId=ORD-1] - Payment processed: orderId=ORD-1, amount=30.0
14:23:45.145 [main] DEBUG c.e.l.service.OrderService [reqId=abc-123, userId=USER-4, orderId=ORD-1] - Arranging shipment for order: ORD-1
14:23:45.147 [main] DEBUG c.e.l.service.OrderService [reqId=abc-123, userId=USER-4, orderId=ORD-1] - Order shipped: orderId=ORD-1
14:23:45.149 [main] INFO  c.e.l.service.OrderService [reqId=abc-123, userId=USER-4, orderId=ORD-1] - Order processed successfully: orderId=ORD-1
14:23:45.151 [main] INFO  c.e.logging.Main [reqId=abc-123, userId=USER-4, orderId=ORD-1] - Request completed successfully
```

Notice how the MDC values (requestId, userId, orderId) appear in every log line, making it easy to trace a request through the system!

## Common Pitfalls

### 1. Forgetting to Clear MDC

```java
// BAD: MDC values leak into other threads
MDC.put("userId", userId);
processRequest();
// Forgot to clear!

// GOOD: Always clear in finally
try {
    MDC.put("userId", userId);
    processRequest();
} finally {
    MDC.clear();
}

// BETTER: Use try-with-resources
try (MDCContext mdc = new MDCContext("userId", userId)) {
    processRequest();
}
```

### 2. Logging in Loops

```java
// BAD: Creates millions of log entries
for (User user : users) {
    logger.debug("Processing user: {}", user.getId());
    processUser(user);
}

// GOOD: Log summary instead
logger.info("Processing {} users", users.size());
for (User user : users) {
    processUser(user);
}
logger.info("Processed {} users successfully", users.size());
```

### 3. Wrong Log Level in Production

```java
// BAD: DEBUG enabled in production = performance hit + disk space issues
<root level="DEBUG">

// GOOD: INFO in production, DEBUG in development
<root level="INFO">
```

### 4. Not Logging Enough Context

```java
// BAD
catch (Exception e) {
    logger.error("Error occurred");
}

// GOOD
catch (Exception e) {
    logger.error("Failed to process order {} for user {}", orderId, userId, e);
}
```

### 5. Logging the Same Thing Multiple Times

```java
// BAD: Logging at every layer
public class OrderController {
    public void createOrder(Order order) {
        logger.info("Creating order");  // Logged here
        orderService.createOrder(order);
    }
}

public class OrderService {
    public void createOrder(Order order) {
        logger.info("Creating order");  // And here (duplicate!)
        orderRepository.save(order);
    }
}

// GOOD: Log once at the appropriate boundary
```

## Pro Tips

### 1. Use Async Appenders for Performance

For high-throughput applications, use async appenders:

```xml
<configuration>
    <appender name="FILE" class="ch.qos.logback.core.FileAppender">
        <file>logs/application.log</file>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Wrap synchronous appender in async appender -->
    <appender name="ASYNC" class="ch.qos.logback.classic.AsyncAppender">
        <appender-ref ref="FILE" />
        <queueSize>512</queueSize>
        <discardingThreshold>0</discardingThreshold>
    </appender>

    <root level="INFO">
        <appender-ref ref="ASYNC" />
    </root>
</configuration>
```

### 2. Log Exceptions at the Right Place

Log exceptions once, at the layer that handles them:

```java
// Service layer: throw, don't log
public Order getOrder(String orderId) {
    Order order = repository.findById(orderId);
    if (order == null) {
        // Don't log here, let controller handle it
        throw new OrderNotFoundException(orderId);
    }
    return order;
}

// Controller layer: catch and log
public ResponseEntity<Order> getOrder(String orderId) {
    try {
        Order order = orderService.getOrder(orderId);
        return ResponseEntity.ok(order);
    } catch (OrderNotFoundException e) {
        // Log here with full context
        logger.warn("Order not found: {}", orderId);
        return ResponseEntity.notFound().build();
    } catch (Exception e) {
        // Log unexpected errors
        logger.error("Failed to retrieve order {}", orderId, e);
        return ResponseEntity.status(500).build();
    }
}
```

### 3. Create Custom Markers

Use markers to categorize logs:

```java
import org.slf4j.Marker;
import org.slf4j.MarkerFactory;

public class SecurityService {
    private static final Logger logger = LoggerFactory.getLogger(SecurityService.class);
    private static final Marker SECURITY = MarkerFactory.getMarker("SECURITY");
    private static final Marker AUDIT = MarkerFactory.getMarker("AUDIT");

    public void login(String username) {
        logger.info(SECURITY, "User {} logged in", username);
        logger.info(AUDIT, "Login event: user={}", username);
    }
}
```

Then filter by marker in logback.xml:

```xml
<appender name="SECURITY" class="ch.qos.logback.core.FileAppender">
    <file>logs/security.log</file>
    <filter class="ch.qos.logback.core.filter.EvaluatorFilter">
        <evaluator>
            <matcher>
                <Name>security</Name>
                <Value>SECURITY</Value>
            </matcher>
            <expression>security.matches(formattedMessage)</expression>
        </evaluator>
        <OnMismatch>DENY</OnMismatch>
        <OnMatch>ACCEPT</OnMatch>
    </filter>
</appender>
```

### 4. Log Method Entry/Exit for Debugging

For complex debugging scenarios:

```java
public class ComplexService {
    private static final Logger logger = LoggerFactory.getLogger(ComplexService.class);

    public Result complexOperation(Input input) {
        logger.trace("Entering complexOperation with input={}", input);

        try {
            Result result = doComplexStuff(input);
            logger.trace("Exiting complexOperation with result={}", result);
            return result;
        } catch (Exception e) {
            logger.trace("Exiting complexOperation with exception", e);
            throw e;
        }
    }
}
```

Only enable TRACE level when actively debugging, as it's very verbose.

### 5. Use Correlation IDs

Always use correlation IDs to trace requests through distributed systems:

```java
public class RequestIdFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        try {
            String requestId = extractOrGenerateRequestId(request);
            MDC.put("requestId", requestId);

            // Also add to response header
            HttpServletResponse httpResponse = (HttpServletResponse) response;
            httpResponse.setHeader("X-Request-ID", requestId);

            chain.doFilter(request, response);
        } finally {
            MDC.clear();
        }
    }

    private String extractOrGenerateRequestId(ServletRequest request) {
        HttpServletRequest httpRequest = (HttpServletRequest) request;
        String requestId = httpRequest.getHeader("X-Request-ID");
        return (requestId != null) ? requestId : UUID.randomUUID().toString();
    }
}
```

## Further Reading

- **SLF4J Manual**: https://www.slf4j.org/manual.html
  Comprehensive guide to SLF4J features and best practices

- **Logback Documentation**: https://logback.qos.ch/documentation.html
  Everything about configuring and using Logback

- **Logback Appenders**: https://logback.qos.ch/manual/appenders.html
  Different types of appenders (file, rolling, async, etc.)

- **MDC Guide**: https://www.baeldung.com/mdc-in-log4j-2-logback
  In-depth guide to using MDC for contextual logging

- **Structured Logging**: https://www.loggly.com/blog/why-json-is-the-best-application-log-format-and-how-to-switch/
  Why and how to use JSON logging in production

- **Logging Best Practices**: https://www.dataset.com/blog/the-10-commandments-of-logging/
  Industry best practices for application logging

## Summary

In this chapter, you learned:

- **Why println() is inadequate** for production applications
- **SLF4J**: The logging facade that provides flexibility
- **Logback**: The powerful logging implementation
- **Configuration**: How to configure log levels, appenders, and rolling policies
- **Best practices**: Choosing the right log level, including context, avoiding sensitive data
- **MDC**: Adding contextual information to all logs in a thread
- **Structured logging**: Using JSON for easier log aggregation
- **Mini-project**: Built a complete request logging system with MDC

Proper logging is like having X-ray vision into your running application. It helps you:
- **Debug issues** faster with detailed context
- **Monitor** application health in real-time
- **Audit** important business events
- **Troubleshoot** production problems without needing a debugger

Remember: logs are your forensic evidence. When something goes wrong at 3 AM, you'll be grateful for those well-structured, contextual log messages!

## Up Next

In **Chapter 22: JSON Processing**, we'll learn how to work with JSON in Java using Jackson and JSON-B. Because in the modern world, everything speaks JSON!

---

**Navigation:**
- [Previous: Chapter 20 - Maven and Dependency Management](chapter-20-maven-dependency-management.md)
- [Next: Chapter 22 - JSON Processing](chapter-22-json-processing.md)
- [Back to Part I Index](../README.md#part-i-java-fundamentals)
