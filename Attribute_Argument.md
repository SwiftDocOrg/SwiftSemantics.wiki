# Attribute.Argument

An attribute argument.

``` swift
public struct Argument: Hashable, Codable
```

Certain attributes take one or more arguments,
each of which have a value and optional name.
For example,
the following attribute declaration has three arguments:

``` swift
@available(*, unavailable, message: "🚫")
```

## Inheritance

`Codable`, `Hashable`

## Initializers

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: AttributeSyntax)
```

## Properties

## description

``` swift
var description: String
```

## description

``` swift
var description: String
```

## value

The argument value.

``` swift
let value: String
```

## name

The argument name, if any.

``` swift
let name: String?
```

## Methods

## arguments(from:)

``` swift
static func arguments(from node: SwiftSyntax.Syntax?) -> [Argument]
```
