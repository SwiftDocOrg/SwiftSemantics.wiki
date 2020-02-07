# AssociatedType

An associated type declaration.

``` swift
public struct AssociatedType: Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Declaration`](Declaration)

## Initializers

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: AssociatedtypeDeclSyntax)
```

## Properties

## keyword

The declaration keyword (`"associatedtype"`).

``` swift
let keyword: String
```

## name

The associated type name.

``` swift
let name: String
```

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## context

A dot-delimited (`.`) path used to qualify the associated type name
within the module scope of the declaration.

``` swift
let context: String?
```

For example,
given the following declaration of an associated type `T`,
the `context` is `"P"`:

``` swift
protocol P { associatedtype T }
```

## description

``` swift
var description: String
```

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```
