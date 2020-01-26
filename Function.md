# Function

A function declaration.

``` swift
public struct Function: Declaration, Hashable, Codable
```

## Inheritance

[`Declaration`](Declaration), `Hashable`, `Codable`, `CustomStringConvertible`, [`ExpressibleBySyntax`](ExpressibleBySyntax)

## Nested Types

  - [Function.Signature](Function_Signature)
  - [Function.Parameter](Function_Parameter)

## Initializers

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: FunctionDeclSyntax)
```

## Properties

## context

A dot-delimited (`.`) path used to qualify the function name
within the module scope of the declaration,
or `nil` if the function isn't nested
(that is, declared at the top-level scope of a module).

``` swift
let context: String?
```

For example,
given the following declaration of a function `greet`,
the `context` is `"A.B"`:

``` swift
enum A { enum B { static func greet() {} }
```

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## keyword

The declaration keyword (`"func"`).

``` swift
let keyword: String
```

## identifier

The function identifier.

``` swift
let identifier: String
```

## signature

The function signature.

``` swift
let signature: Signature
```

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

## isOperator

Whether the function is an operator.

``` swift
var isOperator: Bool
```

## description

``` swift
var description: String
```
