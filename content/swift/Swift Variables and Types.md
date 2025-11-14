---
title: Swift Variables and Types
---

Swift is a type-safe language, which means it helps you catch errors as early as possible in the development process.

## Variables and Constants

In Swift, you declare variables with `var` and constants with `let`:

```swift
var mutableValue = 42
let constantValue = "Hello, Swift!"
```

## Type Inference

Swift uses type inference, so you don't always need to specify the type explicitly:

```swift
let name = "Swift"  // Inferred as String
let count = 10      // Inferred as Int
let price = 19.99   // Inferred as Double
```

## Type Annotations

You can also provide explicit type annotations:

```swift
let explicitString: String = "Explicit typing"
let explicitInt: Int = 42
let explicitDouble: Double = 3.14
```

## Basic Types

Swift provides several built-in types:
- `Int` - Integer values
- `Double` / `Float` - Floating-point numbers
- `String` - Text
- `Bool` - Boolean (true/false)
- `Array` - Ordered collections
- `Dictionary` - Key-value pairs
- `Set` - Unordered unique collections

## Optionals

One of Swift's most important features is optionals, which handle the absence of a value:

```swift
var optionalString: String? = nil
optionalString = "Now it has a value"

// Optional binding
if let unwrapped = optionalString {
    print(unwrapped)
}
```

## Related Topics

- [[Swift Functions and Closures]]
- [[Swift Classes and Structures]]

