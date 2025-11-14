---
title: Kotlin Variables and Types
---

Kotlin is a statically typed language, meaning types are checked at compile time, but it also features type inference to reduce boilerplate.

## Variables and Constants

In Kotlin, you declare variables with `var` and constants with `val`:

```kotlin
var mutableValue = 42
val immutableValue = "Hello, Kotlin!"
```

## Type Inference

Kotlin uses type inference, so you don't always need to specify the type explicitly:

```kotlin
val name = "Kotlin"      // Inferred as String
val count = 10           // Inferred as Int
val price = 19.99        // Inferred as Double
val isActive = true      // Inferred as Boolean
```

## Type Annotations

You can also provide explicit type annotations:

```kotlin
val explicitString: String = "Explicit typing"
val explicitInt: Int = 42
val explicitDouble: Double = 3.14
```

## Basic Types

Kotlin provides several built-in types:
- `Int`, `Long`, `Short`, `Byte` - Integer types
- `Double`, `Float` - Floating-point numbers
- `String`, `Char` - Text types
- `Boolean` - Boolean (true/false)
- `Array` - Arrays (generic and primitive)
- `List`, `Set`, `Map` - Collections
- `Any` - Root of the type hierarchy
- `Unit` - Similar to void in other languages
- `Nothing` - Type with no values

## Null Safety

Kotlin's type system is designed to eliminate null pointer exceptions:

```kotlin
var nonNullableString: String = "Cannot be null"
var nullableString: String? = null

// Safe call operator
val length = nullableString?.length

// Elvis operator
val result = nullableString?.length ?: 0

// Not-null assertion (use carefully!)
val forced = nullableString!!.length
```

## Type Checking and Casting

```kotlin
val obj: Any = "Hello"

// Type check
if (obj is String) {
    println(obj.length) // Smart cast
}

// Safe cast
val str: String? = obj as? String
```

## Related Topics

- [[Kotlin Functions and Lambdas]]
- [[Kotlin Classes and Objects]]

