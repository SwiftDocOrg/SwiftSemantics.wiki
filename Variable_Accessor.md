# Variable.Accessor

A computed variable or computed property accessor.

```swift
public struct Accessor: Hashable, Codable
```


---

## Inheritance

`Hashable`, `Codable`, [`ExpressibleBySyntax`](ExpressibleBySyntax)

---

## Nested Types

- [`Variable.Accessor.Kind`](Variable_Accessor_Kind)

---

## Initializers

### init(_:)

Creates an instance initialized with the given syntax node.

```swift
@available(swift, introduced: 0.0.1, deprecated: 0.0.1, message: "Use Variable.Accessor.accessors(from:) instead") public init(_ node: AccessorDeclSyntax)
```


## Properties

### attributes

The accessor attributes.

```swift
let attributes: [Attribute]
```


### modifier

The accessor modifiers.

```swift
let modifier: Modifier?
```


### kind

The kind of accessor.

```swift
let kind: Kind?
```


## Methods

### accessors(from:)

```swift
public static func accessors(from node: AccessorBlockSyntax?) -> [Variable.Accessor]
```

