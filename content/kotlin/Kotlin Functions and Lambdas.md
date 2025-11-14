---
title: Kotlin Functions and Lambdas
---

Functions in Kotlin are first-class citizens. They can be passed as parameters, returned from other functions, and assigned to variables.

## Function Syntax

Basic function definition:

```kotlin
fun greet(name: String): String {
    return "Hello, $name!"
}
```

## Single Expression Functions

For simple functions, you can use single-expression syntax:

```kotlin
fun add(a: Int, b: Int) = a + b
fun max(x: Int, y: Int) = if (x > y) x else y
```

## Function Parameters

Kotlin functions support:
- **Default parameters**: `fun greet(name: String = "Guest")`
- **Named arguments**: `fun createUser(name: String, age: Int)`
- **Variable number of arguments**: `fun sum(vararg numbers: Int)`

## Extension Functions

Add functions to existing classes without modifying them:

```kotlin
fun String.removeSpaces(): String {
    return this.replace(" ", "")
}

val text = "Hello World"
println(text.removeSpaces()) // "HelloWorld"
```

## Higher-Order Functions

Functions that take other functions as parameters:

```kotlin
fun operate(a: Int, b: Int, operation: (Int, Int) -> Int): Int {
    return operation(a, b)
}

val result = operate(5, 3) { x, y -> x + y }
```

## Lambdas

Lambdas are anonymous functions:

```kotlin
val numbers = listOf(1, 2, 3, 4, 5)
val doubled = numbers.map { it * 2 }

// Full lambda syntax
val filtered = numbers.filter { number -> number > 3 }

// Multiple statements
numbers.forEach { number ->
    println(number)
    println(number * 2)
}
```

## Lambda with Receiver

Lambdas with receivers provide a scope where you can call methods on an object:

```kotlin
val string = buildString {
    append("Hello")
    append(" ")
    append("World")
}
```

## Inline Functions

Mark functions as `inline` to avoid function call overhead:

```kotlin
inline fun <T> measureTime(block: () -> T): T {
    val start = System.currentTimeMillis()
    val result = block()
    val end = System.currentTimeMillis()
    println("Time taken: ${end - start}ms")
    return result
}
```

## Related Topics

- [[Kotlin Variables and Types]]
- [[Kotlin Classes and Objects]]

