# Initializer

An initializer declaration.

``` swift
public struct Initializer: Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Declaration`](Declaration)

## Initializers

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: InitializerDeclSyntax)
```

## Properties

## keyword

The declaration keyword (`"associatedtype"`).

``` swift
let keyword: String
```

## parameters

The initializer inputs.

``` swift
let parameters: [Function.Parameter]
```

## genericRequirements

The generic parameter requirements for the declaration.

``` swift
let genericRequirements: [GenericRequirement]
```

For example,
the following initializer declaration
has a single requirement
that its generic parameter identified as `"T"`
conforms to the type identified as `"Hahable"`:

``` swift
init<T>(value: T) where T: Hashable {}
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

## description

``` swift
var description: String
```

## genericParameters

The generic parameters for the declaration.

``` swift
let genericParameters: [GenericParameter]
```

For example,
the following initializer declaration
has a single generic parameter
whose `name` is `"T"` and `type` is `"Equatable"`:

``` swift
init<T: Equatable>(value: T) {}
```

## optional

Whether the initializer is optional.

``` swift
let optional: Bool
```

## context

``` swift
let context: String?
```

## throwsOrRethrowsKeyword

The `throws` or `rethrows` keyword, if any.

``` swift
let throwsOrRethrowsKeyword: String?
```
