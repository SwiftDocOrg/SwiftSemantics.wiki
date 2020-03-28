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

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## description

``` swift
var description: String
```

## keyword

The declaration keyword (`"associatedtype"`).

``` swift
let keyword: String
```

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## name

The associated type name.

``` swift
let name: String
```
