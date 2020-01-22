# Variable

A declaration for a property or a top-level variable or constant.

```swift
public struct Variable: Declaration, Hashable, Codable
```


---

## Inheritance

[`Declaration`](Declaration), `Hashable`, `Codable`, [`ExpressibleBySyntax`](ExpressibleBySyntax), `CustomStringConvertible`

---

## Nested Types

- [`Variable.Accessor`](Variable_Accessor)

---

## Initializers

### init(_:)

Creates an instance initialized with the given syntax node.

```swift
@available(swift, introduced: 0.0.1, deprecated: 0.0.1, message: "Use Variable.variables(from:) instead") public init(_ node: VariableDeclSyntax)
```


## Properties

### context

```swift
let context: String?
```


### attributes

The declaration attributes.

```swift
let attributes: [Attribute]
```


### modifiers

The declaration modifiers.

```swift
let modifiers: [Modifier]
```


### keyword

The declaration keyword (`"let"` or `"var"`).

```swift
let keyword: String
```


### name

The name of the property or top-level variable or constant.

```swift
let name: String
```


### typeAnnotation

The type annotation for the declaration, if any.

```swift
let typeAnnotation: String?
```


### initializedValue

The initialized value for the declaration, if any.

```swift
let initializedValue: String?
```


### accessors

The variable or property accessors.

```swift
let accessors: [Accessor]
```


### description

```swift
var description: String
```


## Methods

### variables(from:)

```swift
public static func variables(from node: VariableDeclSyntax) -> [Variable]
```

