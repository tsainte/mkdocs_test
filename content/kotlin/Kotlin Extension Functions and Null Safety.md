---
title: Kotlin Extension Functions and Null Safety
---

Kotlin's extension functions and null safety features make code more expressive and safer. These are fundamental features that distinguish Kotlin from many other languages.

## Extension Functions

Add functionality to existing classes without modifying their source code:

```kotlin
fun String.removeWhitespace(): String {
    return this.replace(" ", "")
}

val text = "Hello World"
println(text.removeWhitespace()) // "HelloWorld"
```

## Extension Properties

You can also add extension properties:

```kotlin
val String.firstChar: Char
    get() = this[0]

val String.isEmail: Boolean
    get() = this.contains("@") && this.contains(".")
```

## Null Safety

Kotlin's type system distinguishes between nullable and non-nullable types:

```kotlin
var nonNull: String = "Cannot be null"
var nullable: String? = null
```

## Safe Call Operator

Use `?.` to safely call methods on nullable types:

```kotlin
val length: Int? = nullable?.length
val uppercase: String? = nullable?.uppercase()
```

## Elvis Operator

Provide default values with the Elvis operator `?:`:

```kotlin
val name = nullable?.length ?: 0
val result = nullable?.uppercase() ?: "default"
```

## Not-Null Assertion

Force a nullable value to be non-null (throws exception if null):

```kotlin
val forced = nullable!!.length // Use sparingly!
```

## Safe Casts

Use `as?` for safe casting:

```kotlin
val obj: Any = "Hello"
val str: String? = obj as? String
val num: Int? = obj as? Int // Returns null instead of throwing
```

## Let Function

Use `let` with safe calls for null checks:

```kotlin
nullable?.let { value ->
    println("Value is not null: $value")
}

// Or with single parameter
nullable?.let {
    println("Value: $it")
}
```

## Also and Apply

Scope functions for working with nullable and non-nullable objects:

```kotlin
val person = Person("Alice", 30).also {
    println("Created: ${it.name}")
}

val config = Configuration().apply {
    host = "localhost"
    port = 8080
}
```

## Null Safety Best Practices

- Prefer non-nullable types when possible
- Use safe calls (`?.`) for nullable chains
- Use Elvis operator for defaults
- Avoid `!!` unless absolutely necessary
- Use `let`, `also`, `apply` for safe scoping

## Related Topics

- [[Kotlin Functions and Lambdas]]
- [[Kotlin Variables and Types]]

