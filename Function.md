# Function

A function declaration.

``` swift
public struct Function: Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Declaration`](Declaration)

## Nested Types

[`Function.Signature`](Function_Signature)

## Initializers

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: FunctionSignatureSyntax)
```

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: FunctionDeclSyntax)
```

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: FunctionParameterSyntax)
```

## Properties

## genericParameters

The generic parameters for the declaration.

``` swift
let genericParameters: [GenericParameter]
```

For example,
the following declaration of function `f`
has a single generic parameter
whose `identifier` is `"T"` and `type` is `"Equatable"`:

``` swift
func f<T: Equatable>(value: T) {}
```

## isOperator

Whether the function is an operator.

``` swift
var isOperator: Bool
```

## keyword

The declaration keyword (`"func"`).

``` swift
let keyword: String
```

## description

``` swift
var description: String
```

## description

``` swift
var description: String
```

## description

``` swift
var description: String
```

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## identifier

The function identifier.

``` swift
let identifier: String
```

## genericRequirements

The generic parameter requirements for the declaration.

``` swift
let genericRequirements: [GenericRequirement]
```

For example,
the following declaration of function `f`
has a single requirement
that its generic parameter identified as `"T"`
conforms to the type identified as `"Hahable"`:

``` swift
func f<T>(value: T) where T: Hashable {}
```

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## signature

The function signature.

``` swift
let signature: Signature
```
