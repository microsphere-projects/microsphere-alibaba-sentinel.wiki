# SentinelUtils

**Type:** `Class` | **Module:** `microsphere-sentinel-commons` | **Package:** `io.microsphere.sentinel.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-sentinel-commons/src/main/java/io/microsphere/sentinel/util/SentinelUtils.java`](https://github.com/microsphere-projects/microsphere-sentinel/blob/main/microsphere-sentinel-commons/src/main/java/io/microsphere/sentinel/util/SentinelUtils.java)

## Overview

Alibaba Sentinel Utilities Class

### Declaration

```java
public abstract class SentinelUtils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.0-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-sentinel-commons</artifactId>
    <version>${microsphere-sentinel.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-sentinel-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-sentinel#getting-started) guide.

### Import

```java
import io.microsphere.sentinel.util.SentinelUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `buildResourceName` | The Flow Data ID pattern |
| `getFlowDataId` | Get the Flow Data ID |
| `getPluginEnabledPropertyName` | Get the Property Name of plugin enabled property : "microsphere.sentinel.${pluginName}.enabled" |
| `isPluginEnabled` | Is the plugin enabled ? |
| `getDefaultContextName` | Get the default Context name |
| `getResourceTypeAsString` | Get the label string for resource type |
| `findSentinelMetricsTaskExecutor` | Find the Sentinel Metrics Task `ScheduledExecutorService Executor` from `FlowRuleManager` |
| `getSentinelMetricsTaskExecutor` | Get the Sentinel Metrics Task `ScheduledExecutorService Executor` |

### Method Details

#### `buildResourceName`

```java
public static String buildResourceName(Method method)
```

The Flow Data ID pattern
/
public static final String FLOW_DATA_ID_PATTERN = "{}-flow-rules";

/**
The default Context name pattern
/
public static final String DEFAULT_CONTEXT_NAME_PATTERN = "microsphere_sentinel_{}_context";

/**
The default Context name : "microsphere_sentinel_default_context"
/
public static final String DEFAULT_CONTEXT_NAME = "microsphere_sentinel_default_context";

/**
The default origin : ""
/
public static final String DEFAULT_ORIGIN = "";

/**
The Property Name Prefix of Sentinel : "microsphere.sentinel."
/
public static final String PROPERTY_NAME_PREFIX = "microsphere.sentinel.";

private static final Map resourceTypeToLabelMapping = initResourceTypeToLabelMapping();

private static volatile ScheduledExecutorService sentinelMetricsTaskExecutor;

private static Map initResourceTypeToLabelMapping() {
Field[] fields = ResourceTypeConstants.class.getFields();
Map resourceTypeToLabelMapping = newFixedHashMap(fields.length);
for (Field field : fields) {
if (isStatic(field.getModifiers())) {
Integer value = getFieldValue(null, field);
resourceTypeToLabelMapping.put(value, field.getName());
}
}
return resourceTypeToLabelMapping;
}

/**
The Resource name of the build execution method

#### `getPluginEnabledPropertyName`

```java
public static final String getPluginEnabledPropertyName(String pluginName)
```

Get the Property Name of plugin enabled property : "microsphere.sentinel.${pluginName}.enabled"

#### `findSentinelMetricsTaskExecutor`

```java
public static ScheduledExecutorService findSentinelMetricsTaskExecutor()
```

Find the Sentinel Metrics Task `ScheduledExecutorService Executor` from `FlowRuleManager`

#### `getSentinelMetricsTaskExecutor`

```java
public static ScheduledExecutorService getSentinelMetricsTaskExecutor()
```

Get the Sentinel Metrics Task `ScheduledExecutorService Executor`

---

*This documentation was auto-generated from the source code of [microsphere-sentinel](https://github.com/microsphere-projects/microsphere-sentinel).*
