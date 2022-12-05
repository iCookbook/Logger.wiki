# LogType

Enumeration that represents different types of logs. It has 3 cases:

## Cases

### Info

The informative log level.

```swift
case info = "ℹ️ INFO"
```
### Warning

The warning log level.

```swift
case warning = "⚠️ WARNING"
```

### Error

The error log level.

```swift
case error = "❗️ERROR"
```

## Usage

This enumeration is being used in another enumeration `Logger`:

- Method `log`: to define what log level to print
- Method `createLog`: to print its' `rawValue`
