# Deinitializer

A class deinitializer declaration.

```swift
public struct Deinitializer: Declaration, Hashable, Codable
```


---

## Inheritance

[`Declaration`](Declaration), `Hashable`, `Codable`, [`ExpressibleBySyntax`](ExpressibleBySyntax)

---

## Initializers

### init(_:)

Creates an instance initialized with the given syntax node.

```swift
public init(_ node: DeinitializerDeclSyntax)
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

The declaration keyword (`"deinit"`).

```swift
let keyword: String
```

