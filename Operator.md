# Operator

An operator declaration.

```swift
public struct Operator: Declaration, Hashable, Codable
```


---

## Inheritance

[`Declaration`](Declaration), `Hashable`, `Codable`, [`ExpressibleBySyntax`](ExpressibleBySyntax)

---

## Nested Types

- [`Operator.Kind`](Operator_Kind)

---

## Initializers

### init(_:)

Creates an instance initialized with the given syntax node.

```swift
public init(_ node: OperatorDeclSyntax)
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

The declaration keyword (`"operator"`).

```swift
let keyword: String
```


### name

The operator name.

```swift
let name: String
```


### kind

The kind of operator (prefix, infix, or postfix).

```swift
var kind: Kind
```

