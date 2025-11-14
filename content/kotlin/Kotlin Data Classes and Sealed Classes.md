---
title: Kotlin Data Classes and Sealed Classes
---

Kotlin provides special class types that simplify common programming patterns: data classes for data containers and sealed classes for restricted hierarchies.

## Data Classes

Data classes are designed to hold data. The compiler automatically generates several useful functions:

```kotlin
data class Person(val name: String, val age: Int)

val person1 = Person("Alice", 30)
val person2 = Person("Alice", 30)

// Automatically generated: equals(), hashCode(), toString(), copy()
println(person1 == person2) // true
println(person1.toString()) // Person(name=Alice, age=30)

val person3 = person1.copy(age = 31)
```

## Data Class Requirements

- Primary constructor must have at least one parameter
- All primary constructor parameters must be marked as `val` or `var`
- Data classes cannot be `abstract`, `open`, `sealed`, or `inner`

## Destructuring Declarations

Data classes support destructuring:

```kotlin
data class Point(val x: Int, val y: Int)

val point = Point(10, 20)
val (x, y) = point
println("x=$x, y=$y") // x=10, y=20
```

## Sealed Classes

Sealed classes represent restricted class hierarchies where all subclasses are known:

```kotlin
sealed class Result<out T> {
    data class Success<T>(val data: T) : Result<T>()
    data class Error(val message: String) : Result<Nothing>()
    object Loading : Result<Nothing>()
}

fun handleResult(result: Result<String>) {
    when (result) {
        is Result.Success -> println("Data: ${result.data}")
        is Result.Error -> println("Error: ${result.message}")
        is Result.Loading -> println("Loading...")
        // No else needed - all cases are covered!
    }
}
```

## Benefits of Sealed Classes

- **Exhaustive when expressions**: Compiler knows all possible types
- **Type safety**: Can't accidentally miss a case
- **Restricted inheritance**: Only subclasses defined in the same file/module

## Sealed Interfaces (Kotlin 1.5+)

```kotlin
sealed interface Response {
    data class Success(val data: String) : Response
    data class Failure(val error: String) : Response
}
```

## Use Cases

- **API responses**: Success, Error, Loading states
- **State machines**: Different states a system can be in
- **Expression trees**: Different types of expressions
- **UI states**: Loading, Success, Error states

## Related Topics

- [[Kotlin Classes and Objects]]
- [[Kotlin Extension Functions and Null Safety]]

