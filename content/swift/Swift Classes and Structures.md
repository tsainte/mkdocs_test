---
title: Swift Classes and Structures
---

Swift provides two ways to define custom types: classes and structures. Both support properties, methods, initializers, and more.

## Structures

Structures are value types - they are copied when passed around:

```swift
struct Point {
    var x: Double
    var y: Double
    
    func distance(from other: Point) -> Double {
        let deltaX = x - other.x
        let deltaY = y - other.y
        return sqrt(deltaX * deltaX + deltaY * deltaY)
    }
}
```

## Classes

Classes are reference types - multiple variables can refer to the same instance:

```swift
class Person {
    var name: String
    var age: Int
    
    init(name: String, age: Int) {
        self.name = name
        self.age = age
    }
    
    func introduce() -> String {
        return "I'm \(name), \(age) years old"
    }
}
```

## Key Differences

| Feature | Struct | Class |
|---------|--------|-------|
| Type | Value type | Reference type |
| Inheritance | No | Yes |
| Deinitializers | No | Yes |
| Reference counting | No | Yes (ARC) |

## Properties

Swift supports:
- **Stored properties**: Simple values stored within instances
- **Computed properties**: Values calculated on-the-fly
- **Property observers**: `willSet` and `didSet`
- **Lazy properties**: Initialized only when first accessed

## Example with Computed Properties

```swift
struct Rectangle {
    var width: Double
    var height: Double
    
    var area: Double {
        return width * height
    }
    
    var perimeter: Double {
        return 2 * (width + height)
    }
}
```

## Related Topics

- [[Swift Protocols and Extensions]]
- [[Swift Functions and Closures]]

