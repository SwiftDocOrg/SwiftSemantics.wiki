# Function.Signature.Parameter

A function parameter.

``` swift
public struct Parameter: Hashable, Codable
```

This type can also be used to represent
initializer parameters and associated values for enumeration cases.

## Inheritance

`Codable`, `Hashable`

## Initializers

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: FunctionParameterSyntax)
```

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: FunctionDeclSyntax)
```

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: FunctionSignatureSyntax)
```

## Properties

## description

``` swift
var description: String
```

## variadic

Whether the parameter accepts a variadic argument.

``` swift
let variadic: Bool
```

For example,
given the following function declaration,
the second parameter is variadic:

``` swift
func greet(_ person: Person, with phrases: String...)
```

## defaultArgument

The default argument of the parameter.

``` swift
let defaultArgument: String?
```

For example,
given the following function declaration,
the second parameter has a default argument equal to `"1"`.

``` swift
func increment(_ number: Int, by amount: Int = 1)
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

## type

The type identified by the parameter.

``` swift
let type: String?
```

For example,
given the following function declaration,
the first parameter has a `type` equal to `"Person"`,
and the second parameter has a `type` equal to `"String"`:

``` swift
func greet(_ person: Person, with phrases: String...)
```

## firstName

The first, external name of the parameter.

``` swift
let firstName: String?
```

For example,
given the following function declaration,
the first parameter has a `firstName` equal to `nil`,
and the second parameter has a `firstName` equal to `"by"`:

``` swift
func increment(_ number: Int, by amount: Int = 1)
```

## secondName

The second, internal name of the parameter.

``` swift
let secondName: String?
```

For example,
given the following function declaration,
the first parameter has a `secondName` equal to `"number"`,
and the second parameter has a `secondName` equal to `"amount"`:

``` swift
func increment(_ number: Int, by amount: Int = 1)
```

## description

``` swift
var description: String
```
