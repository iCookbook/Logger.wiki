# Context

An object that defines details about log's calling.

## Declaration

```swift
struct Context
```

## Properties

### Private

- `let file: String`: The name of the file and module in which it appears.
- `let function: String`: The name of the declaration in which it appears.
- `let line: Int`: The line number on which it appears.

### Internal

- `var description: String`: Description of the log context.
  It is a computed property, that returns string:
  ```swift
  var description: String {
      return "In \(file): \(function) method on line \(line)"
  }
  ```

## Init

Initializes structure with full properties. All properties are optional to simplify creation using memberwise initializer in unit-tests. 

`#fileID`, `#function` and `#line` are [Literal Expressions](https://docs.swift.org/swift-book/ReferenceManual/Expressions.html#ID390).

```swift
init(file: String = #fileID,
    function: String = #function,
    line: Int = #line) {
    self.file = file
    self.function = function
    self.line = line
}
```
