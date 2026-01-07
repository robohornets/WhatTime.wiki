# ShuffleboardUtil
## Usage
```java
import com.WhatTime.frc.ShuffleboardUtil;
```
The ShuffleboardUtil class provides an easy way to display data on the Shuffleboard using the WPILib SmartDashboard system. It supports multiple data types with overloaded put() methods.

## Methods
### Put a number to the Shuffleboard using a key:
```java
public static void put(String key, double value)
```

### Put a string to the Shuffleboard using a key:
```java
public static void put(String key, String value)
```

### Put a boolean to the Shuffleboard using a key:
```java
public static void put(String key, boolean value)
```

### Puts a generic object to the Shuffleboard with type detection and formatting:
```java
public static void put(String key, Object value)
```

## Example Usage
```java
ShuffleboardUtil.put("Arm Angle", 37.5);
ShuffleboardUtil.put("Status", "Retracted");
ShuffleboardUtil.put("Intake Active", true);

Object customValue = 42;
ShuffleboardUtil.put("Custom Number", customValue);
```