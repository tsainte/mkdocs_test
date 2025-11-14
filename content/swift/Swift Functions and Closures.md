---
title: Swift Functions and Closures
---

Functions are self-contained chunks of code that perform a specific task. Swift's function syntax is flexible and powerful.

## Function Syntax

Basic function definition:

```swift
func greet(name: String) -> String {
    return "Hello, \(name)!"
}
```

## Function Parameters

Swift functions can have:
- **Named parameters**: `func calculate(radius: Double)`
- **External parameter names**: `func move(from start: Int, to end: Int)`
- **Default values**: `func greet(name: String = "Guest")`
- **Variadic parameters**: `func sum(numbers: Int...)`

## Return Values

Functions can return values, or be void:

```swift
func add(a: Int, b: Int) -> Int {
    return a + b
}

func printMessage(_ message: String) {
    print(message)
}
```

## Closures

Closures are self-contained blocks of functionality that can be passed around:

```swift
let numbers = [1, 2, 3, 4, 5]
let doubled = numbers.map { $0 * 2 }

// Full closure syntax
let sorted = numbers.sorted { (first, second) -> Bool in
    return first > second
}
```

## Trailing Closures

When a closure is the last argument, you can use trailing closure syntax:

```swift
numbers.filter { $0 > 3 }
```

## Escaping Closures

Closures that are called after the function returns are marked with `@escaping`:

```swift
func performAsync(action: @escaping () -> Void) {
    DispatchQueue.main.async {
        action()
    }
}
```

## Related Topics

- [[Swift Variables and Types]]
- [[Swift Classes and Structures]]

