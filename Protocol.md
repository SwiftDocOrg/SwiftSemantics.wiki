# Protocol

A protocol declaration.

``` swift
public struct Protocol: Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Declaration`](Declaration)

## Initializers

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: ProtocolDeclSyntax)
```

## Properties

## keyword

The declaration keyword (`"protocol"`).

``` swift
let keyword: String
```

## description

``` swift
var description: String
```

## name

The protocol name.

``` swift
let name: String
```

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## inheritance

A list of adopted protocols.

``` swift
let inheritance: [String]
```

For example,
given the following declarations,
the `inheritance` of protocol `P` is `["Q"]`:

``` swift
protocol Q {}
protocol P: Q {}
```
