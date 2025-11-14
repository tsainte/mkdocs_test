---
title: Swift Protocols and Extensions
---

Protocols define a blueprint of methods, properties, and other requirements that suit a particular task or piece of functionality. Swift is a protocol-oriented language.

## Defining Protocols

```swift
protocol Drawable {
    var area: Double { get }
    func draw()
}
```

## Conforming to Protocols

```swift
struct Circle: Drawable {
    var radius: Double
    
    var area: Double {
        return Double.pi * radius * radius
    }
    
    func draw() {
        print("Drawing a circle with radius \(radius)")
    }
}
```

## Protocol Requirements

Protocols can require:
- **Properties**: Can be get-only or get/set
- **Methods**: Instance and static methods
- **Mutating methods**: For value types
- **Initializers**: Required initializers

## Protocol Inheritance

Protocols can inherit from other protocols:

```swift
protocol Shape: Drawable {
    var sides: Int { get }
}
```

## Extensions

Extensions add new functionality to existing types:

```swift
extension String {
    func reverse() -> String {
        return String(self.reversed())
    }
}

let greeting = "Hello"
print(greeting.reverse()) // "olleH"
```

## Protocol Extensions

You can provide default implementations in extensions:

```swift
extension Drawable {
    func describe() -> String {
        return "Shape with area: \(area)"
    }
}
```

## Protocol-Oriented Programming

Swift encourages protocol-oriented programming, where protocols and extensions provide powerful abstractions:

```swift
protocol Flyable {
    func fly()
}

extension Flyable {
    func fly() {
        print("Flying through the air")
    }
}

struct Bird: Flyable {}
let sparrow = Bird()
sparrow.fly() // "Flying through the air"
```

## Related Topics

- [[Swift Classes and Structures]]
- [[Swift Functions and Closures]]

