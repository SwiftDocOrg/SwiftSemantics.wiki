# Subscript

A subscript declaration.

``` swift
public struct Subscript: Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Declaration`](Declaration)

## Initializers

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: SubscriptDeclSyntax)
```

## Properties

## genericParameters

The generic parameters for the declaration.

``` swift
let genericParameters: [GenericParameter]
```

For example,
the following subscript declaration
has a single generic parameter
whose `name` is `"T"` and `type` is `"Equatable"`:

``` swift
subscript<T: Equatable>(value: T) {}
```

## description

``` swift
var description: String
```

## keyword

The declaration keyword (`"subscript"`).

``` swift
let keyword: String
```

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## accessors

The subscript getter and/or setter.

``` swift
let accessors: [Variable.Accessor]
```

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## returnType

The return type of the subscript.

``` swift
let returnType: String
```

## indices

The subscript indices.

``` swift
let indices: [Function.Parameter]
```

## genericRequirements

The generic parameter requirements for the declaration.

``` swift
let genericRequirements: [GenericRequirement]
```

For example,
the following subscript declaration
has a single requirement
that its generic parameter identified as `"T"`
conforms to the type identified as `"Hahable"`:

``` swift
subscript<T>(value: T) where T: Hashable {}
```
