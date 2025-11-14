---
title: Kotlin Classes and Objects
---

Kotlin supports object-oriented programming with classes, objects, and interfaces. Classes are final by default, promoting composition over inheritance.

## Class Declaration

Basic class definition:

```kotlin
class Person(val name: String, var age: Int) {
    fun introduce(): String {
        return "I'm $name, $age years old"
    }
}
```

## Primary Constructor

The primary constructor is part of the class header:

```kotlin
class Rectangle(val width: Double, val height: Double) {
    val area: Double
        get() = width * height
}
```

## Secondary Constructors

You can define additional constructors:

```kotlin
class Person(val name: String) {
    var age: Int = 0
    
    constructor(name: String, age: Int) : this(name) {
        this.age = age
    }
}
```

## Properties

Kotlin automatically generates getters and setters:

```kotlin
class Circle(var radius: Double) {
    val area: Double
        get() = Math.PI * radius * radius
    
    var diameter: Double
        get() = radius * 2
        set(value) {
            radius = value / 2
        }
}
```

## Visibility Modifiers

Kotlin provides visibility modifiers:
- `public` - Default, visible everywhere
- `private` - Visible only within the class
- `protected` - Visible in subclasses
- `internal` - Visible within the same module

## Objects and Companion Objects

Singleton objects and companion objects:

```kotlin
object DatabaseConnection {
    fun connect() {
        println("Connecting...")
    }
}

class MyClass {
    companion object {
        const val CONSTANT = "Constant value"
        
        fun create(): MyClass {
            return MyClass()
        }
    }
}
```

## Inheritance

Classes are final by default. Use `open` to allow inheritance:

```kotlin
open class Animal(val name: String) {
    open fun makeSound() {
        println("Some sound")
    }
}

class Dog(name: String) : Animal(name) {
    override fun makeSound() {
        println("Woof!")
    }
}
```

## Abstract Classes

```kotlin
abstract class Shape {
    abstract fun area(): Double
    
    fun describe() {
        println("Area: ${area()}")
    }
}

class Circle(val radius: Double) : Shape() {
    override fun area() = Math.PI * radius * radius
}
```

## Related Topics

- [[Kotlin Data Classes and Sealed Classes]]
- [[Kotlin Extension Functions and Null Safety]]

