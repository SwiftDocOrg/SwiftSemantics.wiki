# Attribute

A declaration attribute.

```swift
public struct Attribute: Hashable, Codable
```

Attributes provide additional information about a declaration.
For example,
the `@discardableResult` attribute indicates that
a function may be called without using the result.


---

## Inheritance

`Hashable`, `Codable`, [`ExpressibleBySyntax`](ExpressibleBySyntax), `CustomStringConvertible`

---

## Nested Types

- [`Attribute.Argument`](Attribute_Argument)

---

## Initializers

### init(_:)

Creates an instance initialized with the given syntax node.

```swift
public init(_ node: AttributeSyntax)
```


## Properties

### name

The attribute name.

```swift
let name: String
```

An attribute's name is everything after the at-sign (`@`)
and before the argument clause.
For example,
the name of the attribute in the following declaration is `"available"`:

``` swift
@available(macOS 10.15, iOS 13, *)
```


### arguments

The attribute's arguments, if any.

```swift
let arguments: [Argument]
```


### description

```swift
var description: String
```

