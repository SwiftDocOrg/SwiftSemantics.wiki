# AssociatedType

An associated type declaration.

```swift
public struct AssociatedType: Declaration, Hashable, Codable
```


---

## Inheritance

[`Declaration`](Declaration), `Hashable`, `Codable`, [`ExpressibleBySyntax`](ExpressibleBySyntax)

---

## Initializers

### init(_:)

Creates an instance initialized with the given syntax node.

```swift
public init(_ node: AssociatedtypeDeclSyntax)
```


## Properties

### context

A dot-delimited (`.`) path used to qualify the associated type name
within the module scope of the declaration.

```swift
let context: String?
```

For example,
given the following declaration of an associated type `T`,
the `context` is `"P"`:

``` swift
protocol P { associatedtype T }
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

The declaration keyword (`"associatedtype"`).

```swift
let keyword: String
```


### name

The associated type name.

```swift
let name: String
```

