# Logger

A utility for writing string messages in debug mode.

## log(_:logType:shouldLogContext:file:function:line:)

Writes a message to the log using the specified log type.

**Signature:**

```swift
public static func log(_ message: @autoclosure () -> String, logType: LogType, shouldLogContext: Bool = true, file: String = #fileID, function: String = #function, line: Int = #line)
```

## createLog(logType:shouldLogContext:context:)

Creates log with provided information.

**Signature:**

```swift
static func createLog(logType: LogType, message: @autoclosure () -> String, shouldLogContext: Bool, context: Context = Context()) -> String
```

## debugPrint(message:)

Prints message when debug mode is active.

**Signature:**

```swift
private static func debugPrint(_ message: String)
```
